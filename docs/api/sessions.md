# Quiz Match & Real-Time Voting Sessions API Specification

Technical specification for real-time classroom quiz matches, countdown voting windows, first-press vote persistence, and the deterministic **>51% Rule** in **Utz'tutor**.

<div align="center">

| 🏠 [Utz'tutor](../../README.md) | 📚 [Docs](../README.md) | ⚙️ [Backend](../../backend/README.md) | 📱 [PWA](../../pwa/README.md) | 🔌 [Infra](../../infra/README.md) |
| :---: | :---: | :---: | :---: | :---: |

📍 [Docs](../README.md) › [REST API](README.md) › **Quiz Sessions** • **Related:** [Quiz API](quiz.md) • [Diagnostic Distractors](../architecture/diagnostic-distractors.md) • [Week 3 Milestone](../milestones/week-3-session-engine.md)

</div>

---

## Endpoint Overview

These endpoints coordinate real-time classroom quiz matches: teacher match initialization, round-by-round progression, monotonic countdown timers, student vote ingestion with database-level first-press locking (`UNIQUE(round_id, student_id)`), and algorithmic evaluation of the >51% Rule for spoken TTS remediation.

| Method | Endpoint | Authorization | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/session` | Teacher, Admin | Create a new quiz session match in lobby state |
| `GET` | `/api/v1/session/current` | Public | Newest lobby/active session, so classroom clients join without an id |
| `GET` | `/api/v1/session/{session_id}` | Public | Public session status, active countdown, and phase-gated question/result |
| `POST` | `/api/v1/session/{session_id}/start` | Teacher, Admin | Open first round and start voting countdown |
| `POST` | `/api/v1/session/{session_id}/vote` | Student, Staff | Ingest a student's vote from a phone or an ESP32 clicker, with first-press locking |
| `POST` | `/api/v1/session/{session_id}/close` | Teacher, Admin | Close the active voting window |
| `POST` | `/api/v1/session/{session_id}/reveal` | Teacher, Admin | Aggregate votes and evaluate >51% Rule |
| `POST` | `/api/v1/session/{session_id}/next` | Teacher, Admin | Advance to next round or complete match |
| `POST` | `/api/v1/session/{session_id}/abandon` | Teacher, Admin | Cancel a match in the lobby or mid-game |
| `GET` | `/api/v1/session/{session_id}/speech` | Teacher, Admin | Spoken misconception explanation (WAV) when the >51% Rule fired |
| `GET` | `/api/v1/session/{session_id}/report` | Teacher, Admin | Performance summary and accuracy statistics |

---

## Detailed Contracts

### <a id="post-session"></a>`POST /api/v1/session`

Creates a new quiz session match in `lobby` state with ordered questions from the question bank.

* **Authorization**: Teacher, Admin
* **Request Body**:
  ```json
  {
    "title": "Math Review 1",
    "topic": "arithmetic",
    "question_ids": ["q_add_001", "q_add_002", "q_add_003"],
    "duration_seconds": 30
  }
  ```
* **Responses**:
  * `201 Created`:
    ```json
    {
      "id": "s_a1b2c3d4e5f6",
      "title": "Math Review 1",
      "topic": "arithmetic",
      "status": "lobby",
      "current_round_index": 0,
      "question_count": 3,
      "current_round": null
    }
    ```
  * `401 Unauthorized`: Missing or invalid session token.
  * `403 Forbidden`: Caller is not a teacher or admin.

---

### <a id="get-session-current"></a>`GET /api/v1/session/current`

Returns the newest session still in `lobby` or `active` state, with the same payload as
`GET /api/v1/session/{session_id}`. One appliance serves one classroom, so student phones and the
HDMI screen poll this instead of typing a session id; a completed session is never "current".

* **Authorization**: Public
* **Responses**:
  * `200 OK`: `SessionStateResponse` (see below).
  * `404 Not Found`: `"No active session."`

---

### <a id="get-session-id"></a>`GET /api/v1/session/{session_id}`

Publicly inspectable state of a session and active round countdown. Polled by student voting clients and projector displays. The round payload is **phase-gated**: `question` (text and options only) appears once the round opens; `result` appears only after the teacher reveals. The correct option and distractor explanations are never present while voting is open.

* **Authorization**: Public
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Responses**:
  * `200 OK` (round open):
    ```json
    {
      "id": "s_a1b2c3d4e5f6",
      "title": "Math Review 1",
      "topic": "arithmetic",
      "status": "active",
      "current_round_index": 0,
      "question_count": 3,
      "current_round": {
        "round_id": "s_a1b2c3d4e5f6_r0",
        "round_index": 0,
        "status": "open",
        "question_id": "q_add_001",
        "duration_seconds": 20,
        "time_remaining": 12.5,
        "starts_in": 0.0,
        "votes_cast": 7,
        "question": { "question_text": "¿Cuánto es 54 + 38?", "options": { "A": "82", "B": "16", "C": "92", "D": "812" } },
        "result": null
      }
    }
    ```
  * `200 OK` (round revealed) — `current_round.result` carries the same `tally` and `decision` that
    `POST /reveal` returned (recomputed read-only from the persisted votes) plus an `explanations`
    map so each student can read the explanation for the option they chose:
    ```json
    {
      "round_id": "s_a1b2c3d4e5f6_r0",
      "status": "revealed",
      "tally": { "counts": { "A": 5, "B": 12, "C": 2, "D": 1 }, "total_votes": 20, "percentages": { "A": 25.0, "B": 60.0, "C": 10.0, "D": 5.0 }, "correct_option": "A", "correct_count": 5, "correct_percentage": 25.0 },
      "decision": { "should_speak": true, "reason": "dominant_distractor_exceeded_threshold", "dominant_distractor": "B", "dominant_percentage": 60.0, "misconception": "added_denominators", "explanation": "Sumaste los denominadores en vez de mantener el común denominador." },
      "explanations": { "B": "Sumaste los denominadores…", "C": "…", "D": "…" }
    }
    ```
  * `404 Not Found`: Session not found.
* **Notes**:
  * `time_remaining` is `null` when no in-memory timer exists for the round (e.g. after a backend restart); clients treat it as "no countdown" rather than "expired".
  * In `lobby` the round is `pending` and `question` is `null`, so the first question is not visible before the teacher starts.
  * `starts_in` is the start countdown left, in seconds, before the round takes votes. Only the first round of a game has one (`QUIZ_START_COUNTDOWN_SECONDS`, default 3, `0` turns it off); later rounds answer `0.0`, and it is `null` like `time_remaining` when no in-memory timer exists. The teacher's phone, the student phones and the classroom screen show a full-screen 3-2-1 while it is above 0. `time_remaining` keeps the round's full `duration_seconds` until the countdown ends: the answer time starts after it.

---

### <a id="post-session-start"></a>`POST /api/v1/session/{session_id}/start`

Transitions session state from `lobby` to `active` and opens the first question round with its countdown timer. The round takes votes after the start countdown (`current_round.starts_in`, 3 s by default; see the notes above). The teacher console starts the game first and loads the class voice afterwards in the background (`POST /api/v1/tts/load`, with a toast for the load and, when the game ends, the unload), so a slow voice such as Qwen3-TTS never delays the start.

* **Authorization**: Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Responses**:
  * `200 OK`: `SessionStateResponse` (status `active`, round 0 status `open`).
  * `404 Not Found`: Session or initial round not found.
  * `409 Conflict`: Session is not in `lobby` state, or a concurrent start already opened its first round.

---

### <a id="post-session-vote"></a>`POST /api/v1/session/{session_id}/vote`

Ingests a student vote. Enforces **first-press locking** at both engine and database layers (`UNIQUE(round_id, student_id)`).

* **Authorization**: Student, Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Request Body**:
  ```json
  {
    "selected_option": "B",
    "response_time_ms": 1450.0
  }
  ```
  The server labels each vote from the caller's session, never from the body. A token issued to
  an ESP32 clicker by [`POST /api/v1/devices/auth`](devices.md#post-devices-auth) records the vote
  as transport `hardware` with that clicker's `device_id`. Any other token, a phone or browser
  login, records it as `web` with no device. A `transport_type` or `device_id` in the body is
  ignored, so a phone cannot pose as a clicker. Clickers vote on this same endpoint, with the
  token that device authentication gave them. A clicker whose token was revoked gets `401`.
  This is the only endpoint that accepts a clicker's token.
* **Responses**:
  * `200 OK`:
    ```json
    {
      "vote_id": "v_a1b2c3d4e5f6",
      "session_id": "s_a1b2c3d4e5f6",
      "round_id": "s_a1b2c3d4e5f6_r0",
      "student_id": 4,
      "selected_option": "B",
      "recorded_at": "2026-09-06 12:00:00"
    }
    ```
  * `400 Bad Request`: Invalid option (not `"A"`, `"B"`, `"C"`, or `"D"`).
  * `401 Unauthorized`: Missing, invalid, expired or revoked session token.
  * `404 Not Found`: Session or active round not found.
  * `409 Conflict`: First-press lock violation (student already voted in this round, from a phone or a clicker), round not in `open` state, or the game's start countdown still running (`"Voting has not started: the countdown is running."`).
  * `422 Unprocessable Content`: Input validation error.

---

### <a id="post-session-close"></a>`POST /api/v1/session/{session_id}/close`

Closes the active voting window immediately, locking out any further vote submissions.

* **Authorization**: Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Responses**:
  * `200 OK`: `SessionStateResponse` with current round status `closed`.
  * `404 Not Found`: Session or active round not found.
  * `409 Conflict`: Round is not in `open` state.

---

### <a id="post-session-reveal"></a>`POST /api/v1/session/{session_id}/reveal`

Reveals round results, aggregates option distribution, and evaluates the deterministic **>51% Rule**.

$$\text{trigger\_audio} \iff \exists d \in \text{Distractors} : \frac{\text{votes}(d)}{\text{total\_votes}} > 0.51$$

* **Authorization**: Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Responses**:
  * `200 OK`:
    ```json
    {
      "round_id": "s_a1b2c3d4e5f6_r0",
      "status": "revealed",
      "tally": {
        "counts": { "A": 5, "B": 12, "C": 2, "D": 1 },
        "total_votes": 20,
        "percentages": { "A": 25.0, "B": 60.0, "C": 10.0, "D": 5.0 },
        "correct_option": "A",
        "correct_count": 5,
        "correct_percentage": 25.0
      },
      "decision": {
        "should_speak": true,
        "reason": "dominant_distractor_exceeded_threshold",
        "dominant_distractor": "B",
        "dominant_percentage": 60.0,
        "misconception": "added_denominators",
        "explanation": "Sumaste los denominadores en vez de mantener el común denominador."
      }
    }
    ```
  * `404 Not Found`: Session or active round not found.
  * `409 Conflict`: Round is not in `closed` state.

---

### <a id="post-session-next"></a>`POST /api/v1/session/{session_id}/next`

Advances the session to the next question round, or marks the match as `completed` if the final question has concluded. Only an `active` session whose current round is `revealed` moves on, so a second tap on "Siguiente" cannot skip a question.

* **Authorization**: Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Responses**:
  * `200 OK`: `SessionStateResponse` with incremented `current_round_index` and round status `open`, or session status `completed`.
  * `404 Not Found`: Session not found.
  * `409 Conflict`: Session not `active` (still in the lobby or already finished), current round not yet `revealed` (a repeated tap), or a concurrent request already opened the next round.

---

### <a id="post-session-abandon"></a>`POST /api/v1/session/{session_id}/abandon`

Cancels a match the teacher no longer wants: from the lobby, or at any point once it started (a question open, closed or revealed). The session becomes `abandoned` with an `ended_at` time, so it leaves `GET /session/current`; a round still open for votes is closed and its countdown stopped, so a later press gets `409`. Other rounds keep the status they had. On the teacher console it is **Cancelar** in the lobby (one tap) and during the match (a two-second hold, because it ends the match for the whole class). Student phones and the classroom screen go back to waiting.

* **Authorization**: Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Responses**:
  * `200 OK`: `SessionStateResponse` with session status `abandoned`.
  * `403 Forbidden`: Caller is a student.
  * `404 Not Found`: Session not found.
  * `409 Conflict`: The match already ended (`completed` or `abandoned`).

---

### <a id="get-session-speech"></a>`GET /api/v1/session/{session_id}/speech`

Synthesizes the misconception explanation of the **current closed or revealed round** as offline speech, so
the teacher's device reads out loud *why* the answer the class shared is wrong. The rule is
re-evaluated server-side from the persisted votes: a client cannot make the appliance speak for a
round that did not trigger it. Allows speculative pre-fetching during the `closed` status before `reveal`.

* **Authorization**: Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Query Parameters**:
   * `lang` (`string`, optional, default `es`): `es` (Spanish, routed through Qwen3-TTS ->
     Sherpa-ONNX -> Piper -> eSpeak), `quc` (K'iche': the MMS voice, then eSpeak only when
     `TTS_VOICE_QUC` names an installed voice) or `kek` (Q'eqchi': the MMS
     voice only). A Mayan request never falls back to a Spanish voice. The MMS voices come from
     `./run.py --download-models mayan` (see [Voice Feedback §5](../architecture/voice-feedback.md#5-mayan-language-routing-kiche-quc-and-qeqchi-kek)).
     They read the **Spanish** script below: there are no K'iche' or Q'eqchi' explanations yet.
* **Spoken script**: `Atención: {dominant_percentage} por ciento del grupo respondió {option}.` +
  the distractor explanation + `La respuesta correcta es {correct}.` Arithmetic is rewritten into
  words before synthesis (`6/8` → *seis sobre ocho*, `75%` → *setenta y cinco por ciento*).
* **Responses**:
  * `200 OK`: `audio/wav` RIFF stream (`Cache-Control: no-store`), synthesized by the selected
    offline tier on the appliance. Qwen3-TTS is the primary quality tier; Sherpa-ONNX and Piper
    are faster fallbacks, and eSpeak-ng is the ultimate robotic safety net. Repeated requests
    return instantly from a bounded in-memory LRU cache (32 entries max).
  * `403 Forbidden`: Student device; only the teacher's client may pull the audio.
  * `404 Not Found`: Session, active round, or its question not found.
  * `409 Conflict`: Round is still active (`open` / `pending`), or the >51% Rule did not trigger (detail names the
    evaluator `reason`, e.g. `majority_correct`, `tie_between_distractors`).
  * `422 Unprocessable Entity`: `lang` outside `es` / `quc` / `kek`.
  * `500 Internal Server Error`: Synthesizer ran but crashed or produced no audio.
  * `503 Service Unavailable`: Voice engine is disabled (`TTS_ENABLED=false`), missing required models,
    or no voice is configured for the requested language.

**Configuration** (`.env`): `TTS_ENABLED`, `TTS_ENGINE` (default `auto`: `qwen3-tts` -> `sherpa` -> `piper` -> `espeak` for Spanish, `mms` for K'iche'/Q'eqchi'; explicit options also include `kokoro`, `mms`),
`TTS_ESPEAK_BINARY`, `TTS_VOICE` (default `es-419`), `TTS_VOICE_QUC`, `TTS_WORDS_PER_MINUTE` (default `150`),
`TTS_PITCH`, `TTS_AMPLITUDE`, `TTS_TIMEOUT_SECONDS`, `TTS_MAX_CHARS`,
`TTS_PIPER_BINARY`, `TTS_PIPER_MODEL_DIR` (default `/opt/utztutor/models/tts`),
`TTS_PIPER_MODEL_ES` (default `es_ES-sharvard-medium.onnx`), `TTS_PIPER_SPEAKER_ES` (default `1`),
`TTS_MMS_MODEL_DIR` (default `mms`, under `.cache/models/tts` or `TTS_PIPER_MODEL_DIR`), `TTS_MMS_SPEAKING_RATE` (default `0.8`),
`TTS_PIPER_LENGTH_SCALE` (default `1.12`), `TTS_PIPER_NOISE_SCALE` (default `0.35`),
`TTS_PIPER_NOISE_W_SCALE` (default `0.45`), `TTS_QWEN_BINARY`, `TTS_QWEN_GGUF_PATH`, `TTS_QWEN_THREADS`,
`TTS_QWEN_CONTEXT` (default `1024`), `TTS_QWEN_BATCH` (default `128`).

---

### <a id="get-session-report"></a>`GET /api/v1/session/{session_id}/report`

Retrieves summary performance statistics, participation metrics, and average classroom accuracy for a completed quiz match.

* **Authorization**: Teacher, Admin
* **Path Parameters**:
  * `session_id` (`string`, required): Unique session identifier.
* **Responses**:
  * `200 OK`:
    ```json
    {
      "session_id": "s_a1b2c3d4e5f6",
      "title": "Math Review 1",
      "topic": "arithmetic",
      "status": "completed",
      "total_rounds": 3,
      "total_votes_cast": 58,
      "average_accuracy_percentage": 70.69
    }
    ```
  * `404 Not Found`: Session not found.

---

## Related Specifications

* **[Diagnostic Distractors](../architecture/diagnostic-distractors.md)**: Conceptual misconception taxonomy.
* **[Database Schema & ER Model](../database/README.md)**: Tables `quiz_sessions`, `quiz_session_rounds`, and `quiz_session_votes`.
* **[Week 3 Milestone Summary](../milestones/week-3-session-engine.md)**: Engine architecture and test coverage metrics.
