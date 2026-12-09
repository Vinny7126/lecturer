# `/lecturer` — Adaptive University Lecturer Skill (LearnHarness Edition)

An adaptive university course lecturer skill for **Google Antigravity** combining course-faithful instruction (Slides, Textbooks, Exercises, and optional `book-to-skill` / `graphify` knowledge bases) with LearnHarness pedagogy (**Measure → Plan → Teach → Practice**, plus stateless **Quick Review**) and a persistent **Knowledge Graph**.

---

## Key Features

- **Interactive Intent Launcher (`/lecturer`):** Opens with a zero-mutation menu in new chats so you can pick **Normal Study**, **Quick Review**, **Practice Mode**, **Incremental Sync**, **Guided Exercise Solving**, or **Course Overview / Anki Export**.
- **Low-Token Incremental Sync & Protected Folders:** Detects newly uploaded lecture files without re-reading old materials, asks confirmation before organizing loose files, and strictly ignores project folders (`BTL/`, `Project/`, `GroupProject/`, `Lab/`, `Report/`, `Code/`, `.git/`, `.vscode/`).
- **Two-Tier Inactivity Retention Gate (`>= 80%`):**
  - `3 < days <= 7`: 5–8 questions focused (~60%) on the 1–2 most recent modules + shaky nodes.
  - `days > 7`: 10–15 cumulative questions from Chapter 1 up to your current module.
- **Consistent Exam Format:** Supports `Quiz (MCQ + short "explain why" checks)`, `Essay (Tự luận)`, or `Mix` across Module Quizzes, Retention Tests, and topic-blind Practice Mode.
- **Visual & Scientific Rigor:** Auto-crops figures from PDFs (`PyMuPDF`) and extracts PPTX slide images directly into `Antigravity/assets/`, embeds them inline, and verifies STEM calculations with Python.
- **Clean Workspace Output:** Keeps all generated files (`study_progress.md`, `knowledge_graph.json`, `notes/`, `assets/`, `license/`, `flashcards.tsv`) strictly inside `Antigravity/`.

---

## Installation

1. Clone this repository into your agent's global skills directory (or a course workspace's `.agents/skills/` folder):

   ```bash
   # Antigravity — Windows (PowerShell)
   git clone https://github.com/Vinny7126/lecturer.git "$HOME\.gemini\config\skills\lecturer"

   # Antigravity — macOS / Linux
   git clone https://github.com/Vinny7126/lecturer.git ~/.gemini/config/skills/lecturer

   # Claude Code / Codex (cross-platform)
   git clone https://github.com/Vinny7126/lecturer.git ~/.claude/skills/lecturer
   # or:
   git clone https://github.com/Vinny7126/lecturer.git ~/.agents/skills/lecturer
   ```

2. Install Python dependencies for PDF figure cropping and PPTX image extraction:

   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

Open any course workspace in Antigravity and type:

```text
/lecturer
```

Or invoke a specific mode directly:
- `/lecturer ôn nhanh chương 2` — Stateless Quick Review without modifying progress.
- `/lecturer luyện tập tổng hợp` — Topic-blind Practice Mode across studied modules.
- `/lecturer cập nhật tài liệu mới` — Incremental sync of newly added slides/exercises.

---

## Recommended Models (Speed & Quota Hygiene)

- **Regular Study, Quick Review, Quizzes & Exercises:** Use a **Flash** or **Medium** model (e.g., Gemini Flash / Hydrogen Medium). STEM calculations are verified deterministically via Python (`py_exec`), so heavy reasoning models (e.g., Carbon High / Pro) are unnecessary for everyday lessons and burn quota faster.
- **When to use High / Pro models:** Only when tackling difficult exam problems, multi-step mathematical/theoretical proofs, or running initial `book-to-skill` extraction on dense textbooks.

---

## Using with Web AI (ChatGPT, Claude.ai, DeepSeek, Gemini App)

If you are not using a coding agent (Antigravity / Claude Code / Codex), use the standalone prompt in [`PROMPT_FOR_CHAT_AI.md`](./PROMPT_FOR_CHAT_AI.md):

- **ChatGPT (Custom GPT / Projects):** Paste `PROMPT_FOR_CHAT_AI.md` into **Instructions** and upload your `Slides` / `Books` / `Exercises` PDFs to **Knowledge**.
- **Claude.ai (Projects):** Paste `PROMPT_FOR_CHAT_AI.md` into **Project Instructions** and attach your course PDFs to **Project Knowledge**.
- **Gemini App (Gems):** Create a new **Gem**, paste `PROMPT_FOR_CHAT_AI.md` into **Instructions**, and upload your course files.
- **DeepSeek / Standard Chat:** Paste `PROMPT_FOR_CHAT_AI.md` as your **first message** alongside your uploaded course PDFs. Save the `[PROGRESS SNAPSHOT]` block printed at the end of a module to resume in a new chat.

---

## Repository Structure

```text
lecturer/
├── SKILL.md                         # Skill definition & execution workflow (Agentic tools)
├── PROMPT_FOR_CHAT_AI.md            # Standalone prompt for ChatGPT, Claude, DeepSeek, Gemini App
├── README.md                        # Setup & usage guide
├── references/
│   └── learnharness-pedagogy.md     # Pedagogical templates, schemas & rules
├── scripts/
│   ├── graph_helper.py              # Knowledge graph, retention check & Anki export CLI
│   └── pdf_helper.py                # PDF inspection, smart-crop & PPTX image extractor
├── requirements.txt
└── .gitignore
```
