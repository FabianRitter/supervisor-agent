# v2 Review — YueHeng Writing Plan (14-Apr-2026)

*Stage detected: Step 2 (list of questions / writing plan). Numbered chapter hierarchy with `[N Page]` budgets and bullet-point research questions — reviewed per `list-of-questions/SKILL.md`.*

---

## Structural Issues

1. **[MUST-FIX] Thesis total is far under the NTU PhD target.** Declared total is "Chapter 1–4 [61 pages]" + Abstract [1p] + Math Notation [1p] = **63 pages**. The agreed target for an NTU PhD is ~100–115 pages. You are ~40 pages short. Either add contribution chapters (see issue 2) or materially grow the existing ones.

2. **[MUST-FIX] Only one contribution chapter.** The plan has Ch 1 (Intro) → Ch 2 (Lit) → **Ch 3 (CS augmentation via VC+TTS)** → Ch 4 (Conclusion). A PhD thesis typically carries 2–3 contribution chapters. If CS augmentation is the only technical contribution, the thesis reads as a master's-scale scope. Decide now what Ch 4 and Ch 5 will be (e.g., a continual-learning chapter and a phonetic/IPA chapter — both are gestured at in 4.2 as "future work", but those look like actual contributions you intend to make). Promote them into Ch 4 and Ch 5, and renumber the conclusion to Ch 6.

3. **[MUST-FIX] No explicit mapping from Ch 2 subsections to contribution chapter(s).** There is no chapter abstract for Ch 2 and no end-of-subsection line saying "this motivates Ch 3 / Ch 4 / ...". With only one contribution chapter the mapping is trivially obvious, but once Ch 4 and Ch 5 are added (see issue 2) the reader must be told which literature theme motivates which contribution. Add a 3–4 paragraph chapter abstract at the top of Ch 2 that names the mapping.

4. **[MUST-FIX] Research gaps are not embedded in Ch 2.** The only "challenges" list appears in Ch 1.1 (Lack of Data, Language Confusion). Ch 2 has no gap paragraph at the end of §2.2 (SFMs), §2.3 (evaluation), §2.5 (CS data), or §2.6 (augmentation). The reader finishes Ch 2 without knowing which gap motivates Ch 3. Move the "challenges" discussion out of Ch 1 and embed one short gap-paragraph at the end of each Ch 2 theme — pointing to the contribution chapter that addresses it.

5. **[MUST-FIX] Numbering is inconsistent across the plan.** 1.1, 2.2, 2.4, 3.3, 3.4, 4.2 are numbered; "Contribution", "2.1", "2.3", "2.5", "2.6", "2.7", "3.1", "3.2" are missing their numbers and appear as bullets. Either number every section/subsection or use a clear bullet hierarchy, but pick one. Examiners and the reader use the table of contents to navigate; unnumbered sections break that navigation.

6. **[MUST-FIX] Many bullets in Ch 1.1, §2.2, §2.6, Ch 3 and Ch 4 are statements, not questions.** Examples: "Lack of Data", "Language Confusion", "Architecture", "Encoder-Decoder (Whisper)", "Text Synthesis", "TTS", "Introducing Cosyvoice", "Components of Cosyvoice", "Finetuning Cosyvoice to generate synthetic data", "Addressing the data issue…". At Step 2 every bullet must end in `?`. Statements belong in Step 5.

7. **[MUST-FIX] Ch 3 has no Related Work / positioning section and no question list for §3.3 (Training Pipeline) or §3.3 Results.** §3.3 and the Results subsection are listed only with page counts — no bullets beneath. Without bullets these sections have no plan. Add 3–5 questions to each.

8. **[MUST-FIX] Ch 3 Conclusion has no handoff bullet.** §3.4 Conclusion [1 page] has no bullets. Each contribution chapter must end with a summary question that names the limitation motivating the next chapter. Currently Ch 3 hands off to nothing — partly because Ch 4 is the conclusion (see issue 2). Once Ch 4 and Ch 5 are added, Ch 3 summary must name what Ch 4 will address.

9. **[SHOULD-FIX] Chapter balance is skewed by the missing contributions.** Ch 2 = 25p, Ch 3 = 20p — the ratio itself is fine, but once two more contribution chapters are added, the plan needs to stay roughly balanced (each contribution chapter ~20–25p, Ch 2 growing to ~28–30p to mirror them). Plan the page budget with the final chapter count in mind before writing.

10. **[SHOULD-FIX] Ch 1 contains scope-creep material that belongs in Ch 2.** "Different types of Code-switching" (intra-sentential, inter-sentential, tag-switching) and the two challenge sub-items (Lack of Data, Language Confusion with their references) are literature-review material. Ch 1 should ask *what* and *why* at high level; it should not enumerate CS taxonomy. Move these to §2.5 (CS data) or to a new §2.x on the CS problem.

11. **[SHOULD-FIX] No history/progression bullet for ASR (§2.1), for evaluation metrics (§2.3), or for CS as a problem.** §2.2 has a good history bullet ("HMM-GMM → E2E encoder-decoder"). §2.1 (ASR) lacks the equivalent. §2.3 (evaluation) does not ask when/why MER replaced WER. §2.5 (CS data) does not ask how long CS has been studied or how corpora have evolved (SEAME 2010 → ASRU 2019 → ASCEND 2022). Add one history bullet to each.

12. **[SHOULD-FIX] Benchmark consistency is unclear.** §2.5 lists SEAME / ASCEND / ASRU / IMDA; §2.7 lists a SEAME baseline only; Ch 3 Results has no bullets so we cannot verify which datasets it evaluates on. Declare now which subset Ch 3 (and Ch 4, Ch 5 once added) will report on, and if it is a subset of the §2.5 list, justify the choice in §3.3.

13. **[SHOULD-FIX] Ch 4 future-work bullets are statements in parentheticals, not questions.** "Addressing the data issue (Improving TTS / Data pipeline or Text Generation for code-switching text)" is a statement with a parenthetical gloss. Restate as "How can the data bottleneck be further addressed through improved TTS, pipeline design, or CS text generation?" — and as noted in issue 2, some of these may belong as their own contribution chapters rather than as future work.

14. **[MINOR] §2.6 Augmentation is 8 pages — the longest subsection in Ch 2, and larger than §2.2 (5p).** Since CS augmentation *is* the topic of Ch 3, a large §2.6 risks duplicating Ch 3 content. Cap §2.6 at ~5p and defer the detailed method comparisons to Ch 3's (currently-missing) positioning section.

---

## Section-by-Section

### Chapter 1 — Introduction [6 p]

**§1.1 Background [5 p]**

- [§1.1 bullet 1] PYRAMID (SHOULD-FIX): "What is Speech Recognition?"
  - Comment: A fine *what* opener, but there is no follow-up asking how long ASR has been a problem, how it has progressed, why it is still relevant. Without that pyramid, Ch 1 reads as a list of definitions.
  - Fix: Add a second bullet "How has ASR evolved from HMM-GMM to E2E to speech foundation models, and why is CS still an open problem today?"

- [§1.1 "Different types of Code-switching"] SCOPE-CREEP (SHOULD-FIX): "Different types of Code-switching"
  - Comment: Taxonomy detail belongs in Ch 2 (§2.5 or a new §2.x on the CS problem), not in Ch 1 background.
  - Fix: Replace in Ch 1 with a single bullet "What is code-switching and why is it common in South-East Asia?" Move the typology to Ch 2.

- [§1.1 "What are the Challenges of Code-switching ASR"] NON-QUESTION (MUST-FIX): the two sub-items "Lack of Data" and "Language Confusion"
  - Comment: These are labels, not questions.
  - Fix: "Why is CS ASR data scarce and expensive to collect?" and "What is language confusion in CS ASR and why does it emerge from mixed-language acoustics?"

- [§1.1 "Different types of Code-switching"] NON-QUESTION (MUST-FIX): phrased as a statement.
  - Fix: "What are the main types of code-switching (inter-sentential, intra-sentential, tag-switching)?" — and then move to Ch 2 per the scope note above.

**§1.2 Contribution [1 p]**

- [§1.2 bullet 1] ROLE-UNCLEAR (SHOULD-FIX): "How is this thesis solving challenges of Code-switching ASR"
  - Comment: Missing `?`. Also too open — a contribution list typically names each contribution chapter.
  - Fix: Break into one bullet per contribution chapter: "What augmentation method does Ch 3 propose to address CS data scarcity?" "What continual-learning method does Ch 4 propose to address catastrophic forgetting?" (etc., once Ch 4 / Ch 5 are defined). Do not cite numerical results here — Ch 1 is over-specific only when WER / EER / parameter counts appear.

- MISSING-HISTORY (SHOULD-FIX) for Ch 1 as a whole: no bullet asks about the history / progression of CS ASR. Ch 1 needs one sentence on "how long has this problem been, how is it today".

### Chapter 2 — Literature Survey [25 p]

General: Ch 2 has no chapter abstract, no explicit mapping to Ch 3 (or to the future Ch 4 / Ch 5). See Structural issue 3. Every subsection below needs a closing gap paragraph — see Structural issue 4.

**§2.1 How does ASR model work? [2 p]**

- [§2.1] MISSING-HISTORY (SHOULD-FIX): only one bullet, and it asks *how it works*.
  - Fix: Add "How has ASR architecture evolved from HMM-GMM → hybrid DNN-HMM → E2E (CTC, RNN-T, attention)?" as the first bullet, then keep the mechanics question.

- [§2.1 heading] Number or re-bullet consistently (see Structural issue 5).

**§2.2 What are Speech Foundation models? [5 p]**

- [§2.2 architecture sub-bullets] NON-QUESTION (MUST-FIX): "Architecture", "Encoder-Decoder (Whisper)", "CTC Based (XLSR-Wav2Vec2)", "Encoder–LM Decoder (QwenAudio / MERalion)".
  - Comment: Labels of families, not questions.
  - Fix: A single bullet "What are the three dominant SFM architectures (encoder-decoder, CTC, encoder+LM) and what trade-offs do they present for CS ASR?" with the three systems as exemplars.

- [§2.2 history bullet] Good — keep. This is the one place where history is asked well.

- [§2.2 catastrophic forgetting] Good framing as a *why* question. If Ch 4 becomes a continual-learning contribution (see Structural issue 2), this bullet is the natural hand-off to it; add a closing gap paragraph here that names Ch 4.

**§2.3 How to evaluate ASR systems on code-switching? [3 p]**

- [§2.3 bullet 2] NON-QUESTION + VERBOSE-Q (MUST-FIX): "What is Transliteration Text Normalisation pros and cons"
  - Comment: Missing `?`, and runs two questions together (what it is; its pros and cons).
  - Fix: Split into "What is transliteration-based text normalisation for CS evaluation?" and "What are its strengths and limitations?"

- [§2.3 bullet 3] VERBOSE-Q (SHOULD-FIX): "Why Transliteration might be difficult (for example polis and police Should we punish a model if it has the same meaning but different spelling?)"
  - Comment: Two-clause question inside a parenthetical.
  - Fix: "Why is transliteration ambiguous when cognates (e.g., *polis* vs *police*) share meaning but differ in spelling?"

- [§2.3] MISSING-HISTORY (SHOULD-FIX): no bullet on how CS evaluation metrics evolved (WER → MER → WIL). Add one.

**§2.4 What other existing SOTA methods for Code-switching ASR? [2 p]**

- [§2.4 only bullet] ROLE-UNCLEAR (MUST-FIX): the bullet is a parenthetical citation, not a question.
  - Comment: "(Prof Lee Hung-Yi's Bi-Encoder Transformer Network…)" names a method but does not ask about it.
  - Fix: "What is the bi-encoder mixture-of-experts approach of Lu et al. (2020), and what does it illustrate about architectural specialisation for CS?" Add 2–3 more SOTA method questions (e.g. language-aware training, LID-conditioned decoding) — a 2-page SOTA section with one bullet is too thin.

**§2.5 What Code-switching data are there? [4 p]**

- [§2.5 heading bullet] Good framing. Add sub-bullets:
  - "How have CS corpora evolved from SEAME (2010) to ASRU (2019) to ASCEND (2022) to IMDA?" (history)
  - "What language pairs, domains, and annotation conventions do these corpora span?" (what)
  - "Which of these corpora does this thesis evaluate on, and why?" (positions Ch 3 and future contributions)
  - Closing gap paragraph: name the data-scarcity gap that motivates Ch 3.

**§2.6 Are there any Data-Augmentation or Data synthesis Techniques? [8 p]**

- [§2.6 sub-bullets "Text Synthesis", "Audio Slicing", "TTS"] NON-QUESTION (MUST-FIX): three topic labels.
  - Fix: "What are the current approaches to CS text synthesis, and what linguistic constraints (e.g. equivalence-constraint LLMs) do they enforce?" "How does audio splicing (Speech Collage) work, and what artefacts does it introduce?" "How do TTS-based augmentation methods differ from splicing, and what quality/controllability trade-offs do they make?"

- [§2.6 bullet "Which scenarios are they good at and bad at?"] VERBOSE-Q (MINOR): "good at and bad at" is informal and bundles two questions.
  - Fix: "In which CS scenarios do splicing, TTS, and text-synthesis augmentation succeed or fail?"

- [§2.6] Length concern (see Structural issue 14): 8 p for an augmentation review when Ch 3 is itself an augmentation chapter risks DUPLICATE-LIT. Trim to ~5 p; keep §2.6 focused on *families* of methods and move deep method comparison into Ch 3.

- Closing gap paragraph: name the specific gap (e.g. "existing TTS augmentation lacks speaker/prosody control for spontaneous CS") that motivates Ch 3. MUST-FIX per Structural issue 4.

**§2.7 Baseline for current speech foundation models on SEAME [1 p]**

- [§2.7 heading] ROLE-UNCLEAR (MINOR): the header is a statement, not a question. Also add at least 2 bullets: "What is the current zero-shot and full-finetuning WER/MER of Whisper / XLS-R / Qwen-Audio on SEAME?" and "What do these baselines reveal about the headroom for the proposed augmentation method?"

- BENCH-INCONSISTENT (SHOULD-FIX) — see Structural issue 12. §2.5 names four corpora; §2.7 only baselines SEAME; Ch 3 Results has no bullets. Declare here which baselines Ch 3 will actually compare against.

**Ch 2 MISSING-SUMMARY (MUST-FIX):** Ch 2 has no §2.8 Summary with a handoff bullet. Add "What is the key gap in CS ASR (data scarcity via augmentation / catastrophic forgetting / language confusion) that each contribution chapter addresses?" as the final Ch 2 bullet.

### Chapter 3 — CS speech augmentation via VC and TTS [20 p]

**§3.1 Introduction [4 p]**

- [§3.1 bullet "Motivation (What are the issues with lack of data)"] VERBOSE-Q + NON-QUESTION (MUST-FIX): missing `?`, and the parenthetical is the actual question.
  - Fix: "Why is data scarcity the dominant bottleneck for CS ASR, and why does it persist despite existing corpora?"

- [§3.1 bullet "What are the current issues of audio splicing"] Add `?` and split if splicing's artefacts vs. its coverage limits are both intended: NON-QUESTION (MUST-FIX).

- [§3.1 bullet "Current improvements to TTS systems"] NON-QUESTION (MUST-FIX).
  - Fix: "How have TTS systems improved in the last three years, and which of those improvements are relevant to CS synthesis?"

- [§3.1] DUPLICATE-LIT risk (SHOULD-FIX): if "current issues of audio splicing" and "current improvements to TTS systems" are literature-reviewed here, Ch 3.1 is re-doing §2.6. Keep §3.1 to motivation + the specific positioning of *this* chapter's method against Ch 2; cross-reference Ch 2 rather than re-reviewing.

**§3.2 CS-TTS Module [6 p]**

- [§3.2 bullets "Introducing Cosyvoice", "Components of Cosyvoice", "Finetuning Cosyvoice to generate synthetic data", "Existing Problems with TTS Systems and Code-switching"] NON-QUESTION (MUST-FIX) for all four.
  - Fix:
    - "What is CosyVoice, and why is it a suitable backbone for CS-TTS?"
    - "What are the components of CosyVoice (text encoder, semantic token predictor, flow-matching acoustic model, vocoder)?"
    - "How is CosyVoice fine-tuned to generate synthetic CS audio, and on what data?"
    - "What problems does CosyVoice (and TTS systems in general) encounter when generating CS speech, especially at switch points?"

- [§3.2] Consider adding a voice-conversion (VC) sub-question. The chapter title says "augmentation via voice conversion and TTS", but the §3.2 bullets cover only TTS. Either add "How does voice conversion complement TTS in the augmentation pipeline?" or retitle Ch 3 to remove the VC promise.

**§3.3 Training Pipeline architecture [5 p]**

- [§3.3] MUST-FIX: **no bullets at all**. A 5-page section with no questions has no plan. Add at least 4–5:
  - "What is the end-to-end pipeline from monolingual seed data to synthetic CS audio to fine-tuned ASR?"
  - "What are the controls on switch-point density, language ratio, and speaker identity?"
  - "How is the fine-tuning objective configured to avoid catastrophic forgetting?"
  - "What is the computational cost per hour of synthetic audio?"

**§3.3 Results [4 p]** *(the document lists this as a bullet under §3.3 without its own number — see Structural issue 5)*

- [Results] MUST-FIX: no bullets. Add:
  - "What is the zero-shot and fine-tuned WER/MER on SEAME (and any additional test sets declared in §2.7)?"
  - "How does the proposed augmentation compare against Speech Collage, TTS baselines, and no-augmentation baselines?"
  - "What ablations isolate the contribution of CosyVoice fine-tuning vs. switch-point control?"
  - "Which CS patterns (intra-sentential, tag-switching) see the largest improvement, and why?"

**§3.4 Conclusion [1 p]**

- MISSING-SUMMARY (MUST-FIX): no bullets. Add a final bullet naming the limitation that motivates the next chapter — e.g. "What is the key residual limitation of synthetic-data augmentation (e.g., catastrophic forgetting on real CS, or language confusion in decoding) that motivates Ch 4?" Once Ch 4 exists (Structural issue 2) this bullet is the handoff.

### Chapter 4 — Conclusion and Future Work [8 p]

*(Note: given Structural issue 2, some of what is currently "future work" should be promoted to Ch 4 and Ch 5 as proper contribution chapters, and this chapter renumbered.)*

**§4.1 Limitations [2 p]** *(unnumbered in the doc — see Structural issue 5)*

- [§4.1 only bullet "What are the current limitations of current implemented methods"] VERBOSE-Q (MINOR): "current… current" repeats. Missing `?`. Split by contribution chapter.
  - Fix: "What are the limitations of the proposed CS augmentation method (Ch 3)?" And once Ch 4 / Ch 5 exist, add one limitation question per chapter.

**§4.2 Future improvements or works [6 p]**

- [§4.2 three bullets] NON-QUESTION (MUST-FIX): all three are parenthetical statements.
  - Fix:
    - "How can the data bottleneck be further addressed through improved TTS, stronger data pipelines, or LLM-driven CS text generation?"
    - "How can continual-learning techniques prevent catastrophic forgetting when adapting a speech foundation model to CS?"
    - "How can an IPA-based phonetic ASR front-end mitigate language confusion between Mandarin and English acoustics?"
  - Comment: These three directions are substantial — the continual-learning and IPA ideas read as whole contribution chapters rather than paragraphs of future work. Revisit Structural issue 2 with this in mind.

---

## Figure Suggestions

These are constructive proposals, not required fixes. Pick the ones that help your narrative.

- **[§1.1] Figure suggestion: overview of the three CS ASR challenges (data scarcity, language confusion, catastrophic forgetting).**
  - Why it helps: §1.1 enumerates the challenges textually; a single diagram with one column per challenge and a pointer to the contribution chapter that addresses each communicates the thesis structure faster than the prose.
  - Rough content: three-column block, each column showing the challenge, a canonical symptom (e.g. SEAME WER vs. monolingual WER for data scarcity), and an arrow to Ch 3 / Ch 4 / Ch 5.

- **[§1.2] Figure suggestion: one-page thesis organisation map.**
  - Why it helps: Ch 1.2 is the contribution section; a small diagram showing the chapter sequence and the gap each addresses gives the examiner the thesis shape in one glance.
  - Rough content: vertical timeline of Ch 2 → Ch 3 → (Ch 4) → (Ch 5) → Ch 6, with the gap name on the left of each arrow.

- **[§2.2] Figure suggestion: timeline/taxonomy of speech foundation models.**
  - Why it helps: §2.2 asks the history question well; a timeline from HMM-GMM (Hinton 2012) → wav2vec 2.0 → HuBERT → Whisper → Qwen-Audio / MERaLiON makes the progression visually obvious.
  - Rough content: horizontal timeline with rows for self-supervised vs. weakly-supervised vs. encoder+LM architectures; colour by training data scale.

- **[§2.5] Figure suggestion: CS corpus comparison table / figure.**
  - Why it helps: §2.5 lists four CS corpora (SEAME, ASRU, ASCEND, IMDA) but their differences (language pair, domain, hours, speakers) are easier to grasp in a table than in prose.
  - Rough content: table with rows per corpus and columns for year, language pair, hours, speakers, domain, license. A separate small bar chart of hours-per-corpus makes the scarcity point at a glance.

- **[§3.2] Figure suggestion: CosyVoice block diagram with the proposed CS modifications highlighted.**
  - Why it helps: §3.2 asks what CosyVoice is and what fine-tunes it for CS; a block diagram with vanilla components greyed out and the CS-adapted blocks highlighted makes the contribution visible without reading the prose.
  - Rough content: text encoder → semantic token predictor → flow-matching acoustic model → vocoder, with arrows indicating which stages are fine-tuned for CS and which are frozen.

- **[§3.3] Figure suggestion: end-to-end augmentation + ASR training pipeline.**
  - Why it helps: §3.3 currently has no bullets; a pipeline figure forces the plan to specify data flow, controls (switch-point density, language ratio), and the fine-tuning loop.
  - Rough content: data-flow diagram from monolingual corpora → CosyVoice CS-TTS → synthetic CS audio → mixed real+synthetic training set → ASR fine-tune → evaluation on SEAME/ASRU.

- **[§3.3 Results] Figure suggestion: WER/MER bar chart across augmentation methods.**
  - Why it helps: a single comparison figure (no-aug / Speech Collage / vanilla TTS / proposed) is the headline result of the chapter and usually ends up as the defence slide.
  - Rough content: grouped bar chart, x-axis = method, y-axis = MER, one group per test set.

Roughly one figure per 5 pages across a 63-page draft (scaling up if you reach the 100–115 p target): seven suggestions is the upper bound. Cut the list to whichever five anchor your narrative best.

---

## Summary Verdict

The plan is **not yet ready for Step 3** and needs another Step 2 iteration. The single biggest problem is scope: with only one contribution chapter and a 63-page total, the thesis is ~40 pages short of a PhD-scale document — the continual-learning and IPA ideas currently parked in §4.2 should be promoted to Ch 4 and Ch 5 as real contribution chapters (or a clear justification is needed if they truly are out of scope). Once the chapter set is fixed, the two next-most-pressing issues are (a) embedding research gaps at the end of each Ch 2 subsection with an explicit pointer to the contribution chapter each motivates, and (b) converting the many label-style bullets in §2.2, §2.6, §3.2, and §4.2 into questions. Page delta: +35–50 pages to reach target, most of it in the new contribution chapters and in a modest growth of Ch 2 (to ~28–30 p) to mirror them. Revise and resubmit Step 2 before moving to Step 3 figures.
