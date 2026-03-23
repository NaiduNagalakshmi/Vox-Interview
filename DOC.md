# AI Interviewer — Project Documentation (For Guide / Evaluator)

This document explains what the system does, how the main parts fit together, and which techniques and algorithms are used in the implementation. It is written for a faculty guide or external evaluator who needs a clear technical overview without reading the entire codebase.

---

## 1. Purpose of the Project

The application is a **full-stack AI-assisted interview preparation platform**. It supports:

- **Voice-based mock interviews** (setup via conversation, then question–answer flow with speech input and spoken AI output)
- **Text-based interview flows** (where applicable in the REST/UI layers)
- **Multiple-choice quizzes** tailored to a job description
- **Resume analysis** from uploaded PDF or DOCX files
- **User accounts** with secure authentication

The intelligence layer is built on **OpenAI APIs** (large language models for text, Whisper for speech-to-text, and TTS for speech synthesis), orchestrated by a **Node.js server** and a **React** client.

---

## 2. High-Level Architecture

| Layer | Technology | Responsibility |
|--------|------------|----------------|
| Client | React, Vite, Web Audio API, WebSocket | UI, microphone capture, silence detection, playback of AI voice, real-time transcript display |
| Server API | Express, Prisma, PostgreSQL | REST: auth, MCQ, resume upload, interview history |
| Real-time | WebSocket (`ws`) | Voice interview: audio chunks, transcripts, TTS audio, progress events |
| AI services | OpenAI (GPT-4o-mini, Whisper, TTS) | Question generation, validation, scoring, feedback, transcription, speech output |

**Data flow (voice interview):** User speaks → browser segments audio by silence → base64 audio sent over WebSocket → server transcribes with Whisper → transcript drives a **state machine** (setup or Q&A) → server may call GPT and TTS → client plays audio and shows text.

---

## 3. Authentication and Security

- **Registration / login:** Passwords are hashed with **bcrypt** (salt rounds: 10) before storage.
- **Password policy:** Validated with explicit rules (minimum length, uppercase, lowercase, digit, special character).
- **Sessions for HTTP:** **JSON Web Tokens (JWT)** are issued on signup/login; protected routes use a middleware that verifies the `Bearer` token.
- **WebSocket:** The same JWT is verified when the interview socket connects; invalid tokens close the connection.

This is standard **token-based authentication** suitable for a SPA (single-page application).

---

## 4. Voice Pipeline: Client-Side Algorithms

### 4.1 Silence detection and utterance segmentation

**Location:** `client/src/hooks/useContinuousRecording.ts`

The client does not send the microphone stream continuously as one file. It detects when the user **starts** and **stops** speaking, then sends one **audio blob** per utterance.

**Techniques used:**

1. **Web Audio API:** An `AnalyserNode` reads time-domain samples from the microphone.
2. **RMS (root mean square):** A scalar loudness measure is computed from the waveform. Speech tends to produce higher RMS than background noise.
3. **Ambient noise calibration:** While the user is not marked as speaking, the first several RMS samples are averaged to estimate **ambient noise**. The effective threshold for “speech” is derived from this (e.g., significantly above ambient noise, with a floor value).
4. **Frequency-domain check:** Peak energy in the frequency bins is combined with RMS to reduce false positives (e.g., brief noise spikes).
5. **End-of-utterance:** After speech is detected, if the signal stays below threshold for a **fixed duration** (e.g., 1.5 seconds), the accumulated `MediaRecorder` chunks are merged and passed upward as one blob.
6. **Echo / feedback avoidance:** While the AI is speaking (`isAISpeaking`), recording buffers are cleared and audio is not sent, so speaker output is not mistaken for the user’s answer.

**Summary for explanation:** This is **adaptive energy-based voice activity detection** with a **silence-based endpoint** to segment continuous audio into chunks suitable for transcription.

---

## 5. Voice Pipeline: Server-Side Speech-to-Text and TTS

### 5.1 Transcription (Whisper)

**Location:** `server/src/modules/ai/audio.service.ts`

- Incoming audio is **base64-decoded** to a buffer. Very small buffers are skipped (likely silence or useless segments).
- Audio is written to a temporary file and sent to OpenAI **Whisper** with English language and a short **domain prompt** (interview context) to improve relevance.
- After transcription, a **rule-based filter** (`isLikelyNoise`) discards transcripts that look like hallucinations or noise: very short strings, only punctuation or numbers, filler-only utterances, very low ratio of alphabetic characters, and a few known spurious patterns.

**Summary:** **Automatic speech recognition (ASR)** via Whisper, plus **heuristic post-processing** to avoid advancing the interview on garbage text.

### 5.2 Text-to-speech (TTS)

**Location:** Same module; used from WebSocket handlers

- Server calls OpenAI **TTS**; audio is returned as a buffer, **base64-encoded**, and sent to the client in `AI_SPEAKING` messages alongside the text.

---

## 6. WebSocket Interview Controller and Session Model

**Location:** `server/src/modules/websocket/interview.handler.ts`

- Each connected user’s live state is stored in **in-memory maps**: one map from **session ID** to **session object**, and one from **user ID** to **session ID** (for lookup and duplicate-connection handling).
- **Message types** include: start setup, send audio chunk, end interview.
- After Whisper returns text, the server sends a **TRANSCRIPT** event to the client, resolves the correct session, and routes to either:
  - **Setup handler** (collecting job role, interview type, tech stack, experience, number of questions), or
  - **Interview response handler** (storing answers and advancing questions).

**Note for scalability:** In-memory session storage is appropriate for demos and single-server deployments; a production cluster would typically use **Redis** or similar for shared session state.

---

## 7. Setup Phase: Guided Dialogue and LLM Extraction

**Location:** `server/src/modules/websocket/setup.handler.ts` and `server/src/modules/ai/gpt.service.ts` (`validateAndExtractSetupAnswer`)

The setup flow is a **finite state machine** with ordered phases, for example:

`role` → `type` → `techStack` → `experience` → `questions` → `complete`

For each user reply (after transcription):

1. The server calls the LLM with the **question context**, the **user text**, and an **expected field type** (job role, interview type, tech stack, experience level, or number of questions).
2. The model returns **structured JSON**: validity flag, extracted value, whether clarification is needed, optional clarification question, and optional short conversational acknowledgment.
3. If clarification is needed, the **phase does not advance**; the user hears a follow-up question.
4. If valid, **setup data** is updated and the **phase advances** to the next field.

When setup completes, the server **creates an interview record** in the database, calls **GPT to generate** the requested number of interview questions, stores questions in the database, and transitions the session to the **main interview** (no longer in setup).

**Summary:** This is **natural-language understanding implemented via prompt engineering** and **JSON-mode LLM output**, replacing fragile regular-expression-only parsing while keeping deterministic **state transitions** in application code.

---

## 8. Main Interview Flow (Question–Answer)

**Location:** `server/src/modules/websocket/interview-response.handler.ts`

- The session holds **parallel arrays** (or equivalent structure): `questions[]` and `answers[]`, plus **`currentQuestionIndex`**.
- Each accepted answer is written to the session, persisted to the database (answer row and transcript chunk), and the index is incremented.
- **`analyzeAnswer`** may be invoked **asynchronously** (not awaited) for per-answer analysis during the interview; the candidate is not shown that feedback until the interview ends (per product design in prompts).
- When the index reaches the number of questions, the server runs **full feedback generation** (see below), saves feedback, marks the interview completed, and notifies the client.

**Early termination:** If the user ends the interview early, the server may compute **partial feedback** using only the questions that were actually answered, using the same feedback pipeline on a truncated list.

---

## 9. Feedback and Scoring Algorithm

**Location:** `server/src/modules/ai/gpt.service.ts` (`generateFeedback`, `scoreEachAnswer`, `generateFeedbackText`)

The design uses a **two-step LLM process** plus **deterministic aggregation**:

**Step A — Per-question scores:**  
One GPT call receives the full list of question–answer pairs and a **written scoring rubric** (bands 0–10). The model returns a JSON array of scores, one per answer. Scores are **clamped** to the range [0, 10] in code. The prompt explicitly asks for **varied** scores to avoid the model rating everything similarly.

**Step B — Narrative feedback:**  
A second GPT call receives the same Q&A with **per-question scores** and the **computed overall score**, and produces structured feedback: strengths, weaknesses, improvements, and a short summary.

**Overall score (0–100):**  
The implementation uses the **mean** of per-question scores (each 0–10), then multiplies by 10 and rounds, mapping to a **0–100** scale.

**Why two steps:** Separating **numeric calibration** from **natural-language feedback** reduces inconsistency (e.g., glowing text with a low score).

---

## 10. Question Generation (Before the Interview)

**Location:** `server/src/modules/ai/gpt.service.ts` (`generateQuestion`)

- A single GPT call is instructed to return **exactly N** questions in JSON form, conditioned on role, interview type, tech stack, and experience level.
- If the model returns **more** than N questions, the server **truncates** the array; if fewer, it logs a warning. This is **post-condition enforcement** in application code.

---

## 11. MCQ Module

**Location:** `server/src/modules/mcq/mcq.service.ts`

1. **Generation:** GPT produces a fixed number of multiple-choice items (e.g., mix of aptitude and job-description-related), each with options and a **correct index** (0-based).
2. **Server-side session store:** A **Map** keyed by `sessionId` holds the **full** questions including correct answers. The API returns questions to the client **without** exposing `correctIndex`.
3. **Grading:** On submit, the server compares the user’s selected indices to the stored correct indices, counts correct answers, and computes **percentage score**. The session entry is **removed** after use (one-time grading).
4. **Optional narrative feedback:** A further GPT call can summarize performance using score and a sample of wrong answers.

**Pedagogic point:** Correct answers are **never trusted on the client**; grading is **authoritative on the server**.

---

## 12. Resume Analyzer

**Location:** `server/src/modules/resume/resume.service.ts`

1. **Parsing:** PDF text is extracted via a PDF parsing library; DOCX via **mammoth** (raw text).
2. **Analysis:** Truncated text is sent to GPT with **`response_format: json_object`** to return a fixed schema: overall score (0–100), strengths, weaknesses, grammar suggestions, ATS tips, and improvements.
3. **Normalization:** The server clamps the score and ensures list fields are arrays.

---

## 13. Database Model (Conceptual)

Prisma is used with PostgreSQL. Typical entities include **users**, **interviews** (metadata such as role, type, experience, status), **questions** (ordered), **answers**, **transcript chunks** (AI vs user vs system), and **feedback** records. This supports **history**, **results pages**, and **auditability** of what was said.

---

## 14. Glossary of Terms (Useful When Answering Questions)

| Term | Meaning in this project |
|------|-------------------------|
| **FSM (finite state machine)** | Setup phases and interview routing driven by explicit state (e.g., `setupPhase`, `isSetupPhase`). |
| **VAD / endpoint detection** | Client-side detection of speech start/stop using RMS and silence duration. |
| **ASR** | Automatic speech recognition (Whisper). |
| **TTS** | Text-to-speech (OpenAI speech API). |
| **JSON mode** | OpenAI chat parameter forcing valid JSON output for reliable parsing. |
| **Prompt engineering** | Carefully written instructions and examples that steer the LLM for extraction, scoring, and generation. |
| **Two-pass feedback** | First call: scores; second call: prose aligned to those scores. |

---

## 15. Limitations and Honest Scope Notes

- **LLM behavior** depends on model and prompts; outputs should be treated as **assistive**, not legally or professionally certifying competence.
- **Session storage** in memory does not survive server restart and does not scale across multiple server instances without change.
- **Noise and accents** affect Whisper and client VAD; the codebase mitigates with thresholds and transcript filtering but cannot guarantee perfect transcription.

---

## 16. File Map (Primary Implementation)

| Concern | Main files |
|---------|------------|
| GPT: questions, setup validation, analysis, feedback | `server/src/modules/ai/gpt.service.ts` |
| Whisper, TTS, transcript noise filter | `server/src/modules/ai/audio.service.ts` |
| WebSocket auth, routing, sessions | `server/src/modules/websocket/interview.handler.ts` |
| Setup wizard | `server/src/modules/websocket/setup.handler.ts` |
| Q&A and completion / termination | `server/src/modules/websocket/interview-response.handler.ts` |
| Client voice segmentation | `client/src/hooks/useContinuousRecording.ts` |
| MCQ | `server/src/modules/mcq/mcq.service.ts` |
| Resume | `server/src/modules/resume/resume.service.ts` |
| Auth | `server/src/modules/auth/auth.controller.ts`, `server/src/middleware/auth.middleware.ts` |

---

*End of document.*
