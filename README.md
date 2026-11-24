# Supervisor-Agent

A Claude Code project that simulates PhD-thesis supervisor feedback across the six-step thesis writing method taught by Prof. Chng Eng Siong (NTU).

> Built so supervisors and students stop re-explaining the same structural feedback. Drop a document in, the right review skill loads automatically.

---

## Important: scope and responsible use

This repository was created to **automate the revision and polishing aspect of PhD thesis writing**. It is not intended for writing a thesis from scratch. The agent reviews, critiques, and suggests improvements to drafts the student has already written. The intellectual contribution, argumentation, and original content must come from the student.

All NTU students and researchers using this tool must follow the university's guidelines on generative AI in research: **<https://www.ntu.edu.sg/research/resources/use-of-gai-in-research>**

Key points from that policy that apply directly to this tool:

- **Disclosure is mandatory.** Any use of generative AI beyond basic spelling/grammar correction must be declared in the Statement of Originality. State the tool name, version, purpose, and extent of involvement.
- **Authorship remains with the student.** Generative AI cannot be listed as an author, PI, or collaborator. The student is fully responsible for the content of their thesis, including any text revised with AI assistance.
- **Verify everything independently.** The agent's suggestions may be inaccurate, biased, or incomplete. Students must check every revision against the source material and their own understanding.
- **Do not upload confidential data.** Do not feed unpublished experimental results, personal data, or restricted datasets into external AI platforms unless you have confirmed compliance with NTU's data privacy requirements.
- **Stricter rules prevail.** If your funding body, journal, or examination committee imposes tighter restrictions on AI use than NTU's policy, follow those instead.

The agent is calibrated on real supervisor feedback on two students' theses (Fabian Ritter Gutierrez and Duc-Tuan Truong) and on how each comment was addressed, plus the structure of two finished lab theses (John Dennis 2014, Hu Yuchen 2025). All of it lives in [`lab_thesis/`](lab_thesis/README.md). It reflects one supervisor's style. Students are encouraged to add their own comment log (see [Contributing calibration material](#contributing-calibration-material) below) so the agent can learn from more theses and topics.

---

## Quick start

1. Clone this repository anywhere on your machine:
   ```
   git clone git@github.com:FabianRitter/supervisor-agent.git
   ```
2. Launch Claude Code **from the directory that contains your documents** and point `--add-dir` at the cloned repository:
   ```
   claude --dangerously-skip-permissions --add-dir /path/to/this/claude-skills-repository
   ```
   - `--dangerously-skip-permissions` lets the agent run tools without a permission prompt for every Read / Bash call during a review.
   - `--add-dir` grants the agent access to this repository so it can load the skills in `.claude/skills/`. Supply additional `--add-dir` flags if your documents live in multiple places.
3. Attach or reference the student's document in the prompt. Examples:
   - "Review the abstract in `abstract.md`"
   - "Check my writing plan at `thesis_outline.md`"
   - "Supervisor feedback on Chapter 3 at `chapter3.tex`"
4. The agent auto-detects what **stage** the document represents and runs the matching review skill. No flags, no setup, no configuration.

If the auto-detection picks the wrong stage, override it explicitly:

- **"revise stage 1"**: review as an abstract (single short prose block).
- **"revise stage 2"**: review as a list of research questions / writing plan.
- **"revise stage 5"**: review as point-form answers under the Step-2 questions.
- **"revise stage 6"**: review as a full chapter draft (prose / LaTeX).

---

## The six stages

| Step | What the student submits | Skill that reviews it |
|---|---|---|
| 1 | Abstract | `supervisor-feedback` (abstract scope) |
| 2 | List of research questions, numbered by chapter and section | `list-of-questions` |
| 3 | Figures | *Not automated: manual supervisor review* |
| 4 | Thesis template integrated with Steps 1 to 3 | *Not automated* |
| 5 | Bullet-form **answers** placed under each Step-2 question | `point-form-answers` |
| 6 | Full chapter prose / LaTeX | `supervisor-feedback` + `academic-writing` |
| 6a | Annotated PDF + matching `.tex` source: apply the comments | `feedback-revision` |

The method itself is documented in Aaron Kwok's tutorial, [cyaaronk/thesis_writing_tutorial](https://github.com/cyaaronk/thesis_writing_tutorial) (one folder per step). This repository contains only the agent and its calibration material.

---

## What each skill does

### `supervisor-feedback` (stages 1 and 6)

Simulates Prof. Chng's review of an abstract or a chapter of prose: a structural pass (numbers behind result claims, counts that agree across abstract, Ch. 1 and chapters, chapter openings, history, results tables, figures, the blueprint's chapter layout), then line-level annotations with labels (`MISSING-NUMBERS`, `COUNT-MISMATCH`, `DENSE-OPENING`, `NO-HISTORY`, `VERBOSE`, `AI-TELL`, `OVERCLAIM`, and more) and three severities (`MUST-FIX`, `SHOULD-FIX`, `MINOR`), then a verdict. Each label comes with the fix that passed his review.

### `list-of-questions` (stage 2)

Reviews the writing plan: the numbered chapter and section hierarchy of bullet questions. Catches the supervisor's structural concerns:

- **Pyramid**: every section opens broad (what, why, history) before narrowing to mechanism. *"The idea is to present big to small."*
- **History of methods**: each literature subsection asks how long the problem has been around and why it is still relevant.
- **Results tables**: each surveyed area asks what existing methods achieve on which corpus, reused in the contribution chapter.
- **Gap placement**: research gaps sit next to the literature that exposes them, not in one closing section.
- **Explicit chapter mapping and consistent counts**: Ch. 2 states which theme motivates which contribution chapter, and the abstract, Ch. 1 and the chapter list agree on the number of problems and chapters.
- **No duplicate related work**: contribution chapters do not re-review Ch. 2.
- **Figure suggestions**: where prose cannot carry the point, a figure is proposed (not required).
- **Terseness**: bullets are questions, not statements, one clause each.

### `point-form-answers` (stage 5)

Reviews the Step-5 artefact: each Step-2 question with short bullet answers underneath. Enforces:

- **Consistency with the approved Step-2 plan.** New subsections, edited questions, or missing answers are flagged.
- **Terseness and evidence.** No paragraphs of prose, no LaTeX, no overclaiming, numbers only where results are claimed, and an experiment planned for every claimed result. If the student has skipped to Step 6, the skill flags `STAGE-JUMP` and hands off.

### `feedback-revision` (stage 6a)

Companion to `supervisor-feedback`. Use when the feedback **already exists** as PDF annotations (highlights, strike-outs, sticky notes) and the student wants old-text → new-text pairs against the LaTeX source rather than a fresh simulated review. Extracts annotations with `pikepdf`, maps each comment to the `.tex` passage it refers to, and produces minimal-diff revisions that preserve `\cite{}`, `\ref{}`, and `\label{}` commands.

### `academic-writing` (reference, loaded on demand)

The lab's prose rules, shared by the other skills: what ES checks on every student, prose rules, the fix patterns that passed his review (mostly deletions), thesis vs paper conventions, and a pre-submission pass (citation fidelity, headline numbers, terminology, bibliography, front matter). Voice is not imposed: the agent matches the student's own approved text.

---

## Example session

```
$ cd ~/my-thesis
$ claude --dangerously-skip-permissions --add-dir ~/supervisor-agent

> Check the writing plan at thesis_outline.md

[auto-detects: chapter/section hierarchy of question bullets, no answers → stage 2]
[loads list-of-questions skill]

## Structural Issues
1. [MUST-FIX] §2.5 still collects research gaps in one closing section. Embed them at the end of §2.3 and §2.4 respectively.
2. [MUST-FIX] Counts: the abstract questions name two research directions, but the plan has three contribution chapters.
...

## Section-by-Section
### Chapter 2 Literature Review
[PYRAMID] §2.1.1 first bullet jumps straight to the mechanism of one model. Add an opening bullet about the field's history and current relevance.
...

## Summary Verdict
The plan is structurally close; the main remaining issues are the embedded-gap refactor in §2.5 and one consistent count of contributions. Not ready for Step 5 yet. One more Step-2 revision should close it.
```

---

## Project layout

```
supervisor-agent/
├── README.md                     ← this file
├── CLAUDE.md                     ← stage router, loaded by Claude Code
├── CHANGELOG.md
├── .claude/skills/
│   ├── supervisor-feedback/SKILL.md
│   ├── list-of-questions/SKILL.md
│   ├── point-form-answers/SKILL.md
│   ├── feedback-revision/SKILL.md
│   └── academic-writing/SKILL.md
└── lab_thesis/                   ← calibration material (see lab_thesis/README.md)
    ├── blueprint.md              ← thesis / chapter / section / paragraph standard
    ├── duc-tuan/supervisor-log.md
    ├── fabian/supervisor-log.md
    ├── john-dennis-2014/         ← exemplar.md + thesis PDF
    └── hu-yuchen-2025/           ← exemplar.md
```

Private calibration material (student documents, unpublished supervisor notes, the author's in-progress revision reports) is kept outside the public repo via `.gitignore`.

---

## Document formats accepted

- `.md`, `.txt`, `.tex`: read directly.
- `.docx`: converted via `pandoc file.docx -o file.md` before review. If `pandoc` is not installed, the student can save-as markdown from Word.
- `.pdf`: read directly.

---

## When the agent asks back

The agent will ask one clarifying question if:

- The document type cannot be classified with high confidence (e.g. an outline that is half questions and half answers).
- A Step-2 plan does not show whether it is a PhD, QE or master's plan and its shape fits more than one.
- A Step-5 review is requested without access to the approved Step-2 plan.

In all other cases the agent runs the review and produces a verdict without prompting.

---

## Contributing calibration material

The more real supervisor feedback the agent can reference, the better it generalises. When you finish (or as comments arrive), add `lab_thesis/<your-name>/supervisor-log.md` with one entry per comment: the date, the reviewer, the stage, the verbatim quote, a label from the matching skill, and how you addressed it (ideally a short before → after). See [`lab_thesis/README.md`](lab_thesis/README.md). Lessons that hold across theses go into `lab_thesis/blueprint.md` and the skills.

Open a pull request with the new folder. Anonymise personal or confidential content and leave out unpublished results before submitting.

---

## Acknowledgements

- **Prof. Chng Eng Siong** (NTU): thesis writing method and the majority of the supervisor-voice calibration quotes.
- **Jeremy Wong**: chapter-level reviewer; shorthand annotations.
- **Aaron Kwok Chin Yuen**: the six-step tutorial this agent mirrors.
- **John Dennis** and **Hu Yuchen**: the finished theses behind `lab_thesis/blueprint.md`.
- **Duc-Tuan Truong**: his supervisor log and the `lab_thesis/` restructure.
- **Fabian Ritter Gutierrez**: compiling supervisor feedback across multiple students and creating this agent.
