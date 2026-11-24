---
name: academic-writing
description: "Writing rules for Prof. Chng Eng Siong's PhD students (NTU speech lab), drawn from his dated comments on earlier theses and the revision history of finished ones. Load when writing, revising or tightening a thesis chapter, abstract, conference paper or journal manuscript ('revise this paragraph', 'tighten the writing', 'make it less verbose', 'sounds like AI', 'check my introduction', 'thesis draft', 'revise stage 6'), or when the user gives LaTeX and asks for improvements. Also the rule reference cited by supervisor-feedback, list-of-questions, point-form-answers and feedback-revision. OVERRIDES default tendencies toward verbose, hedging or decorative prose."
---

# Academic Writing (Chng lab)

Paths are relative to this repository's root (three directories above this file). Evidence for every rule, with real before → after text from earlier theses: `lab_thesis/*/supervisor-log.md`. Examples below are neutral placeholders. Structure templates: `lab_thesis/blueprint.md`. Ordinary good practice (complete sentences, acronyms expanded once, symbols defined, "in order to" → "to") is assumed and not restated.

**Voice.** Match the author's own approved text (their published papers, chapters ES already accepted): person, sentence length, plainness, spelling convention, natural verbs. Do not impose another student's habits or a generic style guide.

## 1. What ES checks on every student

1. **Numbers where results are claimed** (abstract, Ch. 1 contribution items, chapter openings and summaries, conclusion): magnitude, baseline named, corpus named, tasks named one by one when the benchmark has tasks. Missing → `MISSING-NUMBERS`; never invent. Motivation prose (Ch. 1 background) stays light on numbers.
2. **Short and numeric abstract at once**: cut padding to make room.
3. **Counts agree** across abstract, Ch. 1 and Ch. 2: challenges, research problems, contributions, contribution chapters. ES: "2 directions? 3 chapters?"
4. **Each contribution ties to its paper and chapter.**
5. **Literature review:** history and progression first, with a timeline figure; a method-vs-corpus results table per surveyed area, reused in the contribution chapter; recent strong methods included; each gap placed next to the literature that exposes it and mapped to a named chapter. When ES asks for a topic outside the thesis, state the scope and the exclusion explicitly instead of reviewing it.
6. **Chapter opening = abstract of the chapter**: neither a list of what each section contains nor "too dense with information". Background goes to a Motivation section.
7. **No second related-work section** in a contribution chapter; at most a short positioning against the works it compares with.
8. **Figures over prose** for progressions and contrasting cases, including a high-level figure in Ch. 1; the body text walks through each figure's encoding.
9. **Merge** paragraphs or subsections that develop or re-motivate the same idea ("Join the text").
10. **Formal titles** (ES on a title starting "In Defence of ...": "a bit loud").
11. **Not verbose, not AI-sounding** (ES, 16 Oct): §2 and §3.

## 2. Prose rules

- No em or en dash as a parenthetical.
- Overclaiming: "ensures/guarantees" → "encourages/reduces"; "prove" → "show"; "novel" → "proposed"; "enhancements" → "improvements"; "state-of-the-art" only when the table on the page shows it, otherwise "competitive with [named method]".
- Assert results, hedge causes. Concede the conditions where the method loses, in the same sentence ("X lowers the error on A and B, although baseline Y remains slightly better on C").
- Quantify instead of intensify: "a substantially smaller model" → "N% fewer parameters"; "drops significantly" → "rises from A% to B%".
- Deletion test, sentence by sentence and then clause by clause: delete it; if no fact, number, condition or logical step is lost, leave it deleted. Run it before any rewording.
- Intensifier test: delete "significantly", "crucial", "explicitly", "effectively", "real-world", "thereby"; if the claim is unchanged, leave it deleted.
- One hedge at most: "could potentially hinder" → "may hinder", or "hinders" if the result shows it.
- AI tells: stacked "Moreover/Furthermore/Additionally" openers, "In recent years," openers, "not X, but Y" for effect, "delve", "landscape", "showcase", "promising", "underscore the importance of", "it is worth noting", re-expanding an acronym already defined.
- Name the mechanism instead of a vague qualifier ("less sensitive to noise": say why); when a constraint is removed, say what that allows.
- Claim first; citations, cross-references and conditions last.
- Adapted methods are named as adapted: "this thesis proposes a method that ..." → "this thesis adapts [prior method] \cite{x} to [task], with an emphasis on ...".
- The system achieves performance, not the representation it consumes; a model is fine-tuned, not its representation.
- Each cited sentence claims only what that work supports; cite each named model, dataset and benchmark at first mention in every chapter.
- Each equation follows a sentence saying what it computes; one notation convention (scalars, vectors, matrices, sets) throughout.
- Sentence case for concept phrases ("Flexible Domain Unification" → "flexible domain unification").
- Paragraphs have at least two sentences. Merge consecutive paragraphs that share a subject when the second opens with a contrast back to the first ("Despite", "However"); keep the break when the subject or the claim changes.

## 3. Fix patterns that passed ES's review

Apply in this order: rows 1 to 8 delete, rows 9 to 11 reword. Most of the cut came from deletions.

| Pattern | Before → after |
|---|---|
| 1. Delete restating or announcing sentences | "Each research problem is addressed by one contribution chapter, as discussed below." → deleted |
| 2. Delete trailing benefit clauses and sentences | "..., thereby improving the model's ability to focus on ..." → "."; "This enhances the model's ability to ..." after a method description → deleted |
| 3. Delete importance re-assertions | "..., as addressing this issue is crucial for practical deployment." → "."; "..., with an emphasis on X due to its broader impact." → "." |
| 4. Delete sentences that re-interpret a result just shown | "These findings confirm that step X is beneficial." → deleted; "Since the test set is recorded in the wild, these results reflect how well ..." → deleted |
| 5. Delete meta-lists before results | "Three points follow from the table. First, ..." → state the results directly |
| 6. Delete method recaps in the results | A sentence restating how the method or the setup works, already given in the method or setup section → deleted |
| 7. Delete preambles that restate known facts | "Given that each X is computed independently, if ..." → "If ..."; "Building on the representations described above, the ..." → "The ..." |
| 8. One pointer per link | Second and later "As discussed in \sref{x}," or "Chapter N addresses this aspect with ..." → deleted |
| 9. Plain verbs for padded phrases and nominalizations | "can be broadly categorized into" → "fall into"; "The strong performance of X can be attributed in part to Y" → "X performs well because of Y"; "suffer performance degradation" → "degrade"; "aims to develop" → "develops"; "leads to the suppression of" → "suppresses"; "provides a promising means of addressing" → "can address" |
| 10. Short references to named things | "the [Full Component Name] component of the proposed [M] module" → "this component"; "[full name] ([ACR])" after its first definition → "[ACR]"; "in this thesis" or "throughout the thesis" where the scope is obvious → deleted |
| 11. Claim first, reference last | "\sref{x} showed that ..." → "..., as reviewed in \sref{x}." |
| 12. Keep the author's surviving words | Delete, then patch only the dangling antecedent; do not reword the rest |

**Thesis register.** John (2014) writes impersonally (passive, "this chapter"); Hu (2025) writes "we". Pick one and apply it everywhere. Impersonal conversions: "our" → "the proposed"; "We hypothesize" → "This chapter hypothesizes"; "We define $p$ as" → "Let $p$ denote".

## 4. Thesis vs paper

| | Thesis chapter | Conference paper |
|---|---|---|
| Roadmap | "The chapter is organised as follows. Section 4.1 first ..." (J), "Chapter 3 is organized as follows. Sec. 3.1 ..." (H) | No "remainder of this paper ..." |
| Contributions | One item per chapter (J: bold label + citation; H: "Chapter 3: We propose ..."), with numbers and the paper and chapter it comes from (ES) | Prose, or inline (i)/(ii)/(iii) |
| Experiment headings | Declarative ("Ablation study", "Effect of X") | Question framing allowed |
| Related work | Ch. 2 only | In each paper |
| Limitations | Where the design choice is made, plus a conclusion section | Briefly, after results |

## 5. Before calling a thesis finished

Run each as a separate pass:

1. **Citation fidelity, chapter by chapter**: open each cited paper and check the sentence. Typical fixes: "Studies by \cite{a} and \cite{b} have shown" → "A survey \cite{a} has shown"; a citation block split so each category cites only its own papers; unsupported keys removed; derived numbers (relative reductions, averages) recomputed.
2. **Headline numbers** identical in abstract, Ch. 1, chapter opening, chapter summary and conclusion. A re-run or a newly added baseline changes all of them.
3. **Terminology and macros**, every occurrence at once: one name per concept, one hyphenation ("pre-trained" or "pretrained"), one acronym expansion, and the project's own cross-reference macros instead of `Figure~\ref{}`. Some thesis classes define their own `\cref`; check before loading `cleveref`.
4. **Bibliography**: unused entries removed, wrong DOIs fixed, retracted papers dropped, arXiv entries replaced by published versions.
5. **Front matter**: Symbols and Acronyms list matching usage, list of publications, NTU statements with no template placeholders.

## Delivering revisions

Read the whole section first, keep the diff minimal, preserve every LaTeX command (`\cite`, `\ref`, `\label`, `\gls`, `\thesisrevision`), mark pending items `\textit{TBD}` and unverified hypotheses `\textcolor{red}{...}`. Deliver edits the way the student's project `CLAUDE.md` says; without one, give old → new pairs the student can paste (Overleaf).
