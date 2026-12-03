<h1 align="center">Utz'tutor</h1>

<p align="center">
  <a href="https://github.com/GabGP/TutorBox/actions/workflows/ci-backend.yml"><img src="https://github.com/GabGP/TutorBox/actions/workflows/ci-backend.yml/badge.svg" alt="Backend CI"></a>
</p>

<div align="center">

| 🏠 **Utz'tutor** | 📚 [Docs](docs/README.md) | ⚙️ [Backend](backend/README.md) | 📱 [PWA](pwa/README.md) | 🔌 [Infra](infra/README.md) |
| :---: | :---: | :---: | :---: | :---: |

📍 **Root Overview** • **Quick Links:** [Architecture](docs/README.md#1-system-architecture--appliance-modes) • [Roadmap](docs/milestones/roadmap.md) • [API Hub](docs/api/README.md) • [Database Schema](docs/database/README.md)

</div>

<p align="center">
  <strong>A classroom AI tutor in a box, for rural schools with no internet at all.</strong><br>
  A small computer and a Wi-Fi router turn any classroom into an interactive maths lesson: students answer on their phones or on cheap button clickers, and the box spots common mistakes and explains them out loud, in Spanish or a Mayan language (K'iche' or Q'eqchi').
</p>

<p align="center">
  <img src="docs/media/classroom-quiz.webp" width="860" alt="A classroom quiz from start to finish: the teacher picks fractions from the question bank, where every wrong answer is tagged with the mistake behind it; three students connect; answers come in live; most students picked the same wrong answer, so the app flags the misconception and reads the explanation aloud; the classroom screen shows the results and then the next question">
</p>

<p align="center">
  <sub>A real session on a development machine: the teacher builds a fractions quiz, students join, and when most of the class falls for the same wrong answer, the box explains that specific mistake aloud.</sub>
</p>

> [!NOTE]
> Work in progress: this is an engineering capstone project under active development.

---

## Why it exists

Many schools in rural Guatemala have no internet and few resources, and many students grow up speaking a Mayan language, such as K'iche' or Q'eqchi', as well as Spanish. Utz'tutor brings an AI tutor to them anyway: everything, including the language model and the voices, runs on a box in the classroom. Nothing ever needs a connection.

---

## What it does

- **Three modes in one box:** a [classroom quiz](#classroom-quiz) the whole class plays together, a [Socratic tutor](#a-tutor-that-never-gives-the-answer) for practice after class, and [take-home apps](#take-home-apps) with offline games for each grade.
- **Wrong answers that teach.** Every wrong option is designed around a specific mistake ("divided only the numerator", "subtracted to simplify"), so the results show *why* students got it wrong, not just how many.
- **Speaks up when the class is stuck.** If more than 51% of the students pick the same wrong answer, the box explains that mistake aloud, offline, in Spanish, K'iche' or Q'eqchi'. The explanations themselves are still written in Spanish only: the Mayan voices read them until native speakers translate them.
- **AI that is kept honest.** Small local language models on the box (`qwen2.5:3b` for quizzes and `DeepSeek-R1-Distill-Qwen-1.5B` for the tutor, via Ollama) write new questions and assist students, but a computer algebra engine (SymPy) [checks the maths](#ai-that-is-kept-honest) every time. The model never decides what is correct.
- **Works with or without phones.** Students answer on a phone or on an [ESP32 clicker](#clickers-for-students-without-phones) with four buttons and a light.
- **Safe for kids.** Students log in with a PIN that's stored hashed, never in plain text, and the network is a closed local Wi-Fi.

---

## Classroom quiz

The recording at the top: the teacher picks questions from a bank of 66 (or has new ones written, below), students join, and the results show not just who was right but which mistake the class made. When most of the class falls for the same one, the box explains it out loud, and after the game the teacher gets a short report of the mistakes that keep coming up.

---

## AI that is kept honest

<p align="center">
  <img src="docs/media/ai-questions.webp" width="860" alt="The teacher picks Fractions and asks for 3 new questions; the screen shows the model writing each one, checking the calculations, saving it and designing the wrong options; question 2 turns red and is dropped; the result reads 2 of 3 questions ready, in 1 min 17 s">
</p>

<p align="center">
  <sub>Three fraction questions generated on the box. Question 2 failed the check and was dropped.</sub>
</p>

The teacher picks a topic and `qwen2.5:3b` writes the questions, each with one right answer and three wrong options built around known mistakes. Before anything reaches the class, SymPy works every problem out on its own:

- the answer marked as correct must equal what SymPy computes,
- no wrong option may secretly be correct too,
- and each wrong option must name a mistake from that topic's list.

A draft that fails goes back to the model with the reason; after three tries the question is dropped. In this recording the model marked **2/5** as the answer to a question whose answer is **1/2**: SymPy caught it, and the question never made it into the game. The teacher can still read and edit every question, including the explanations, in the question bank.

---

## A tutor that never gives the answer

<p align="center">
  <img src="docs/media/tutor-chat.webp" width="860" alt="Left, the classroom TV in tutor mode: 'Practise with the tutor', the address to open, and live totals of students connected, problems solved and students asking for help. Right, a student's phone: she asks how much 3/4 + 1/8 is, the tutor asks what the problem wants her to do, she answers 4/12, the tutor gives hint 1 of 3 about the denominators, she answers 6/8 + 1/8 = 7/8 and the tutor congratulates her; the TV's solved counter goes up">
</p>

<p align="center">
  <sub>A real practice chat on a student's phone, with the classroom TV in tutor mode.</sub>
</p>

After class, students practise on their phones. When an answer is wrong, the tutor works out *which* mistake it was (4/12 means the tops and the bottoms were added) and replies with a hint from a ladder of up to three, never with the answer. Built-in hints are served deterministically right away, while `DeepSeek-R1-Distill-Qwen-1.5B` handles concept questions (and optional hint rewording when enabled); an output guard discards any reply that reveals the answer, loses the problem's numbers or stops asking a question, falling back to the planned hint. The classroom TV only shows totals (connected, solved, asking for help), never names.

---

## Take-home apps

<p align="center">
  <img src="docs/media/take-home.webp" width="860" alt="Left, the classroom TV: 'Take Q'uq' home!' with the address to download the app. Right, the first-grade app on a phone: the child picks a character and types her name, an adventure map with levels for measurement, geometry, problems, arithmetic, sets and patterns, then a game asking where the quetzal is, where the rabbit is and who is up, ending with three stars">
</p>

<p align="center">
  <sub>The first-grade app: pick a character, follow Q'uq' the quetzal across the map, and play.</sub>
</p>

In take-home mode the box serves an Android app for each grade (first, second and third) at `/descargas`. Once installed it works with no connection at all: short "look, listen, tap" games that need no reading, one level per competency of the national curriculum (CNB), with progress saved on the phone. Families who don't read Spanish can listen to the install steps in K'iche' or Q'eqchi' on the same page; the box makes those audio guides itself, offline (see [the generator](pwa/tts-tests/instructions.md)).

---

## Clickers for students without phones

<p align="center">
  <img src="docs/media/clicker.webp" width="860" alt="Left, the teacher's screens: a new clicker ESP32-A4CF12 appears by itself with no student, the teacher assigns it to mateo, the lobby shows mateo connected through the clicker, a question opens and three answers arrive, and the result shows 2 of 3 chose 2/12. Right, a drawing of the clicker whose light blinks magenta while unassigned, turns green when assigned, blinks white while the question is open, and turns green after button A is pressed">
</p>

<p align="center">
  <sub>The clicker on the right is a drawing, but its light follows the real firmware, which ran here in its PC simulator and voted as mateo.</sub>
</p>

A clicker is a small ESP32-C3 board with four answer buttons and one light. It joins the box's Wi-Fi by itself and appears in the teacher's list; the teacher assigns it to a student once. When a question opens the light blinks white, the student presses A, B, C or D, and the light turns green when the vote is counted. The [build and flashing guide](firmware/clicker/README.md) covers the parts, the wiring and what every light means.

---

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/media/classroom-screen.jpg" alt="Classroom display: the question 'How much is 5/10 simplified?' with four large coloured answers and a countdown">
      <br><sub><b>The classroom display,</b> on the projector or TV over HDMI.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="docs/media/group-report.jpg" alt="Group summary after the game: 67% average, 6 answers to 2 questions, the hardest question was 8/12 with 33% correct, and the repeated mistake: 2 students chose 2/12 because they divided only the numerator">
      <br><sub><b>After the game,</b> a report of the hardest questions and the mistakes that keep coming up.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/media/question-bank.jpg" alt="Question editor for 'How much is 8/12 simplified?': options A to C are labelled with the misconception behind them and feedback for the student, D is marked correct">
      <br><sub><b>The question bank.</b> Each wrong option names the mistake behind it and the feedback the student gets.</sub>
    </td>
    <td valign="top">
      <img src="docs/media/analytics.jpg" alt="Weekly quiz analytics: 67% overall accuracy across 48 answers from 6 students, Arithmetic as best and most improved topic (+33 pts) and Fractions as hardest (50%), per-topic bars with week-over-week changes, and the top five repeated misconceptions">
      <br><sub><b>Weekly analytics.</b> Accuracy by topic against the week before, plus the misconceptions students fall for most.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/media/tts-settings.jpg" alt="Teacher settings sheet with the Voice section expanded: Spanish selected, Qwen3-TTS voice base-default set as default ('Predeterminada'), and a button to play a voice sample">
      <br><sub><b>Offline voice settings.</b> Pick Spanish, K'iche' or Q'eqchi', choose the default voice for the lesson, and play a sample.</sub>
    </td>
    <td valign="top">
      <img src="docs/media/metrics.webp" alt="Appliance health panel ('Estado del Jetson') showing simulated 8 GB Jetson Orin Nano readings across a workload cycle: 6 CPU cores at idle (16% CPU, 8% GPU, 1.2 GB free RAM, 55.1 °C, 7.83 W, gemma4:e2b and piper loaded), spiking under load (89% CPU across 6 cores at 1510 MHz, 99% GPU at 624 MHz, 73.1 °C, 14.86 W), and clicking 'Liberar memoria' to unload both models and free 3.4 GB back to 4.6 GB free RAM">
      <br><sub><b>Appliance health monitor.</b> Processor, GPU, memory, thermals, power and loaded models, with a button to release unused models and voices, shown here with simulated Jetson Orin Nano readings.</sub>
    </td>
  </tr>
</table>

<sub>The interface is in Spanish, as used in the classroom. Everything shown was recorded on a development machine with the real app and backend; in the AI questions recording a stand-in replaced the local model, and the tutor gave its built-in hints without the model rewording them.</sub>

---

## The hardware

| Part | What it does |
| :--- | :--- |
| **NVIDIA Jetson Orin Nano** (8 GB) | The box: serves the web app, runs the language model, the voices, the maths engine and the database, and drives the classroom display over HDMI. |
| **GL.iNet GL-AR300M16 router** | A private Wi-Fi network called `Utz'tutor` that students' phones join. |
| **ESP32-C3 clickers** | Cheap physical answer buttons for students without phones. |

All of it works 100% offline.

---

## Run it

For development you need [uv](https://docs.astral.sh/uv/) and `pnpm`; one command does the rest:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh   # install uv, if needed
./run.py
```

`run.py` checks what's installed, builds the web app, sets up the database, loads the question bank and starts the server. Then open:

| Who | Address |
| :--- | :--- |
| Teacher | `http://localhost:8000/maestro/` |
| Students | `http://localhost:8000/alumno/` |
| Classroom display | `http://localhost:8000/pantalla/` |
| API documentation | `http://localhost:8000/docs` |

A first teacher account, `teacher1`, is created automatically; change its PIN before real use (see the [authentication docs](docs/api/auth.md)).

- **Without the language models** the question bank and quizzes still work; generating new questions and running model-assisted tutor turns uses Ollama on `http://127.0.0.1:11434/v1` on the classroom kit (or any OpenAI-compatible server via `SLM_BASE_URL`, defaulting to `http://127.0.0.1:8080/v1`).
- **Voices:** without the neural voice models it falls back to eSpeak-ng. Download better voices with `./run.py --download-models all` (or `minimal`, `kokoro`, `qwen`, `mayan`). `mayan` fetches the K'iche' and Q'eqchi' voices (Meta MMS-TTS): the classroom explanations in those languages and the install audio guides on `/descargas`.
- **A real classroom kit** (the Jetson and its router) is set up with Ansible: follow the [kit setup guide](infra/ansible/README.md), which runs `./run.py --prepare`.

---

## How it's built

```mermaid
graph TD
    Students["Phones & ESP32 clickers"] <-->|Wi-Fi| Router["Local router<br/>(no internet)"]
    Router <--> Nginx["Nginx"]
    subgraph Box ["Jetson Orin Nano"]
        Nginx <--> API["FastAPI backend<br/>(REST API + React web app)"]
        API <--> SymPy["SymPy: checks all the maths"]
        API <--> DB[("SQLite (WAL)")]
        API <--> LLM["Ollama (local SLMs):<br/>qwen2.5:3b (quiz)<br/>DeepSeek-R1-Distill-Qwen-1.5B (tutor)"]
        API <--> Voice["Offline voices:<br/>Qwen3-TTS (llama.cpp) → Sherpa → Piper → eSpeak<br/>MMS-TTS for K'iche' and Q'eqchi'"]
        API --> HDMI["Classroom display (HDMI)"]
    end
```

- **Backend:** Python 3.11+, FastAPI (REST + HTTP polling), SQLite in WAL mode with versioned migrations.
- **Frontend:** React 19, TypeScript and Vite web app served same-origin by FastAPI behind Nginx, plus offline Android WebView apps (Grades 1–3) in `pwa/tareas/`.
- **Maths:** SymPy is the only authority on whether an answer is correct.
- **Language models:** `qwen2.5:3b` (quiz generation) and `DeepSeek-R1-Distill-Qwen-1.5B-GGUF:Q8_0` (Socratic tutor) through Ollama, loaded on demand so they share the Jetson's 8 GB memory with the voice engine.
- **Voices:** `Qwen3-TTS 1.7B Base` (via CUDA-patched `llama.cpp`) for the best Spanish, falling back to Sherpa-ONNX, Piper and finally eSpeak-ng so there is always a voice. For the Mayan languages, Meta MMS-TTS voices (K'iche' and Q'eqchi', ONNX on the CPU) speak the classroom explanations and make the take-home install guides.

```text
TutorBox/
├── backend/    # FastAPI app: quiz sessions, Socratic tutor, SymPy checks, voices, database
├── pwa/        # teacher, student and classroom-display web apps
├── firmware/   # ESP32-C3 clicker firmware and a PC simulator
├── infra/      # Ansible kit setup, Nginx, systemd, captive portal, router guides
├── tools/      # launcher modules, voice model downloader, benchmarks
├── docs/       # architecture, pedagogy, API and database documentation
└── run.py      # one-command startup
```

---

## Documentation

- [Documentation portal](docs/README.md)
- [The three modes](docs/architecture/three-modes.md) and [how wrong answers diagnose mistakes](docs/architecture/diagnostic-distractors.md)
- [Voice feedback](docs/architecture/voice-feedback.md)
- [REST API](docs/api/README.md) and [database](docs/database/README.md)
- [Backend developer guide](backend/README.md)

---

Made by [@GabGP](https://github.com/GabGP) and [@guillermo-martinez42](https://github.com/guillermo-martinez42).
