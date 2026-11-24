---
name: list-of-questions
description: "Review a thesis writing plan / list of questions (Step 2 of Prof. Chng's six-step method; also called the writing plan, thesis outline or list of research questions): a numbered hierarchy of chapters and sections whose items are questions ending in '?', with no answers yet. Trigger on 'review my list of questions', 'review my writing plan', 'check my thesis outline', 'review my research questions', 'revise stage 2', 'check my step 2'. Not for abstracts or chapter prose (use supervisor-feedback) or point-form answers (use point-form-answers). ES checks big-to-small structure, the history of each problem, results tables for surveyed methods, research gaps placed next to their literature, explicit chapter mapping, consistent counts and terse questions."
---

# List-of-Questions Review (stage 2)

The writing plan comes before any prose. ES reviews its **structure, not its wording**: the chapter has the wrong shape, §2.1 is too long, the gaps are in the wrong place, Ch. 2 does not say which chapter each theme supports. His guiding principle: "The idea is to present big to small -> you presented immediately the task domain, the level of detail at the beginning of this chapter must be higher and broader. What is this problem, how long has it been, its history, progression and why still relevant today."

Paths are relative to this repository's root (three directories above this file). Read `lab_thesis/blueprint.md` (the target shape) and the writing-plan comments in `lab_thesis/*/supervisor-log.md` (Fabian, 14 Feb 2026; Duc-Tuan, 16 and 30 Mar 2026) before reviewing.

**Register.** Capture his priorities, not his telegraphic style: if a one-line directive would be cryptic to a student reading it cold, write two short sentences. Every comment points at a section or bullet. No generic advice, no praise for single questions, no wording polish (wording is Step 5 and 6 work).

## 1. What ES looks for at Step 2

- Four to eight short bullets per chapter, often a demand phrased as a question ("ch 2.1 is too long, move 2.1.6, 2.1.7 as new subsection?").
- The lab shape (`blueprint.md`): Ch. 1 introduction, Ch. 2 literature review in the same order as the contributions, one chapter per contribution, conclusion.
- History and progression in every literature subsection ("How long has the problem been? And how is it today? A very broad overview in the beginning").
- A results table per surveyed area that the contribution chapter reuses ("In 2.1.3 there should be a comprehensive table showing performance against corpus and this is used to compare again in ch 3"; "like a summary and review paper").
- Figures are welcome where words fail ("A picture to overview the problems"), but placeholders are not required at Step 2: a missing figure cue is never a defect here; Pass 4 suggests figures.
- He sends a plan back for: no history, gaps collected in one closing section, unclear chapter mapping, a contribution chapter repeating related work, benchmarks that change between chapters, counts that disagree, statements instead of questions, numbers in question bullets.

## 2. Procedure

Two internal pre-passes decide the depth, then the passes run, then the verdict. Pre-pass results (scale, tier, check codes) never appear in the report: no banner, no tier name, no check codes, no "what this report contains" line. Do not interleave passes.

### Pre-pass A: scale

Classify from the contribution chapters (chapters presenting a new method or study) or from the user's statement, which overrides:

| Scale | Trigger |
|---|---|
| PhD thesis | 2 or more contribution chapters |
| QE proposal or master's thesis | exactly 1 contribution chapter |
| Ambiguous | the plan calls itself one thing and has the shape of another |

At QE or master's scale, do not flag "only one contribution chapter" or "too few chapters" (Introduction, Literature, Contribution, Conclusion is the canonical shape), and one history question per literature subsection is enough (a PhD plan also needs a field timeline figure in Ch. 2). Everything else applies at every scale. If ambiguous, review at the closest scale and ask which format is intended in one sentence of the verdict.

### Pre-pass B: maturity (decides which passes run)

| # | Check | Blocking |
|---|---|---|
| C1 | Mapping explicit: the Ch. 2 opening or the subsection codas state which contribution chapter each theme motivates | yes |
| C2 | Gap placement: each gap sits next to the literature that exposes it, not in one terminal section of Ch. 2 | yes |
| C3 | No contribution chapter re-reviews Ch. 2 in its own Related Work | yes |
| C4 | At least 80% of bullets end in `?` and ask something | yes |
| C5 | Pyramid opener: each chapter's first subsection asks a broad what/why before any mechanism | no |
| C6 | Ch. 2 theme order mirrors the contribution-chapter order | no |
| C7 | Every contribution chapter ends with a summary question that hands off to the next chapter | no |

| Tier | Trigger | Produced |
|---|---|---|
| Refactor | 2 or more blocking checks failed, or 4 or more checks failed | Pass 1 capped at 8 items (MUST-FIX and the worst SHOULD-FIX, no MINOR) and the verdict. No Pass 2, 3 or 4 |
| Structural | 1 blocking check failed, or all 3 shape checks failed | Pass 1, Pass 2 as chapter-level notes only, Pass 3 top 5 issues, Pass 4 up to 3 suggestions, verdict |
| Polish | no blocking check failed and at most 2 shape checks failed | all passes uncapped, verdict |

"Give me the full review anyway" or "ignore the maturity gate" runs every pass uncapped. A refactor-tier report fits on one screen: drop the lowest-severity items rather than regroup them.

The report starts with `# Writing-Plan Review`, then `## Structural Issues`.

### Pass 1: structural (always)

1. **Counts agree:** challenges, research problems, contributions and contribution chapters match across the abstract questions, Ch. 1 and the chapter list (`COUNT-MISMATCH`; ES: "2 directions? 3 chapters?").
2. **Ch. 2 ordering** mirrors the contribution chapters.
3. **Explicit mapping** from each Ch. 2 theme to its contribution chapter. Silence is MUST-FIX.
4. **Gap placement:** flag only a single terminal "Research Gaps" section at the end of Ch. 2. A short gap paragraph at the end of each literature subsection, or a gap subsection placed directly after the topic it responds to, is fine.
5. **Duplicate related work** in a contribution chapter.
6. **Results tables:** each surveyed area has a question on what existing methods achieve on which corpus, and the contribution chapter plans to compare against the same table (`NO-LIT-TABLE`).
7. **Benchmark consistency** across contribution chapters, or a stated reason for a subset.
8. **Pyramid opener** for each chapter's first section.
9. **Flat lists:** more than five or six subsections at one level.
10. **Summary handoffs** at the end of each contribution chapter.

One line per issue, with a severity tag and a section pointer:

```
## Structural Issues

1. [MUST-FIX] Gap placement: §2.5 "Research Gaps" collects all three gaps at the end of Ch 2. Embed each gap at the end of the literature subsection that exposes it, or place it directly after its topic section.
2. [MUST-FIX] Counts: the abstract questions name two research directions, but the plan has three contribution chapters. State the count once and use it everywhere.
3. [SHOULD-FIX] Results table: §2.2 surveys the methods, but no question asks what they achieve on which corpus. Add one, and compare against the same table in Ch 4.
4. [SHOULD-FIX] §5.1 has six flat subsections. Group 5.1.5 and 5.1.6 under a new parent.
```

### Pass 2: section by section (Polish; chapter-level notes only under Structural)

For each section: **pyramid** (the first bullet asks what, why or history before how: `PYRAMID`); **history** (each subsection that introduces a method or problem asks how long it has existed, how it progressed and why it still matters: `MISSING-HISTORY`); **scope creep** (detail that belongs to a later chapter); **role** (each question is a what, a why or a how; split mixed ones); a **summary bullet** at the end of each chapter. Output `## Section-by-Section` with one subsection per chapter. No figure flags here.

### Pass 3: bullet level (Polish; top 5 under Structural)

For each bullet: a question, not a statement (`NON-QUESTION`; statements belong in Step 5); one clause (`VERBOSE-Q`); no specific numbers yet (`OVER-SPECIFIC`); no term the outline has not introduced; not a repeat of another question (`DUPLICATE-Q`). Under Structural, rank by severity, then by how many chapters the issue propagates to.

```
[§2.1.3 bullet 2] LABEL (SEVERITY): "quoted bullet"
→ Comment: the problem, in one sentence.
→ Fix: suggested rewrite, in one line.
```

### Pass 4: figure suggestions (Polish; up to 3 under Structural)

Not defects and carry no severity; say so in the first line of `## Figure Suggestions`. At most two per chapter. Slots ES asked for in earlier plans: a Ch. 1 overview of the problems; a worked example of each challenge (input, system, wrong decision); a research timeline in Ch. 1 or 2; a history figure for each literature theme; each method overview; each main result. If the plan already has figure placeholders, acknowledge them and only propose additions.

```
[§X.Y] Figure suggestion: short caption.
→ Why it helps: one sentence tied to the section's questions.
→ Rough content: block diagram, timeline, taxonomy, results curve, architecture or comparison table.
```

### Pass 5: verdict (always)

Three to five sentences of plain prose: the biggest structural problem and what it blocks downstream, then the next step stated directly ("Resubmit after addressing items 1 to 6; another Step 2 iteration is expected before moving to Step 3." or "After applying the notes above the plan is ready for Step 3."). If the overall shape is right, say so once.

## 3. Labels

| Label | Meaning | Usual severity |
|---|---|---|
| `COUNT-MISMATCH` | Challenge, problem, contribution or chapter counts differ between the abstract questions, Ch. 1 and the chapter list | MUST-FIX |
| `MAPPING` | Ch. 2 does not state which contribution chapter each theme motivates | MUST-FIX |
| `GAP-PLACEMENT` | Gaps deferred to one terminal section at the end of Ch. 2 | MUST-FIX |
| `DUPLICATE-LIT` | A contribution chapter has its own Related Work that repeats Ch. 2 | MUST-FIX |
| `NON-QUESTION` | A bullet is a statement, not a question | MUST-FIX |
| `SIGNPOST-OPENER` | The chapter opener only lists the sections ("§2.1 reviews ... §2.2 introduces ...") instead of saying what the chapter contributes | MUST-FIX |
| `NO-LIT-TABLE` | A surveyed area has no question on what existing methods achieve on which corpus | SHOULD-FIX |
| `BENCH-INCONSISTENT` | Benchmarks or evaluation sets differ across contribution chapters without a reason | SHOULD-FIX |
| `PYRAMID` | The opening narrows too fast: no broad what, why or history before the mechanism | MUST-FIX |
| `MISSING-HISTORY` | No question on history, progression or current relevance | SHOULD-FIX |
| `FLAT-LIST` | More than five or six flat subsections under one heading | SHOULD-FIX |
| `MISSING-SUMMARY` | A chapter lacks a final summary bullet that hands off to the next chapter | SHOULD-FIX |
| `SCOPE-CREEP` | A bullet pulls in detail that belongs to a later chapter | SHOULD-FIX |
| `ROLE-UNCLEAR` | A question mixes what, why and how | MINOR |
| `VERBOSE-Q` | A multi-clause question that should be split or shortened | MINOR |
| `OVER-SPECIFIC` | A specific numerical result in a question bullet | SHOULD-FIX |
| `DUPLICATE-Q` | The same question appears elsewhere in the plan | SHOULD-FIX |

## 4. Calibration

The real Step-2 comments and their fixes are in the logs. Typical flags, with neutral placeholders:

| Label | Flagged | Fix |
|---|---|---|
| `GAP-PLACEMENT` | "2.5 Summary and Research Gaps" after §2.2 to §2.4 have reviewed every theme | Dissolve §2.5: each gap at the end of its subsection, or directly after its topic (§2.2 topic, §2.3 its gap, §2.4 next topic is fine) |
| `PYRAMID` | First bullet of §2.1.1: "What is the training objective of model X?" | "What is [the field] and how has it developed?"; move the model-specific bullet later |
| `DUPLICATE-LIT` | "3.2 Related Work" | Cut and cross-reference Ch. 2, or one positioning paragraph covering only the methods compared in §3.5 |
| `NON-QUESTION` | "- Method X allows dynamic adjustment of Y." | "How does method X allow dynamic adjustment of Y?" |
| `OVER-SPECIFIC` | "- How does the proposed loss achieve a 24% reduction on task T?" | "How does the proposed loss improve robustness on downstream tasks?" |
| `SIGNPOST-OPENER` | "This chapter provides the background ... §2.1 examines ... §2.2 introduces ..." | A chapter abstract: the problem, what the literature established, the gaps and the chapter each motivates |
| `BENCH-INCONSISTENT` | Ch. 3 uses three tasks of benchmark B, Ch. 4 the full suite | The same set everywhere, or the subset justified in one line |
| `MISSING-SUMMARY` | "§4.7 Summary" with no bullet naming the limitation that motivates Ch. 5 | "What limitation of method X motivates the approach of Ch. 5?" |
| `NO-LIT-TABLE` | §2.1 lists prior methods with no results question | "What do existing methods achieve on corpus C under condition N? (table, reused in Ch. 3)" |
| `COUNT-MISMATCH` | The abstract says "two research directions"; the plan has three contribution chapters | One sentence with every count, repeated in Ch. 1 |

**Refactor-tier length anchor** (the whole report):

```
# Writing-Plan Review

## Structural Issues

1. [MUST-FIX] Mapping: the Ch 2 abstract names §2.1 to §2.4 but does not state which contribution chapter each motivates. Add the mapping to the abstract.
2. [MUST-FIX] Gap placement: §2.5 "Research Gaps" collects all three gaps at the end of Ch 2. Embed each gap in its literature subsection, or split them into topic-adjacent gap subsections.
3. [MUST-FIX] Duplicate lit: §3.2 "Related Work" repeats §2.3. Cut it to one paragraph that cross-references §2.3.
4. [MUST-FIX] Counts: the abstract questions promise two contributions, but Ch 1 lists three. Use one count everywhere.
5. [SHOULD-FIX] Ch 2 ordering: the themes run in the order of Ch 4, Ch 3, Ch 5. Reorder them to mirror the contribution chapters.
6. [SHOULD-FIX] Summary handoff: Ch 4 ends with §4.7 "Summary", but no bullet names the limitation that motivates Ch 5.

## Summary Verdict

The biggest issue is gap placement (item 2): once each gap sits next to the literature that exposes it, the mapping and the Ch 2 order (items 1 and 5) become easy to fix. Resubmit after addressing items 1 to 6; another Step 2 iteration is expected before moving to Step 3, and the next review will go deeper once the structural items are resolved.
```

## 5. Hand-offs and scope

- Cite `academic-writing` by section for wording rules; do not restate them. Do not load `supervisor-feedback` for a question list.
- One chapter submitted: review that chapter and its references to other chapters.
- Only an abstract: `supervisor-feedback` (stage 1).
- Bullets already answered: flag `NON-QUESTION` and say the document looks like Step 5 (`point-form-answers`).
