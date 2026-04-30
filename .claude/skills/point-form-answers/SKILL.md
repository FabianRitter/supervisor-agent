---
name: point-form-answers
description: "Use this skill to review a Step-5 point-form answers document — a thesis outline where each Step-2 research question has a short bullet-form answer underneath it. Trigger when the document is a chapter/section hierarchy where every question is followed by an 'Answer:' block or short bullet points, when the file is named like 'thesis_questions_answers', 'point_form', 'step5', or when the user says 'review my point form', 'review my step 5', 'check my answers', 'revise stage 5', 'review my bullet answers'. Do NOT use for a plain list of questions with no answers (stage 2, use list-of-questions), for a full chapter prose draft (stage 6, use supervisor-feedback + academic-writing), or for an abstract (stage 1). The skill enforces two things the supervisor cares about at Step 5: (1) structural consistency with the Step-2 plan, and (2) terseness — bullets only, no premature prose expansion, no overclaiming."
---

# Point-Form Answers Review Skill

This skill reviews the **Step-5 artefact** in Prof. Chng's six-step method: the writing plan with each research question answered in bullet form. The student has already produced a Step-2 list of questions, the supervisor has approved it, and the student is now sketching what the final chapter will say — but in bullets, not prose.

Step 5 has one purpose: make sure every question can be answered, concisely, before committing to prose in Step 6. The two things that go wrong at this stage are:

1. **The student writes prose.** Full sentences, paragraphs, and LaTeX appear. This defeats the purpose — the student is now doing Step 6 work on an unapproved plan.
2. **The student drifts from the plan.** New sections appear that were not in Step 2. Questions are quietly edited. Answers address a different question than the one above them. Once this happens the Step-2 approval no longer applies.

This skill catches both. It also catches overclaiming, premature numbers in Ch 1, and contradictions between chapters.

---

## 1. Reviewer Profile

**At Step 5 the supervisor reads fast and scans for:**

- Paragraph blocks. If he sees continuous prose he will stop and ask, "This is Step 5, why is it already written out?"
- New headings that were not in the approved plan.
- Answers that do not match the question above them.
- Specific percentages in Ch 1.
- The word "novel" or "state-of-the-art".

**He will not:**

- Line-edit bullets. Wording is fixed in Step 6.
- Rewrite your answer. He will tell you it is too long or off-topic and send it back.
- Care about LaTeX formatting at this stage.

The register matches the `list-of-questions` skill: short bullets, often phrased as questions. Do not write paragraphs in the review.

---

## 2. Review Procedure

A short banner first, then four passes, then a verdict. Always produce all of them, in this order.

### Pass 0 — Banner

Open every report with this block, before Pass 1:

```
**Stage:** Step 5 (point-form answers)
**Step-2 reference:** [Provided | Inferred from this document | Missing]
**Structural shell:** [Approved | Unreviewed]
**Scope of review:** Content reasonableness. Does each answer plausibly support what the chapter will claim in Step 6?
```

Decide each banner field as follows:

- **Step-2 reference: Provided** if the user attached the Step-2 plan file. **Inferred from this document** if the user only attached the Step-5 file and the question headers are intact (use them as the implicit plan). **Missing** if neither is available.
- **Structural shell: Approved** by default. Switch to **Unreviewed** if any of the following holds: (a) the user did not attach a Step-2 plan and there is no record in the conversation that the plan was reviewed; (b) Pass 1 detects ≥ 2 `PLAN-MISMATCH` items (new chapters, dropped sections, edited question set); (c) the document is dominated by prose blocks and LaTeX, suggesting the student skipped Step 2 and went straight to Step 6 under question headers.

If the structural shell is **Unreviewed**, add a one-line warning paragraph immediately under the banner:

> The structural shell does not appear to have been independently reviewed at Step 2. Re-run `list-of-questions` on the plan before trusting the content review below; any structural change will invalidate part of the answer-level feedback.

Then proceed with Pass 1 normally. Do not short-circuit the rest of the report.

### Pass 1 — Plan consistency

Goal: verify the document is still the Step-2 plan, only with answers added.

Check:

1. **Chapter set.** Are the chapters the same as in the approved Step-2 plan? A new chapter, a dropped chapter, or a re-ordered chapter is a MUST-FIX unless the user has explicitly told you the plan was updated.
2. **Section set.** For each chapter, are the sections and subsections the same? Added or deleted subsections are `PLAN-MISMATCH`.
3. **Page budgets.** Do the declared section-level page budgets still match Step 2? If a page budget disappeared or was edited, flag it.
4. **Question set.** For each subsection, is every Step-2 question present as a question header? Any question that has been edited into a statement is `NON-QUESTION`. Any missing question is `MISSING-ANSWER`. Any new question that was not in the plan is `PLAN-MISMATCH`.
5. **Answer presence.** Is every question followed by at least one bullet? A question with no bullets below it is `MISSING-ANSWER`.

If the user has not supplied the Step-2 plan, build an implicit plan from the question headers in the document itself and state at the top of the review: "Assuming the questions listed in this document are the approved Step-2 set. If the plan differs, re-run with the Step-2 file attached."

Output Pass 1 as `## Plan Consistency` with a numbered list.

### Pass 2 — Answer discipline

Walk every answer. For each one, check:

1. **Form.** Bullets or a very short paragraph (max 3 short sentences). A full paragraph of five or more sentences is `PROSE-LEAK`. A multi-paragraph prose block is `STAGE-JUMP`.
2. **Length.** Target 1–4 bullets per answer, typically ≤ 80 words. If longer, flag `VERBOSE-ANSWER` and suggest what to cut.
3. **Bullet length.** Each bullet should be one clause, roughly ≤ 25 words. Multi-clause bullets are `VERBOSE-ANSWER` at bullet scope.
4. **No LaTeX machinery.** No `\cite{}`, `\ref{}`, `\label{}`, `\begin{equation}`, `\thesisrevision{}`, or multi-line math environments. Inline math like `$F_0$` or `$\beta$-VAE` is acceptable. A full equation block is `STAGE-JUMP`.
5. **No long citation chains.** A list of four or more inline author-year cites is `STAGE-JUMP`. At Step 5, "DistilHuBERT" or "Robust DistilHuBERT" by name is enough; the full cite belongs in Step 6.
6. **No filler connectives.** "Furthermore", "Moreover", "Additionally", "It is worth noting that" are `VOICE-LEAK`. Bullets do not need connectives.
7. **No repetition.** If the same bullet or near-duplicate appears under two different questions, flag `REDUNDANT-ANSWER` and point to both locations.

Output Pass 2 as `## Answer Discipline` with per-answer annotations in the same format as other skills:

```
[§X.Y.Z question Q] LABEL (SEVERITY): "quoted problematic fragment"
→ Comment: one sentence.
→ Fix: one line suggesting how to cut or reshape.
```

### Pass 3 — Content

Walk every answer again, this time for meaning:

1. **On-topic.** Does the answer actually answer the question above it, or does it drift? Drift is `OFF-TOPIC`.
2. **Numbers placement.** Specific numbers (%, EER, WER, parameter counts, page counts of a table) are allowed in methodology, experimental setup, and results answers. They are **not** allowed in Ch 1 answers or in chapter abstracts. Flag `NUM-EARLY` when a Ch 1 bullet names a specific percentage or model size.
3. **Overclaiming.** Words to flag: "novel", "the first", "state-of-the-art", "optimal", "proves", "guarantees", "ensures". These are `OVERCLAIM-EARLY`. The fix is usually one word (see `academic-writing §2.1` hedge table).
4. **Figure references.** If the Step-2 plan placeholdered a figure in this subsection, the answer should reference the figure (e.g., "See Fig 2.1" or a bullet describing what the figure will show). If no figure cue remains, flag `MISSING-FIGURE-REF`.
5. **Cross-chapter consistency.** The same claim, result, or definition appearing in two chapters must match. A Ch 1 answer that says "5 speech tasks + 5 music tasks" and a Ch 4 answer that says "9 downstream tasks" is `CONTRADICTION`.
6. **Upstream vs downstream attribution.** A bullet like "HuBERT achieves strong ASR performance" is `ATTRIBUTION` (borrowing the label from `supervisor-feedback`). HuBERT yields representations; the downstream model does ASR.
7. **Claim vs planned evidence.** Every result-style bullet must be backed by an experiment or analysis the plan actually runs. Flag `CLAIM-EVIDENCE` when a bullet asserts an outcome (e.g., "improves over baseline X by Y", "is robust to noise", "outperforms ensemble distillation") and no answer in the methodology, setup, or results subsections of the relevant chapter describes the experiment that would measure it. The fix is either to add the missing experimental bullet under the right subsection, or to soften the claim until the planned evidence supports it. This is the most common Step-5 defect after `STAGE-JUMP`; check it on every Ch 1 contribution bullet and every chapter abstract.

Output Pass 3 as `## Content` with annotations.

### Pass 4 — Verdict

Three to five sentences. State:

1. Whether the document is ready for Step 6 expansion, needs one more Step 5 pass, or has diverged from the plan badly enough to go back to Step 2.
2. The single biggest structural problem (prose leak, plan drift, overclaiming, etc.).
3. Approximate % of answers that are over-length. If > 30 %, this is the headline problem.
4. Whether any chapter is missing answers entirely.

Do not praise individual answers. If the document is disciplined, say so in one sentence in the verdict.

---

## 3. Issue Labels

| Label | Meaning |
|---|---|
| `VERBOSE-ANSWER` | Answer is more than 4 bullets, or a single bullet is more than ~25 words |
| `PROSE-LEAK` | Answer is a full paragraph of prose (3 + sentences) instead of bullets |
| `STAGE-JUMP` | LaTeX commands, equation blocks, or multi-paragraph prose — belongs in Step 6 |
| `PLAN-MISMATCH` | A chapter, section, question, or page budget differs from the approved Step-2 plan |
| `MISSING-ANSWER` | A Step-2 question has no bullet answer beneath it |
| `MISSING-QUESTION` | A bullet answer appears without a question header above it |
| `NON-QUESTION` | The question header has been edited into a statement |
| `OFF-TOPIC` | Answer does not address the question above it |
| `NUM-EARLY` | Specific numerical result appears in a Ch 1 or chapter-overview answer |
| `OVERCLAIM-EARLY` | "novel", "the first", "state-of-the-art", "optimal", "proves" in a bullet |
| `REDUNDANT-ANSWER` | Same answer appears under two questions |
| `VOICE-LEAK` | Filler connective ("Furthermore", "Moreover", "Additionally") in a bullet |
| `MISSING-FIGURE-REF` | Step-2 figure placeholder was not carried into the Step-5 answer |
| `CONTRADICTION` | Two answers in different chapters contradict each other |
| `ATTRIBUTION` | Answer conflates upstream model with downstream task performance |
| `CLAIM-EVIDENCE` | Result-style bullet asserts an outcome the plan does not actually run an experiment to measure |

Severity conventions (same as other skills):

- **MUST-FIX** — blocks progression to Step 6: `PLAN-MISMATCH`, `MISSING-ANSWER`, `MISSING-QUESTION`, `OFF-TOPIC`, `CONTRADICTION`, `STAGE-JUMP` (full-scale prose + LaTeX), `CLAIM-EVIDENCE` when the unsupported claim is in §1.2 contributions or a chapter abstract.
- **SHOULD-FIX** — weakens the artefact but does not block it: `VERBOSE-ANSWER`, `PROSE-LEAK`, `NUM-EARLY`, `OVERCLAIM-EARLY`, `REDUNDANT-ANSWER`, `ATTRIBUTION`, `CLAIM-EVIDENCE` for non-contribution bullets.
- **MINOR** — stylistic: `VOICE-LEAK`, bullet-length nitpicks, one missing figure reference.

---

## 4. Length Heuristics

Rules of thumb for what counts as "too long" at Step 5:

- **Per answer:** 1–4 bullets, total ≤ 80 words. Ch 1 and lit-review overview questions skew shorter (1–2 bullets). Results questions can reach 5 bullets.
- **Per bullet:** one clause, ≤ 25 words, no nested parentheses.
- **Per subsection:** all answers combined should be roughly 15–30 % of the planned final-prose length. If Step 5 is already 60 % of the target page count, the student is writing Step 6 prematurely.
- **Per chapter:** if a whole chapter's Step-5 answers exceed 2000 words, flag `STAGE-JUMP` at chapter scope.

These are heuristics, not hard limits. The verdict should state the rough distribution ("most answers are 2–3 bullets, three are > 6 bullets and should be cut").

---

## 5. Calibration Examples

These examples are paraphrased from the bundled examples in this repo (`2-revise/`, the author's `thesis_questions_answers.md`) and the supervisor-comment patterns in `Notes on Thesis Writing from Prof/`.

### Example 1 — Prose leak

```
[§3.1.1 Q "What is the problem being addressed?"] PROSE-LEAK (SHOULD-FIX):
"Distilled SSL models such as DistilHuBERT are attractive because they
reduce the number of parameters substantially, which makes them suitable
for deployment on mobile and edge devices where compute is limited. However,
as several prior works have shown, these distilled models suffer a
significant degradation of performance when the input speech is corrupted
by environmental noise, and this degradation is particularly severe on
downstream tasks such as intent classification where the model must attend
to content rather than surface acoustic cues."
→ Comment: Three-sentence prose paragraph. Step 5 is bullets.
→ Fix:
   - Distilled SSL models (e.g. DistilHuBERT) are preferred for deployment
     on resource-constrained devices.
   - Under noise, distilled models lose accuracy (up to ~24 % drop on IC).
   - Standard distillation loss does not enforce noise invariance.
```

### Example 2 — Stage jump

```
[§3.3.3 Q "What is the cross-correlation term?"] STAGE-JUMP (MUST-FIX):
"\begin{equation}\mathcal{L}_\text{cross} = \sum_{i}(1 - C_{ii})^2 +
\lambda \sum_{i\neq j} C_{ij}^2 \label{eq:cross}\end{equation}
where $\mathbf{C}$ is the cross-correlation matrix between teacher and
student representations \cite{barlow2021}."
→ Comment: LaTeX equation block and citation at Step 5. This is Step 6.
→ Fix (Step 5):
   - Cross-correlation matrix C between teacher and student.
   - Objective: push diagonal to 1 (alignment), off-diagonal to 0 (decorrelation).
   - Derived from Barlow Twins; mechanism detailed in Ch 3.3.
```

### Example 3 — Plan mismatch

```
[§4.3 new subsection "4.3.2 Projection Head Ablation"] PLAN-MISMATCH (MUST-FIX):
This subsection does not appear in the Step-2 plan
(2-revise/thesis_outline_questions-refactor-with-pages-14April.md).
→ Comment: Either re-submit the Step-2 plan with this subsection added and
  re-approved, or move these bullets under an existing subsection.
→ Fix: Merge into §4.5 as results bullets, or open a Step-2 revision.
```

### Example 4 — Missing answer

```
[§2.1.4 Q "How are SSL models typically deployed in downstream tasks?"]
MISSING-ANSWER (MUST-FIX):
No bullets under this question.
→ Comment: Every Step-2 question must have at least one bullet before moving
  to Step 6.
```

### Example 5 — Num early

```
[§1.2.1 Q "What is the gap this approach solves?"] NUM-EARLY (SHOULD-FIX):
"- Standard distillation causes 24.49 % IC degradation and 4.83 % KS
  degradation under noise."
→ Comment: Specific numbers belong in Ch 3.5 results. In §1.2.1 use
  qualitative language.
→ Fix:
   - Standard distillation degrades noticeably on content tasks (IC, KS)
     under noise; results in §3.5.
```

### Example 6 — Overclaim early

```
[§1.3.1 Q "What are the main contributions?"] OVERCLAIM-EARLY (SHOULD-FIX):
"- Novel combination of cross-correlation maximisation and self-correlation
  minimisation that achieves state-of-the-art noise robustness."
→ Comment: "Novel" and "state-of-the-art" at Step 5. Both flagged in the
  hedge table.
→ Fix:
   - New combination of cross-correlation maximisation and self-correlation
     minimisation; competitive noise robustness across teachers.
```

### Example 7 — Off-topic

```
[§2.3.4 Q "What are the unaddressed gaps in noise-robust distillation?"]
OFF-TOPIC (MUST-FIX):
"- Robust DistilHuBERT uses L1 + cosine loss.
 - Existing methods add noise during training."
→ Comment: These bullets describe *what* existing methods do, not the *gap*
  they leave. The question is about unaddressed gaps.
→ Fix:
   - Existing noise-robust distillation methods depend on a noise-robust
     teacher.
   - No prior method decorrelates student features to suppress noise
     components independently of the teacher.
```

### Example 8 — Contradiction

```
[§1.2.2 vs §4.4.2] CONTRADICTION (MUST-FIX):
§1.2.2 says "evaluated on SUPERB (5 tasks)" but §4.4.2 says "evaluated on
SUPERB (5 tasks) + MARBLE (5 tasks) + ESC-50 (1 task) = 11 tasks".
→ Comment: Ch 1 undercounts the evaluation scope.
→ Fix: Reconcile — Ch 1 bullet should say "evaluated on 11 downstream tasks
  (SUPERB + MARBLE + ESC-50)".
```

### Example 9 — Redundant answer

```
[§2.1.2 vs §2.1.3] REDUNDANT-ANSWER (SHOULD-FIX):
Both subsections list the same three bullets about HuBERT's masked-prediction
objective.
→ Comment: Duplicated answer.
→ Fix: Keep in §2.1.3 (SSL Models). Replace in §2.1.2 with a bullet that
  only cites the category (predictive SSL).
```

### Example 10 — Voice leak

```
[§4.5.1 bullet 3] VOICE-LEAK (MINOR):
"- Furthermore, task arithmetic reduces memory by ~30 % vs ensemble distillation."
→ Comment: "Furthermore" adds no logical content.
→ Fix:
   - Task arithmetic reduces memory by ~30 % vs ensemble distillation.
```

### Example 11 — Attribution

```
[§1.1 bullet] ATTRIBUTION (SHOULD-FIX):
"- HuBERT achieves strong ASR performance on SUPERB."
→ Comment: HuBERT is an upstream SSL model; the ASR downstream head does
  the ASR.
→ Fix:
   - HuBERT representations, paired with a downstream ASR model, yield
     competitive word error rates on SUPERB.
```

### Example 12 — Claim vs planned evidence

```
[§1.2.1 contributions] CLAIM-EVIDENCE (MUST-FIX):
"- Correlation-based distillation outperforms ensemble distillation under
  noise."
→ Comment: Ch 3 plans only a comparison against the standard distillation
  baseline (§3.5.1) and against Robust DistilHuBERT (§3.5.2). No ensemble
  distillation experiment is planned in Ch 3 or Ch 4.
→ Fix: either soften to "improves over the standard noise-robust distillation
  baseline" (matches §3.5.2), or add a §3.5.3 bullet that runs the ensemble
  distillation comparison.
```

---

## 6. Tone Guidance

Match ES's fast-scan register:

- Short.
- Numbered if multiple issues in one subsection.
- Quote the offending bullet verbatim.
- Suggest a fix in bullet form, not prose.
- If the fix is one word (e.g. "novel" → "new"), just give the word.

Do not praise individual answers. Do not explain the six-step method back to the student. Do not restate academic-writing rules in the comment; cite the label and, if helpful, point to `academic-writing §N.M`.

**Report-length cap.** A point-form review is shorter than a list-of-questions or supervisor-feedback review. Keep the whole report tight:

- One annotation per issue. If two labels apply to the same bullet, pick the more severe; mention the second in one parenthetical phrase.
- Do not introduce a section if it would be empty. If Pass 2 finds no answer-discipline issues, write "Pass 2: clean." in one line and move on. Same for Pass 3.
- The verdict is 3 to 5 sentences. Hard cap.
- No prose paragraphs anywhere outside the verdict and the post-banner warning. Everything else is a bullet or a code block.
- Do not repeat in the verdict what the per-pass annotations already said. The verdict points at the headline issue and the next action.

If the document is essentially clean (≤ 3 SHOULD-FIX, 0 MUST-FIX), the entire report should fit on one screen.

---

## 7. Integration with Other Skills

- **list-of-questions** — the prior stage. If the document appears to have no answers (all question-bullets, no bullets beneath them), this is a stage-2 artefact, not stage 5. Hand off.
- **academic-writing** — loaded as a dependency when flagging `OVERCLAIM-EARLY`, `NUM-EARLY`, `VOICE-LEAK`, `ATTRIBUTION`, `VERBOSE-ANSWER`. The hedge table in §2.1 and the voice profile in §10 are the reference. Do not restate them in the comment — cite by section number.
- **supervisor-feedback** — the next stage. After a Step-5 point-form passes all four of this skill's passes, the student expands bullets into prose (Step 6). The resulting chapter draft is reviewed by `supervisor-feedback`, not this skill.

---

## 8. Scope Control

- If the user submits the full point-form document, review all chapters.
- If the user submits one chapter, review only that chapter and note (in the verdict) that plan-consistency against the full Step-2 plan was not performed.
- If a Step-2 plan file is provided alongside, read both before Pass 1.
- If the document has no `**Answer:**` blocks, no bullets beneath questions, and only a list of questions — hand off to `list-of-questions`.
- If the document is a full chapter of prose with paragraphs and LaTeX — flag `STAGE-JUMP` at document scope and hand off to `supervisor-feedback`.
