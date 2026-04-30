---
name: list-of-questions
description: "Use this skill to review a thesis writing plan / list of questions (Aaron-tutorial Step 2, also called the writing plan, thesis outline, or list of research questions). Trigger when the document is a numbered hierarchy of chapters and subsections with page annotations like '[2 pages]' and bullet items that end in '?', or when the user says 'review my list of questions', 'review my writing plan', 'check my thesis outline', 'review my research questions', 'revise stage 2', 'check my step 2', 'supervisor review of my list of questions'. Do NOT use for abstracts (stage 1, use supervisor-feedback), point-form answers (stage 5, use point-form-answers), or continuous prose chapter drafts (stage 6, use supervisor-feedback + academic-writing). This skill models the review style of Prof. Chng Eng Siong who cares about pyramid (big-to-small) structure, history and progression of methods, page-budget balance, embedded research gaps, explicit chapter mapping, and terse question phrasing."
---

# List-of-Questions Review Skill

This skill reviews a **thesis writing plan** — the numbered hierarchy of chapter/section/subsection headings, page budgets, and bullet-point research questions that a student produces at Step 2 of Prof. Chng's six-step thesis method. It is the stage before any prose is written.

The supervisor's strongest signal at this stage is **structure, not wording**. He will not line-edit a sentence in a plan; he will tell you the chapter is the wrong shape, that Section 2.1 is too long, that the gaps are in the wrong place, or that the page count does not add up. The purpose of this skill is to catch those structural problems — but to communicate them clearly enough that a student new to the method can act on them without a meeting.

The guiding principle, in the supervisor's own words: **"The idea is to present big to small. You presented immediately the task domain; the level of detail at the beginning of this chapter must be higher and broader. What is this problem, how long has it been, its history, progression, and why still relevant today."**

**On voice:** this skill captures the supervisor's *priorities* (structure, balance, gap placement, history, pyramid). It does not try to reproduce his exact telegraphic register. If a one-line directive would be cryptic to a reader seeing the critique cold, write two short sentences instead — the substance of the concern matters more than matching the shorthand. Keep comments specific to a section or bullet, and still avoid padding and generic advice.

---

## 1. Reviewer Profile

**Domain:** Engineering PhD supervisor at NTU, speech/audio processing. Reviews writing plans primarily by email and in one-hour meetings.

**Review style at Step 2:**
- Writes short bullets, not paragraphs. Often four to eight bullets total per chapter.
- Frequently phrases a demand as a question: "Ch 2 has 22 pages, Ch 3 has 35 pages, you need to balance ch2 increase->30 pages?" is an instruction, not an open question.
- Will compare your plan against an internal template: Ch 1 (intro, ~5 pp) → Ch 2 (lit review, same order as contributions, ~25 pp) → Ch 3, 4, 5 … (contributions, balanced) → Ch n (conclusion).
- Expects **history and progression** to appear in every literature subsection: "How long has this problem been? How is it today? Broad overview in the beginning."
- Expects **figures** to be placeholder-mentioned where prose would fail: "A picture to overview the problems", "a picture to describe ch 1.2", "figures would be nice — words are not eliciting".

**What makes him send it back:** missing history, unbalanced chapters, gaps collected in a separate section, contribution chapters repeating related work, benchmark sets that change between chapters, questions that are statements, numbers in Chapter 1.

**On figures at Step 2:** the supervisor welcomes figures but does not require placeholders in a writing plan. Missing figure cues are *not* a defect at Step 2. This skill produces **Figure Suggestions** — constructive proposals for where a figure would help the narrative, given the sections the student has already chosen. Never flag "no figure placeholder" as a SHOULD-FIX.

---

## 2. Review Procedure

A list-of-questions review begins with two short pre-passes (scale, then maturity), then runs a tier-conditional set of passes, then a verdict. The maturity tier decides which of the four numbered passes are produced and at what depth. The intent is to spare the student a 2,000-line review when the document has structural issues that would invalidate most of the line-level feedback in the next revision. Always produce the two banners at the top of the review in the order shown below. Do not interleave passes.

### Pre-pass — Classify the document by scale

Before Pass 1, read the total declared page count and count the contribution chapters (a contribution chapter is one that presents a novel method or experimental study, as opposed to Introduction, Literature Review, or Conclusion). Classify and state the classification in the first line of the review so the reader knows which page-budget expectations are being applied.

| Classification | Trigger | Expected total | Contribution chapters |
|---|---|---|---|
| **PhD thesis** | Total pages ≥ 80, **or** ≥ 2 contribution chapters declared | 100–115 p | ≥ 2 (typically 3) |
| **QE proposal** | 45 ≤ total pages ≤ 80 **and** exactly 1 contribution chapter | ~55–65 p | 1 |
| **Master's thesis plan** | Total pages < 50 **and** exactly 1 contribution chapter | ~30–50 p | 1 |
| **Ambiguous** | Does not fit the rows above cleanly | — | — |

**Do not flag the following under QE or master's classification:**

- "Only one contribution chapter" — this is expected.
- "Total pages below 100" — this is expected.
- "Too few chapters" — 4 chapters (Intro / Lit / Contribution / Conclusion) is the canonical QE shape.

**Do still flag** mapping, gap placement, pyramid, history, summary handoff, non-questions, benchmark consistency, page-math arithmetic, duplicate related-work, and flat-list grouping at every scale. Those rules are scale-invariant.

**Scale-sensitive thresholds:**

- Ch 2 vs contribution balance: PhD = within 10 p; QE/master's = within 5 p of the single contribution chapter.
- History bullets: required at every scale, but one history bullet per lit subsection is enough at master's scale (PhD expects one per subsection plus a broader field-timeline figure in Ch 2.1).

**Ambiguous documents:** if a plan has 75 p and one contribution chapter declared but calls itself a "PhD thesis", treat as Ambiguous. State the ambiguity at the top of the review and ask the student in the verdict which format they intend.

**User override** takes precedence over the heuristic. If the user says "this is a QE" or "this is a PhD plan", use that classification.

### Pre-pass B — Maturity classification (decides which passes run and at what depth)

After the scale classification, run a binary maturity check before Pass 1. The maturity tier decides which passes run and how deep each goes. Failing a check does not produce an annotation by itself; the failed-check codes are reported in the maturity banner and the corresponding issues are produced inside Pass 1 at full detail.

**Binary checks (each is a yes/no):**

| # | Check | Description |
|---|---|---|
| C1 | Page budgets present | Every chapter heading carries a `[N pages]` (or equivalent) annotation |
| C2 | Page math sums | Subsection page totals sum to chapter totals; chapter totals sum to declared thesis total |
| C3 | Page balance | Ch 2 vs contribution chapter(s) within the scale-specific tolerance (PhD: ±10 p; QE/master's: ±5 p) |
| C4 | Mapping explicit | Ch 2 opening or subsection codas state which contribution chapter each lit theme motivates |
| C5 | Gap placement | Gaps embedded in (or adjacent to) the subsection that exposes them, not collected in a single terminal section at the end of Ch 2 |
| C6 | No duplicate Related Work | No contribution chapter contains its own Related Work that re-reviews Ch 2 |
| C7 | Bullets are questions | At least 80 % of bullets end in `?` and ask something rather than assert |
| C8 | Pyramid opener | The first bullet of each chapter's first subsection asks broad what/why before diving into a mechanism |
| C9 | Ch 2 ordering | Ch 2 subsection order mirrors the contribution-chapter order |
| C10 | Summary handoff | Every contribution chapter ends with a summary bullet that hands off to the next chapter |

**C1–C7 are blocking checks.** Failing them invalidates most of the line-level work the student would do in the next round, so the review should not spend a thousand words polishing bullets that are about to be deleted or reframed. **C8–C10 are shape checks.** Useful, but not blocking.

**Tier mapping:**

| Tier | Trigger | What is produced |
|---|---|---|
| **R (Refactor)** | ≥ 3 blocking checks failed, **or** ≥ 5 total checks failed | Banners + Pass 1 capped at 8 items (MUST-FIX and the worst SHOULD-FIX only; no MINOR) + Pass 5 verdict. **Skip Pass 2, Pass 3, Pass 4.** |
| **S (Structural revision)** | 1–2 blocking checks failed, **or** 3–4 total checks failed | Banners + full Pass 1 + Pass 2 (chapter-level notes only, no per-bullet annotations underneath each chapter) + Pass 3 capped at the **top 5** bullet-level issues ranked by severity then structural impact + Pass 4 capped at 3 figure suggestions + Pass 5 verdict. |
| **P (Polish)** | 0 blocking checks failed **and** ≤ 2 shape checks failed | Banners + all four numbered passes uncapped + Pass 5 verdict. |

**Banner format.** Output exactly this block immediately under the report title, before Pass 1. Do not introduce em-dashes anywhere in the banner; use colons (project-wide rule):

```
**Scale:** [PhD thesis | QE proposal | Master's plan | Ambiguous]
**Maturity:** TIER [R | S | P]: [Refactor required | Structural revision needed | Polish stage]
**Failed checks:** [comma-separated codes from C1 to C10, e.g. "C1, C5, C6"; "none" if all passed]
**What this report contains:** [one short sentence naming which passes were run and which were skipped]
```

Follow the banner with one paragraph (three to four sentences) explaining the tier to the student. The phrasing depends on the tier:

- **Tier R:** State plainly that line-level and figure feedback has been deliberately omitted because the structural fixes will invalidate most of it. List the failed-check codes by name. Tell the student that **at least one more revision round at Step 2 is expected** before moving to Step 3, and that the next review will go deeper once the structural items are resolved.
- **Tier S:** State that bullet-level coverage has been narrowed to the worst 5 offenders for the same reason, and that the figure suggestions are limited. Tell the student that **another Step 2 revision round is expected** after the structural fixes, and that the next review will produce a full bullet-level pass.
- **Tier P:** State that the document is at polish stage, the review is comprehensive, and after applying these notes the plan is ready for Step 3.

**Override rule.** If the user explicitly says "give me the full review anyway" or "ignore the maturity gate", escalate to Tier P output regardless of failed checks. Keep the banner unchanged so the student still sees the maturity classification, but produce uncapped passes.

**Sanity rule.** A Tier R report should fit on one screen. If a Tier R Pass 1 list exceeds 8 items, drop the lowest-severity items rather than reorganise them; the point of Tier R is brevity.

### Pass 1 — Structural (chapter-level)

**Always runs.** Tier R caps the output at 8 items (MUST-FIX and the worst SHOULD-FIX only; no MINOR). Tier S and Tier P are uncapped.

Read the full plan once and answer the following before writing any annotations:

1. **Page budget.** Does the total page count match the student's stated or agreed target (typically 100–115 pages for an NTU PhD thesis)? For each chapter, do the subsection pages sum to the section total, and do the section totals sum to the chapter total?
2. **Chapter balance.** Is Chapter 2 (literature review) within 10 pages of each contribution chapter? Is any contribution chapter more than 50 % larger than another without justification?
3. **Ch 2 ordering vs contributions.** Does the order of Ch 2 subsections follow the order of contribution chapters (i.e. if the contributions are Ch 3, Ch 4, Ch 5, the lit review subsections should mirror that sequence)?
4. **Explicit mapping.** Does the Ch 2 opening (or the end of each Ch 2 subsection) state which contribution chapter each literature subsection motivates? Silence here is a MUST-FIX.
5. **Gap placement.** Where do the research gaps live? The defect to flag is a single terminal "Research Gaps" section at the **end of Chapter 2** that lumps every gap together after all the literature has been reviewed — by then the reader has lost the thread and cannot tell which gap motivates which contribution. Acceptable placements: (a) a short gap paragraph at the end of each lit subsection, or (b) a dedicated gap subsection positioned **immediately after the topic section it responds to** (e.g., §2.2 reviews SSL for speech, §2.3 is the gap for SSL for speech, then §2.4 moves to the next topic). Both keep the gap adjacent to the literature that exposes it. Flag `GAP-PLACEMENT` only when the gaps are deferred to the final section of Ch 2.
6. **Duplicate related-work.** Does any contribution chapter (Ch 3, 4, 5, …) contain its own `Related Work` section that re-reviews material already in Ch 2? If so, flag it.
7. **Benchmark consistency.** Are the evaluation benchmarks introduced in Ch 2 actually used in every contribution chapter, or does one chapter quietly use a subset with no justification?
8. **Pyramid opener.** Does each chapter's first section open broad (what/why/history/progression) before narrowing? Or does it dive straight into the method?
9. **Flat subsection lists.** Does any section have more than five or six flat subsections directly under it (e.g., 2.1.1 through 2.1.7 all at the same level)?
10. **Cross-chapter summary links.** Does each contribution chapter end with a Summary question that explicitly hands off to the next chapter?

Output Pass 1 as a numbered list under `## Structural Issues`. One line per issue. Each issue carries a severity tag (`MUST-FIX`, `SHOULD-FIX`, `MINOR`) and points to the specific section. Example:

```
## Structural Issues

1. [MUST-FIX] Page math: Ch 3 subsections sum to 25 p, but Ch 3 is declared at 27 p.
2. [MUST-FIX] Gap placement: §2.5 Research Gaps at the end of Ch 2 collects
   all three gaps. Either embed each gap at the end of the relevant lit
   subsection, or split them into topic-adjacent gap subsections (e.g. §2.3
   immediately after §2.2).
3. [SHOULD-FIX] Balance: Ch 2 = 25 p, Ch 3 = 27 p, Ch 4 = 19 p, Ch 5 = 23 p.
   Ch 4 is thin — why?
4. [MINOR] Ch 5 §5.1 has 6 flat subsections. Consider grouping 5.1.5 + 5.1.6
   under a new 5.1.5 parent.
```

### Pass 2 — Section-by-section

**Skip entirely under Tier R.** Under Tier S, produce only the chapter-level notes (one short paragraph per chapter) and omit the per-bullet annotations underneath. Under Tier P, run as written.

Walk each chapter in order. For each section, check:

1. **Pyramid (opening question).** Does the first bullet ask a **what/why/history** question before a **how** question? If the first bullet is already mechanistic, flag `PYRAMID`.
2. **History of methods.** For every subsection that introduces a method, concept, or problem: is there at least one bullet that asks about history, progression, or why-still-relevant? If not, flag `MISSING-HISTORY`.
3. **Scope creep.** Does any bullet pull in detail that belongs in a later chapter (e.g., method specifics in Ch 1)?
4. **Role clarity (what/why/how).** Every question should be classifiable as **what is X?**, **why does X matter?**, or **how does X work?**. Mixed questions that attempt two roles at once should be split.
5. **Summary bullet.** Does the final subsection of each chapter carry a bullet that names the takeaway and hands off to the next chapter?

Output Pass 2 as `## Section-by-Section` with a subsection per chapter heading, and annotations underneath.

Do **not** flag missing figure placeholders here. Figures are handled in Pass 4.

### Pass 3 — Bullet-level

**Skip entirely under Tier R.** Under Tier S, produce only the **top 5** bullet-level annotations, ranked first by severity (MUST-FIX > SHOULD-FIX > MINOR), then by structural impact (issues that propagate to multiple downstream chapters outrank locally contained ones). Tier P uncapped.

Walk every bullet. For each bullet, check:

1. **Question form.** Does the bullet end in `?` and ask something, rather than assert? Statements belong in Step 5 (point form).
2. **Terseness.** Is the bullet one clause, no more? Multi-clause questions with commas or "and how" conjunctions should be split.
3. **No numbers yet.** Does the bullet cite a specific percentage, parameter count, EER, or WER? If so, flag — save numbers for Step 5.
4. **No jargon without role.** Is a term used that the reader has not yet met at this point in the outline?
5. **No duplicate question.** Has the same question already been asked elsewhere in the plan?

Format bullet-level annotations the same way as `supervisor-feedback`:

```
[§2.1.3 bullet 2] ISSUE_LABEL (SEVERITY): "quoted bullet"
→ Comment: what the problem is, one sentence.
→ Fix: suggested rewrite, one line.
```

### Pass 4 — Figure suggestions (constructive)

**Skip entirely under Tier R.** Under Tier S, cap at 3 suggestions (the highest-leverage slots only). Tier P uses the standard one-figure-per-5-pages cap.

This pass is not a defect check. The aim is to propose, based on the sections the student has already chosen, specific places where a figure would help the narrative. Treat this pass as a short advisory block the student can accept, modify, or ignore.

For each candidate figure suggestion, produce:

```
[§X.Y] Figure suggestion: short descriptive caption.
→ Why it helps: one sentence connecting the figure to the section's question set.
→ Rough content: what the figure would show (block diagram, timeline, taxonomy,
  results curve, architecture, data-flow, comparison table).
```

Typical slots worth scanning for:

- Ch 1 problem overview — where the challenge is high-level and multi-part.
- Ch 1 contributions overview — when there are ≥ 2 contribution chapters.
- Ch 2 first subsection of each theme — for taxonomy or timeline figures of a concept's evolution.
- Ch 2 architecture subsections — when several model families are compared.
- Each contribution chapter's method overview — for the proposed pipeline / architecture.
- Each contribution chapter's results subsection — for the main quantitative comparison.

Cap the suggestion list at roughly one figure per 5 pages of planned text, so the list stays useful rather than exhaustive. If the plan already contains figure placeholders, acknowledge them and only propose additions.

Output this as `## Figure Suggestions` in the review. Make clear in the opening line that these are suggestions, not required fixes.

### Pass 5 — Summary verdict

**Always runs.** Open the verdict by re-stating the maturity tier in one sentence so the student does not have to scroll back to the top. Then three to five sentences covering:

1. What the plan is ready for (e.g., Step 3 figures, or still needs a revision round).
2. The single biggest structural problem.
3. Page delta vs target and where to cut or grow.
4. Whether another iteration at Step 2 is needed before moving on.

The wording must align with the tier:

- **Tier R verdict:** "This is a Tier R review; further revision at Step 2 is needed before line-level feedback is worth producing." Name the failed checks. State that the next review will go deeper once the listed structural items are resolved. Do not estimate readiness for Step 3.
- **Tier S verdict:** "This is a Tier S review; another Step 2 iteration is expected after the structural fixes." Name the most consequential structural issue. State that the bullet-level coverage was deliberately narrowed and that the next pass will be comprehensive.
- **Tier P verdict:** State that the plan is ready for Step 3 once the polish-level notes are applied, or after one short revision if minor items remain.

Do not praise individual questions. If the overall shape is correct (Tier P only), say so in one sentence.

---

## 3. Issue Labels

Use these labels consistently. They are tuned to writing-plan review and are distinct from the prose-level labels in `supervisor-feedback`.

| Label | Meaning |
|---|---|
| `PYRAMID` | Opening narrows too fast; no broad what/why/history before mechanism |
| `MISSING-HISTORY` | No question asks about history, progression, or current relevance |
| `GAP-PLACEMENT` | Research gaps deferred to a single terminal section at the end of Ch 2 (a gap section placed immediately after its topic section, or a short gap paragraph at the end of each lit subsection, is fine) |
| `MAPPING` | Ch 2 does not explicitly state which contribution chapter each subsection motivates |
| `BALANCE` | Chapter-level page budgets are unbalanced (Ch 2 vs contributions, or contributions vs each other) |
| `PAGE-MATH` | Subsection page totals do not sum to the declared section/chapter total |
| `DUPLICATE-LIT` | Contribution chapter has its own Related Work that repeats Ch 2 |
| `BENCH-INCONSISTENT` | Benchmark or evaluation set differs across contribution chapters without justification |
| `FLAT-LIST` | More than 5–6 flat subsections under a single section heading |
| `SIGNPOST-OPENER` | Chapter opener only describes the section layout ("§2.1 reviews… §2.2 introduces…") instead of stating what the chapter contributes |
| `NON-QUESTION` | Bullet is a statement, not a question (belongs in Step 5) |
| `VERBOSE-Q` | Question is multi-clause and should be split or shortened |
| `OVER-SPECIFIC` | Specific numerical result cited in a Ch 1 or outline-level bullet |
| `SCOPE-CREEP` | Bullet pulls in detail that belongs in a later chapter |
| `MISSING-SUMMARY` | Chapter lacks a final summary bullet that hands off to the next chapter |
| `ROLE-UNCLEAR` | Question cannot be classified as what/why/how; mixes roles |
| `DUPLICATE-Q` | Same question already appears elsewhere in the plan |

Severity conventions follow `supervisor-feedback`:

- **MUST-FIX** — structural defect an examiner would flag, or a defect that blocks the next step (page math, missing mapping, gap placement, non-question bullets).
- **SHOULD-FIX** — weakens the plan without blocking it (history missing, flat list grouping, imbalance, benchmark inconsistency).
- **MINOR** — stylistic preference.

Figure suggestions carry **no severity** — they are not defects. See Pass 4.

---

## 4. What a Well-Shaped Plan Looks Like

Use these as positive calibration when writing the verdict. A well-shaped writing plan has the following properties:

The page-budget numbers below assume **PhD-thesis scale**. For QE or master's scale, halve the chapter targets proportionally (QE: Ch 1 ≈ 4 pp, Ch 2 ≈ 15 pp, single contribution chapter ≈ 25–30 pp, Ch 4 ≈ 4–5 pp; master's scales lower still). The structural rules (mapping, gap placement, summary handoff, etc.) are identical at all scales.

1. **Ch 1 (intro, ≈ 5 pp)** opens with what/why and ends with a one-page organisation map. Numbers and specific method names do not appear in Ch 1 except in the contributions list.
2. **Ch 2 (literature, ≈ 25 pp)** has a chapter abstract that names the contribution-chapter mapping explicitly. Every research gap sits adjacent to the literature that exposes it — either as a one-paragraph coda at the end of each theme subsection, or as a dedicated gap subsection placed immediately after its topic section (e.g., §2.3 Gap for SSL-for-speech directly after §2.2 SSL-for-speech). What the shape forbids is one terminal "Research Gaps" section at the end of Ch 2 that lumps every gap together after all the literature has been reviewed. The order of themes in Ch 2 follows the order of contribution chapters.
3. **Each contribution chapter (≈ 20–27 pp)** has: motivation → (brief) positioning against Ch 2 → method → setup → results → summary. The Related Work section, if present, is one paragraph that cross-references Ch 2.
4. **Ch n (conclusion, ≈ 5 pp)** names each contribution, revisits the gaps, and proposes future work.
5. **Page budget sums** cleanly at section, chapter, and thesis level, and the total is within the agreed target for the detected classification (PhD ≈ 100–115 p; QE ≈ 55–65 p; master's ≈ 30–50 p).
6. **Figure slots are identified** (not necessarily filled). The well-shaped plan leaves room for figures in the natural places — Ch 1 problem overview, Ch 1.2 contribution overview, each method section, each results subsection with a main finding. Whether the student pre-commits to placeholders is a style choice; this skill suggests slots in Pass 4 rather than requiring them.

A bundled example of a plan that is broadly well-shaped is at
`2-revise/thesis_outline_questions-refactor-with-pages-14April.md`.
Caveat: only its abstract and Chapter 1 have been reviewed by the supervisor; the
rest is unreviewed. Use the overall shape (page budgets, explicit mapping,
embedded gaps, summary handoffs) as positive calibration, but do not treat any
individual later-chapter bullet as supervisor-approved.

---

## 5. Calibration Examples

These examples are paraphrased from real supervisor feedback on student writing plans in this repo. Use them to tune severity and tone.

### Example 1 — Gap placement

Terminal gap section — flag:

```
[§2.5 heading] GAP-PLACEMENT (MUST-FIX):
"2.5 Summary and Research Gaps" (appearing at the end of Ch 2 after §2.2,
§2.3, and §2.4 have reviewed all three themes)
→ Comment: Gaps deferred to a single terminal section at the end of Ch 2.
  By §2.5 the reader has lost the thread — which gap supports Ch 3? Ch 4?
  Ch 5?
→ Fix: Dissolve §2.5. Either embed each gap as a short paragraph at the end
  of the lit subsection that exposed it, or move each gap into its own
  subsection directly after the matching topic (e.g., §2.3 Gap for SSL
  immediately after §2.2 SSL literature).
```

Gap section adjacent to the topic it responds to — **acceptable, do not flag**:

```
§2.2 SSL for speech and music [4 p]
§2.3 Research gap in SSL robustness [1 p]       ← gap sits beside its topic
§2.4 Model merging for speech [4 p]
§2.5 Research gap in merging under domain shift [1 p]
```

This pattern keeps every gap adjacent to the literature that exposes it,
which is the property the supervisor actually wants. No `GAP-PLACEMENT`
flag here.

### Example 2 — Balance

```
[Chapter page budgets] BALANCE (SHOULD-FIX):
"Ch 2 = 22 pages, Ch 3 = 35 pages, Ch 4 = 19 pages, Ch 5 = 23 pages"
→ Comment: Ch 2 has 22 p, Ch 3 has 35 p. You need to balance Ch 2 increase ->
  30 pages? Also Ch 4 is thin compared with Ch 3 and Ch 5.
→ Fix: Rebalance Ch 2 to ~28–30 p; justify Ch 4 brevity or grow it.
```

### Example 3 — Pyramid

```
[§2.1.1 first bullet] PYRAMID (MUST-FIX):
"- What is the masked-prediction objective used by HuBERT?"
→ Comment: You present immediately the task-domain mechanism. The level of
  detail at the beginning of this chapter must be higher and broader. What
  is this problem, how long has it been, its history, progression, and why
  still relevant today.
→ Fix: First bullet should ask "What is Self-Supervised Learning and why has
  it become central to speech and music processing in the last five years?"
  Move the HuBERT-specific bullet to §2.1.3.
```

### Example 4 — Duplicate related work

```
[§3.2] DUPLICATE-LIT (MUST-FIX):
"3.2 Related Work [1 page]"
→ Comment: In Ch 3 you have 3.2 (related work) — how different to Ch 2?
  History and background?
→ Fix: Either cut §3.2 and cross-reference Ch 2, or reduce it to a single
  paragraph that introduces only the prior methods you will compare
  against in §3.5.
```

### Example 5 — Non-question

```
[§4.3.1 bullet 2] NON-QUESTION (MUST-FIX):
"- Task arithmetic allows dynamic adjustment of domain contributions."
→ Comment: This is an answer, not a question. Belongs in Step 5 (point form).
  At Step 2 it should be framed as what you intend to show.
→ Fix: "How does task arithmetic enable dynamic adjustment of domain
  contributions through interpolation weights?"
```

### Example 6 — Over-specific

```
[§1.2.1 bullet 4] OVER-SPECIFIC (SHOULD-FIX):
"- How does the correlation loss achieve 24.49 % reduction on IC?"
→ Comment: Specific numbers belong in Ch 3 results, not in the Ch 1 outline.
→ Fix: "How does the correlation loss improve noise robustness on downstream
  tasks?"
```

### Example 7 — Figure suggestion (not a defect)

This example belongs in Pass 4 (`## Figure Suggestions`), not in the defect
list:

```
[§1.1] Figure suggestion: overview of the three limitations of current SSL
models (size, noise, domain separation).
→ Why it helps: §1.1 asks what the three limitations are, but the three are
  independent axes — a single diagram communicates the structure faster than
  three sequential paragraphs.
→ Rough content: three-column comparison (size bar, noise degradation curve,
  domain overlap Venn) with the thesis contribution chapter pointer beneath
  each column.
```

Note the framing: no severity tag, no "missing placeholder" flag, and the
section already has a valid question set. The figure is proposed, not
demanded.

### Example 8 — Signpost opener

```
[Ch 2 opening paragraph] SIGNPOST-OPENER (MUST-FIX):
"This chapter provides the foundational background for the three core
contributions of this thesis. §2.1 examines SSL for speech and music. §2.2
introduces SUPERB and MARBLE. §2.3 reviews knowledge distillation. Finally
§2.4 surveys model merging."
→ Comment: It should look more like an abstract to a paper — an abstract to
  the chapter. And why and how does the above support your thesis?
→ Fix: Replace with a 3–4 paragraph chapter abstract. Paragraph 1: the
  problem the chapter is about. Paragraph 2: what the literature has
  established. Paragraph 3: the gaps exposed and which contribution chapter
  each motivates.
```

### Example 9 — Benchmark inconsistency

```
[Ch 3 vs Ch 4 evaluation] BENCH-INCONSISTENT (MUST-FIX):
"Ch 3 evaluates on 3 SUPERB tasks. Ch 4 evaluates on the full SUPERB+MARBLE
suite."
→ Comment: You mention SUPERB and MARBLE — are these used in Ch 3 and Ch 4?
  If Ch 3 is the subset, justify it.
→ Fix: Either broaden Ch 3 to the full 5-task SUPERB subset, or add a one-line
  justification in §3.4.3 explaining the subset choice.
```

### Example 10 — Missing summary handoff

```
[End of Ch 4] MISSING-SUMMARY (SHOULD-FIX):
"§4.7 Summary" is present but no bullet names the limitation that motivates
Ch 5.
→ Comment: Each contribution chapter must end with a Summary bullet that
  hands off to the next chapter.
→ Fix: Add bullet "What is the key limitation of task arithmetic (shared
  initialisation) that motivates the training-free merging approach of Ch 5?"
```

### Example 11 — Full Tier R report shape (worked)

This is what a Tier R report looks like end to end. Use it as a length anchor: a Tier R report should be roughly this size, not three times longer.

```
# Writing-Plan Review

**Scale:** PhD thesis
**Maturity:** TIER R: Refactor required
**Failed checks:** C1, C2, C4, C5, C6
**What this report contains:** Maturity banner, structural Pass 1 (8 items), and verdict. Pass 2 (section-by-section), Pass 3 (bullet-level), and Pass 4 (figure suggestions) were deliberately skipped.

This plan needs a structural revision before line-level critique is worth producing. Five blocking checks failed: page budgets are missing on three chapters (C1), Ch 3 page math does not sum (C2), Ch 2 does not state which contribution chapter each subsection motivates (C4), gaps are collected in a terminal §2.5 (C5), and Ch 3 has its own Related Work that re-reviews Ch 2 (C6). Fix the eight items below and resubmit; expect at least one more revision round at Step 2 before moving to Step 3. The next review will produce full per-chapter and per-bullet feedback once the structural items are resolved.

## Structural Issues

1. [MUST-FIX] Page budgets: Ch 1, Ch 4, Ch 5 carry no `[N pages]` annotation. Add a budget per chapter and a total at the top.
2. [MUST-FIX] Page math: Ch 3 subsections sum to 25 p, but Ch 3 is declared at 27 p.
3. [MUST-FIX] Mapping: the Ch 2 abstract names §2.1–§2.4 but does not state which contribution chapter each motivates. Add the mapping in the abstract.
4. [MUST-FIX] Gap placement: §2.5 "Research Gaps" collects all three gaps at the end of Ch 2. Embed each gap in its lit subsection, or split into topic-adjacent gap subsections.
5. [MUST-FIX] Duplicate lit: §3.2 "Related Work" repeats material from §2.3. Cut to one paragraph that cross-references §2.3.
6. [SHOULD-FIX] Balance: Ch 2 = 22 p, Ch 3 = 35 p. Rebalance Ch 2 to ~28–30 p.
7. [SHOULD-FIX] Ch 2 ordering: §2.1, §2.2, §2.3 review themes in order distillation, merging, SSL, but contribution chapters are Ch 3 (distillation), Ch 4 (task arithmetic), Ch 5 (permutation merging). Reorder §2.x to mirror the contribution sequence.
8. [SHOULD-FIX] Summary handoff: Ch 4 ends with §4.7 "Summary" but no bullet names the limitation that motivates Ch 5.

## Summary Verdict

This is a Tier R review; further revision at Step 2 is needed before line-level feedback is worth producing. The single biggest issue is gap placement (item 4): once gaps are repositioned next to the literature that exposes them, several downstream items (mapping, Ch 2 ordering) become much easier to fix. Total declared pages cannot be confirmed because three chapter budgets are missing; resolve item 1 first so the next review can verify the page-balance arithmetic. Resubmit after addressing items 1 to 8, and the next review will run all four numbered passes at full depth.
```

Three properties of the Tier R example to preserve in real output:

1. **Banner first, paragraph explanation second, list third, verdict last.** No section-by-section block, no bullet-level annotations.
2. **The structural list is short (≤ 8) and prioritised by severity.** No MINOR items.
3. **The verdict re-states the tier and the next-step expectation.** The student must not have to guess whether another iteration is needed.

---

## 6. Tone Guidance

Prof. Chng's register is a useful anchor but not a ceiling. Short, numbered, directive-style comments are welcome when they are self-explanatory. When the rule being applied is non-obvious to a student new to the method, a second sentence giving the *reason* is preferable to a cryptic one-liner.

Examples of acceptable registers:

- Terse (ES-style): "Ch 2 is too long, move 2.1.6, 2.1.7 as new subsection?"
- Expository (also acceptable): "Ch 2 §2.1 runs to seven flat subsections; grouping 2.1.6–2.1.7 under a new 2.1.x on downstream evaluation keeps the subsection list readable."
- Softer argumentation register (Nancy-style): "Would it make sense to make the mapping between §2.3 and Ch 4 explicit?"

All three are appropriate. Choose based on whether a reader seeing the comment cold would understand the directive without further context.

Avoid:

- Padding and generic advice ("good writing is concise"). Every comment must point at a specific section, subsection, or bullet.
- Praise for individual bullets. The plan is praised at most once, in the summary verdict.
- Polishing bullet wording. Wording is Step 5 and Step 6 work; at Step 2 only flag non-questions, multi-clause questions, and over-specific numbers.
- Re-explaining basic academic-writing rules. Cite by reference (e.g. `academic-writing §2.1`) instead of rewriting the rule inline.

---

## 7. Integration with Other Skills

- **academic-writing** — loaded as a dependency when flagging `VERBOSE-Q`, `NON-QUESTION`, `OVER-SPECIFIC`. The prose rules in academic-writing §1, §2, §4 are the reference for the suggested fix.
- **supervisor-feedback** — **do not load** when reviewing a list of questions. Its 17 prose labels do not apply to bullet questions. If the user asks for both in the same session, run `list-of-questions` first, finish, then re-prompt for `supervisor-feedback` on whatever prose section they want reviewed.
- **point-form-answers** — the next stage. After a list of questions passes this skill's structural pass, the student moves to Step 5 and writes bullet-form answers underneath each question. That artefact is reviewed by `point-form-answers`, not this skill.

---

## 8. Scope Control

- If the user submits the full plan, review all chapters.
- If the user submits one chapter of the plan, review only that chapter but still check page math and cross-chapter consistency against the chapter's own declared totals.
- If the user submits only an abstract, hand off to `supervisor-feedback` (stage 1).
- If any bullet is already answered with prose or a point form, flag `NON-QUESTION` and tell the user this document looks like a stage-5 point-form artefact; they should re-submit it under that skill.
