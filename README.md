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
   git clone https://github.com/<your-username>/lecturer.git "$HOME\.gemini\config\skills\lecturer"

   # Antigravity — macOS / Linux
   git clone https://github.com/<your-username>/lecturer.git ~/.gemini/config/skills/lecturer

   # Claude Code / Codex (cross-platform)
   git clone https://github.com/<your-username>/lecturer.git ~/.claude/skills/lecturer
   # or:
   git clone https://github.com/<your-username>/lecturer.git ~/.agents/skills/lecturer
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

## Repository Structure

```text
lecturer/
├── SKILL.md                         # Skill definition & execution workflow
├── references/
│   └── learnharness-pedagogy.md     # Pedagogical templates, schemas & rules
├── scripts/
│   ├── graph_helper.py              # Knowledge graph, retention check & Anki export CLI
│   └── pdf_helper.py                # PDF inspection, smart-crop & PPTX image extractor
├── requirements.txt
└── .gitignore
```
