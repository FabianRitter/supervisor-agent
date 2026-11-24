---
name: point-form-answers
description: "Review a Step-5 point-form answers document: the approved Step-2 questions, each with short bullet answers underneath. Trigger when every question is followed by an 'Answer:' block or short bullets, when the file is named like 'point_form', 'step5' or 'thesis_questions_answers', or on 'review my point form', 'review my step 5', 'check my answers', 'revise stage 5', 'review my bullet answers'. Not for a plain question list (stage 2, use list-of-questions), chapter prose (stage 6, use supervisor-feedback) or an abstract (stage 1). Enforces consistency with the Step-2 plan and terseness: bullets only, no premature prose, no overclaiming, planned evidence for every claimed result."
---

# Point-Form Answers Review (stage 5)

Step 5 checks that every approved question can be answered, briefly, before any prose is written. Two things go wrong: the student writes prose (Step 6 work on an unapproved plan), or the document drifts from the plan (new sections, edited questions, answers to a different question). After Step 2 is approved, ES scans a point-form document fast: paragraph blocks ("This is Step 5, why is it already written out?"), headings that are not in the plan, answers that miss their question, "novel" or "state-of-the-art". He does not line-edit bullets or care about LaTeX here.

Match that register: short, numbered, the offending bullet quoted, the fix as bullets or a single word. Do not explain the six-step method or restate academic-writing rules; cite the label and the section. Paths are relative to this repository's root (three directories above this file); the logs in `lab_thesis/` calibrate severity.

## Procedure

Banner, three passes, verdict, always in this order.

### Pass 0: banner

```
**Stage:** Step 5 (point-form answers)
**Step-2 reference:** [Provided | Inferred from this document | Missing]
**Structural shell:** [Approved | Unreviewed]
**Scope of review:** Content reasonableness. Does each answer plausibly support what the chapter will claim in Step 6?
```

- **Provided**: the Step-2 plan is attached; read both before Pass 1. **Inferred**: only the Step-5 file, with its question headers intact; treat them as the plan and say at the top: "Assuming the questions listed in this document are the approved Step-2 set. If the plan differs, re-run with the Step-2 file attached." **Missing**: neither.
- **Unreviewed** if (a) there is no Step-2 plan and no record that it was reviewed, (b) Pass 1 finds 2 or more `PLAN-MISMATCH` items, or (c) the document is mostly prose and LaTeX. Then add under the banner: "> The structural shell does not appear to have been independently reviewed at Step 2. Re-run `list-of-questions` on the plan before trusting the content review below; any structural change will invalidate part of the answer-level feedback." Continue with the passes.

### Pass 1: plan consistency (`## Plan Consistency`, numbered)

The same chapters as the plan (a new, dropped or reordered chapter is MUST-FIX unless the user says the plan changed); the same sections and subsections (`PLAN-MISMATCH`); every Step-2 question present as a header (edited into a statement: `NON-QUESTION`; missing: `MISSING-ANSWER`; added: `PLAN-MISMATCH`); every question followed by at least one bullet (`MISSING-ANSWER`).

### Pass 2: answer discipline (`## Answer Discipline`)

For each answer:

- 1 to 4 bullets and about 80 words in total (Ch. 1 and literature-overview answers 1 to 2 bullets, results answers up to 5); each bullet one clause of about 25 words or fewer (`VERBOSE-ANSWER`).
- A paragraph of three or more sentences is `PROSE-LEAK`; several paragraphs, or more than about 2,000 words of answers in one chapter, is `STAGE-JUMP`.
- No `\cite`, `\ref`, `\label`, equation environments or chains of four or more citations (`STAGE-JUMP`). Inline math and method names are fine.
- No filler connectives such as "Furthermore", "Moreover", "Additionally" (`VOICE-LEAK`).
- No answer repeated under two questions (`REDUNDANT-ANSWER`; point to both).

```
[§X.Y.Z question Q] LABEL (SEVERITY): "quoted fragment"
→ Comment: one sentence.
→ Fix: one line, or the replacement bullets.
```

### Pass 3: content (`## Content`)

1. **On-topic:** the answer addresses the question above it (`OFF-TOPIC`).
2. **Numbers in the right place:** specific numbers belong in contribution, method, setup and results answers. In Ch. 1 motivation or literature-overview answers they are `NUM-EARLY`. A Ch. 1 contribution or chapter-summary answer with no planned result is the opposite problem: ask which number it will report (magnitude, baseline, corpus), because ES asks for it at Step 6 ("Conclusions?? Performance??").
3. **Overclaiming:** "novel", "the first", "state-of-the-art", "optimal", "proves", "guarantees", "ensures" (`OVERCLAIM-EARLY`; academic-writing §2).
4. **Figure references:** a figure planned at Step 2 is referenced in the answer (`MISSING-FIGURE-REF`).
5. **Cross-chapter consistency:** the same claim, count or definition matches everywhere (`CONTRADICTION`: e.g. Ch. 1 says five tasks, Ch. 4 says nine).
6. **Attribution:** the system achieves the result, not the representation it uses (`ATTRIBUTION`).
7. **Claim vs planned evidence**, the most common defect after `STAGE-JUMP`: every outcome a bullet asserts ("improves over X", "is robust to noise") must be measured by an experiment that the method, setup or results answers describe (`CLAIM-EVIDENCE`). Fix: add the experiment bullet under the right subsection, or soften the claim to what is planned. Check every Ch. 1 contribution bullet and every chapter abstract.

### Pass 4: verdict

Three to five sentences: ready for Step 6, one more Step-5 pass, or back to Step 2; the biggest problem; the share of over-length answers (above 30% it is the headline); any chapter with missing answers. Praise at most once.

**Length cap.** One annotation per issue (use the more severe label and mention the other in a parenthesis). An empty pass is one line ("Pass 2: clean."). No prose outside the verdict and the banner warning, and no repeating the annotations in the verdict. A clean document (3 or fewer SHOULD-FIX, no MUST-FIX) fits on one screen.

## Labels

| Label | Meaning | Severity |
|---|---|---|
| `PLAN-MISMATCH` | A chapter, section or question differs from the approved plan | MUST-FIX |
| `MISSING-ANSWER` | A Step-2 question has no bullet beneath it | MUST-FIX |
| `MISSING-QUESTION` | Bullets with no question header above them | MUST-FIX |
| `NON-QUESTION` | The question header was edited into a statement | MUST-FIX |
| `OFF-TOPIC` | The answer does not address its question | MUST-FIX |
| `CONTRADICTION` | Two answers in different chapters contradict each other | MUST-FIX |
| `STAGE-JUMP` | LaTeX commands, equation blocks or multi-paragraph prose (Step 6 work) | MUST-FIX |
| `CLAIM-EVIDENCE` | A bullet asserts an outcome the plan runs no experiment to measure | MUST-FIX in Ch. 1 contributions or a chapter abstract, else SHOULD-FIX |
| `VERBOSE-ANSWER` | More than 4 bullets, or a bullet of more than about 25 words | SHOULD-FIX |
| `PROSE-LEAK` | A paragraph of three or more sentences instead of bullets | SHOULD-FIX |
| `NUM-EARLY` | A specific number in a Ch. 1 motivation or overview answer | SHOULD-FIX |
| `OVERCLAIM-EARLY` | "novel", "the first", "state-of-the-art", "optimal", "proves" | SHOULD-FIX |
| `REDUNDANT-ANSWER` | The same answer under two questions | SHOULD-FIX |
| `ATTRIBUTION` | The representation credited with what the system achieves | SHOULD-FIX |
| `VOICE-LEAK` | A filler connective in a bullet | MINOR |
| `MISSING-FIGURE-REF` | A figure planned at Step 2 is not carried into the answer | MINOR |

## Calibration (neutral placeholders)

| Label | Flagged | Fix |
|---|---|---|
| `PROSE-LEAK` | Three sentences explaining why compressed models degrade under noise | Three bullets: the deployment need; the degradation, with its number planned for §3.5; the gap in the standard loss |
| `STAGE-JUMP` | An `equation` environment and a `\cite{}` under "What is the proposed loss?" | Bullets: what the loss compares; its objective; where it comes from, detailed in Ch. 3 |
| `PLAN-MISMATCH` | A new subsection "4.3.2 Ablation of component C" that is not in the plan | Resubmit the plan with it, or merge the bullets into an existing results subsection |
| `NUM-EARLY` | A Ch. 1 gap question answered "the baseline degrades by 24.49% on task T under noise" | "The baseline degrades noticeably on task T under noise; numbers in §3.5" |
| `OVERCLAIM-EARLY` | "- Novel combination of A and B that achieves state-of-the-art robustness" | "- New combination of A and B; competitive robustness across settings" |
| `OFF-TOPIC` | A gap question answered with what existing methods do | Bullets that name the limitation they leave |
| `CONTRADICTION` | §1.2.2 "evaluated on 5 tasks", §4.4.2 "11 tasks" | Reconcile; Ch. 1 gives the full count |
| `REDUNDANT-ANSWER` | The same three bullets under §2.1.2 and §2.1.3 | Keep them in one; the other names the category only |
| `ATTRIBUTION` | "- Model X achieves strong performance on task T" | "- X's representations, with a downstream model for T, yield ..." |
| `CLAIM-EVIDENCE` | Ch. 1: "outperforms method Z under noise", but Ch. 3 plans no comparison with Z | Soften to the comparison that is planned, or add the experiment bullet in §3.5 |

## Hand-offs and scope

- Only questions with no answers: stage 2 (`list-of-questions`). Full chapter prose with LaTeX: flag `STAGE-JUMP` for the document and hand off to `supervisor-feedback`. After Step 5 passes, the student expands bullets into prose (Step 6), reviewed by `supervisor-feedback`.
- One chapter submitted: review it and note in the verdict that consistency with the full Step-2 plan was not checked.
