# Supervisor-Agent

A Claude Code project that simulates PhD-thesis supervisor feedback across the
six-step thesis writing method taught by Prof. Chng Eng Siong (NTU).

> Built so supervisors and students stop re-explaining the same structural
> feedback. Drop a document in, the right review skill loads automatically.

---

## Important: scope and responsible use

This repository was created to **automate the revision and polishing aspect of
PhD thesis writing**. It is not intended for writing a thesis from scratch. The
agent reviews, critiques, and suggests improvements to drafts the student has
already written. The intellectual contribution, argumentation, and original
content must come from the student.

All NTU students and researchers using this tool must follow the university's
guidelines on generative AI in research:
**<https://www.ntu.edu.sg/research/resources/use-of-gai-in-research>**

Key points from that policy that apply directly to this tool:

- **Disclosure is mandatory.** Any use of generative AI beyond basic
  spelling/grammar correction must be declared in the Statement of Originality.
  State the tool name, version, purpose, and extent of involvement.
- **Authorship remains with the student.** Generative AI cannot be listed as an
  author, PI, or collaborator. The student is fully responsible for the content
  of their thesis, including any text revised with AI assistance.
- **Verify everything independently.** The agent's suggestions may be inaccurate,
  biased, or incomplete. Students must check every revision against the source
  material and their own understanding.
- **Do not upload confidential data.** Do not feed unpublished experimental
  results, personal data, or restricted datasets into external AI platforms
  unless you have confirmed compliance with NTU's data privacy requirements.
- **Stricter rules prevail.** If your funding body, journal, or examination
  committee imposes tighter restrictions on AI use than NTU's policy, follow
  those instead.

The agent is calibrated on the author's (Fabian Ritter Gutierrez) own real PhD
thesis revisions and supervisor feedback. It reflects one supervisor's style and
one student's writing trajectory. Students from other research groups are
encouraged to contribute their own calibration examples to this repository (see
[Contributing calibration material](#contributing-calibration-material) below)
so the agent can learn from a wider range of supervision styles and thesis
topics.

---

## Quick start

1. Clone this repository anywhere on your machine:
   ```
   git clone git@github.com:FabianRitter/supervisor-agent.git
   ```
2. Launch Claude Code **from the directory that contains your documents** and
   point `--add-dir` at the cloned repository:
   ```
   claude --dangerously-skip-permissions --add-dir /path/to/this/claude-skills-repository
   ```
   - `--dangerously-skip-permissions` lets the agent run tools without a
     permission prompt for every Read / Bash call during a review.
   - `--add-dir` grants the agent access to this repository so it can load
     the skills in `.claude/skills/`. Supply additional `--add-dir` flags if
     your documents live in multiple places.
3. Attach or reference the student's document in the prompt. Examples:
   - "Review the abstract in `abstract.md`"
   - "Check my writing plan at `thesis_outline.md`"
   - "Supervisor feedback on Chapter 3 at `chapter3.tex`"
4. The agent auto-detects what **stage** the document represents and runs the
   matching review skill. No flags, no setup, no configuration.

If the auto-detection picks the wrong stage, override it explicitly:

- **"revise stage 1"** — review as an abstract (single short prose block).
- **"revise stage 2"** — review as a list of research questions / writing plan.
- **"revise stage 5"** — review as point-form answers under the Step-2 questions.
- **"revise stage 6"** — review as a full chapter draft (prose / LaTeX).

---

## The six stages

| Step | What the student submits | Skill that reviews it |
|---|---|---|
| 1 | Abstract | `supervisor-feedback` (abstract scope) |
| 2 | List of research questions, numbered by chapter and section, with page budgets | `list-of-questions` |
| 3 | Figures | *Not automated — manual supervisor review* |
| 4 | Thesis template integrated with Steps 1–3 | *Not automated* |
| 5 | Bullet-form **answers** placed under each Step-2 question | `point-form-answers` |
| 6 | Full chapter prose / LaTeX | `supervisor-feedback` + `academic-writing` |
| 6a | Annotated PDF + matching `.tex` source — apply the comments | `feedback-revision` |

The method itself is documented in Aaron Kwok's tutorial on OneDrive
(`Proposal-PhD/PhD-Thesis/Aaron-tutorial/thesis_writing_tutorial/`). This repo
contains only the agent and a single finished-thesis reference.

---

## What each skill does

### `supervisor-feedback` (stages 1 and 6)
Simulates Prof. Chng's line-level review of an abstract or a chapter of prose.
Produces annotations tagged with 17 labels (`OVERCLAIM`, `FRAGMENT`, `RUN-ON`,
`REDUNDANT`, `UNDEFINED`, `VERBOSE`, `NOTATION`, `SPELLING`, `PRONOUN`,
`CAPITALISATION`, `ATTRIBUTION`, `EQUATION`, `SINGLE-PARA`, `SCOPE`,
`MISSING-REF`, `PUNCTUATION`, `LOGIC`) and three severities
(`MUST-FIX`, `SHOULD-FIX`, `MINOR`). Calibrated on dated real quotes from
Prof. Chng and chapter reviewer Jeremy Wong. Pet peeves ordered by frequency
are at the top of `SKILL.md`.

### `list-of-questions` (stage 2)
Reviews the writing plan — the numbered chapter/section hierarchy with page
budgets and bullet questions. Catches the supervisor's structural concerns:

- **Pyramid** — every section must open broad (what/why/history) before
  narrowing to mechanism. *"The idea is to present big to small."*
- **History of methods** — each literature subsection must ask how long the
  problem has been around and why it is still relevant.
- **Gap placement** — research gaps belong at the end of each relevant
  literature subsection, not collected in a closing section.
- **Explicit chapter mapping** — the Ch 2 opening must state which literature
  theme motivates which contribution chapter.
- **Page-budget balance and math** — subsection totals must sum to section
  totals; Ch 2 must be balanced against the contribution chapters.
- **No duplicate related-work** — contribution chapters cannot re-review Ch 2.
- **Figure cues** — wherever prose cannot carry the point, a figure is
  suggested.
- **Terseness** — bullets are questions, not statements, and one clause each.

### `point-form-answers` (stage 5)
Reviews the Step-5 artefact — each Step-2 question with short bullet answers
underneath. Enforces two things:

- **Consistency with the approved Step-2 plan.** New subsections, edited
  questions, or missing answers all get flagged.
- **Terseness.** No paragraphs of prose, no LaTeX, no overclaiming, no numbers
  in the Ch 1 answers. If the student has skipped to Step 6, the skill flags
  `STAGE-JUMP` and hands off.

### `feedback-revision` (stage 6a)
Companion to `supervisor-feedback`. Use when the feedback **already exists** as
PDF annotations (highlights, strike-outs, sticky notes) and the student wants
old-text → new-text pairs against the LaTeX source rather than a fresh
simulated review. Extracts annotations with `pikepdf`, maps each comment to the
`.tex` passage it refers to, and produces minimal-diff revisions that preserve
`\cite{}`, `\ref{}`, and `\label{}` commands.

### `academic-writing` (reference, loaded on demand)
Codifies the prose standards. Used as a shared reference by the other three
skills when they flag a wording issue — hedge table, voice profile,
sentence-level checks, formatting conventions, pre-submission checklist.

---

## Example session

```
$ cd ~/my-thesis
$ claude --dangerously-skip-permissions --add-dir ~/supervisor-agent

> Check the writing plan at thesis_outline.md

[auto-detects: hierarchy + page budgets + question bullets, no answers → stage 2]
[loads list-of-questions skill]

## Structural Issues
1. [SHOULD-FIX] Ch 3 is 27 p, Ch 4 is 19 p. Ch 4 thin — why?
2. [MUST-FIX] §2.4 still collects research gaps in one closing section.
   Embed them at the end of §2.3 and §2.4 respectively.
...

## Section-by-Section
### Chapter 2 Literature Review
[PYRAMID] §2.1.1 first bullet jumps straight to the HuBERT mechanism.
Add an opening bullet about SSL history and current relevance.
...

## Summary Verdict
The plan is structurally close; the main remaining issue is the embedded-gap
refactor in §2.4 and thickening Ch 4 by ~5 pages. Not ready for Step 5 yet.
One more Step-2 revision should close it.
```

---

## Project layout

```
Supervisor-Agent/
├── README.md                                ← this file
├── CLAUDE.md                                ← stage router, loaded by Claude Code
├── .claude/
│   └── skills/
│       ├── supervisor-feedback/
│       │   ├── SKILL.md
│       │   └── grounded-examples.md         ← dated real quotes
│       ├── academic-writing/
│       │   ├── SKILL.md
│       │   └── CHANGELOG.md
│       ├── list-of-questions/
│       │   └── SKILL.md
│       ├── point-form-answers/
│       │   └── SKILL.md
│       └── feedback-revision/
│           └── SKILL.md
│
├── voice-versions/                          ← alternative prose variants of each skill
└── thesis-to-follow/                        ← John Dennis PhD thesis 2014 (finished shape)
```

Private calibration material (student documents, unpublished supervisor notes,
the author's in-progress revision reports) is kept outside the public repo via
`.gitignore`.

---

## Document formats accepted

- `.md`, `.txt`, `.tex` — read directly.
- `.docx` — converted via `pandoc file.docx -o file.md` before review. If
  `pandoc` is not installed, the student can save-as markdown from Word.
- `.pdf` — read directly (set `pages` to a range for files longer than 20
  pages).

---

## When the agent asks back

The agent will ask one clarifying question if:

- The document type cannot be classified with high confidence (e.g. an outline
  that is half questions and half answers).
- The page-budget total in a Step-2 plan has no stated target.
- A Step-5 review is requested without access to the approved Step-2 plan.

In all other cases the agent runs the review and produces a verdict without
prompting.

---

## Contributing calibration material

The agent currently learns from a single student's revision history. To make it
useful across more research groups and thesis topics, contributions from other
students are welcome. The more real supervisor feedback the agent can reference,
the better it generalises.

To improve the agent's fidelity to the supervisor's voice, add dated quotes to
`.claude/skills/supervisor-feedback/grounded-examples.md` under the appropriate
category (A: abstracts, B: research questions, C: notation, D: chapter openings
and literature review). Format per existing entries:

```
[Source | Date] ISSUE_TYPE (SEVERITY): "quoted problematic text"
→ Supervisor comment (verbatim): "..."
→ Interpretation: what the comment means.
→ Fix: revised text (if applied).
```

If you have a full writing-plan or chapter draft with supervisor annotations,
open a pull request with the material placed in a new folder (e.g.
`studentN-example-*/`). Anonymise any personal or confidential content before
submitting.

---

## Acknowledgements

- **Prof. Chng Eng Siong** (NTU) — thesis writing method and the majority of the
  supervisor-voice calibration quotes.
- **Jeremy Wong** — chapter-level reviewer; shorthand annotations.
- **Aaron Kwok Chin Yuen** — the six-step tutorial this agent mirrors.
- **Fabian Ritter Gutierrez** — compiling supervisor feedback across multiple
  students and creating this agent.
