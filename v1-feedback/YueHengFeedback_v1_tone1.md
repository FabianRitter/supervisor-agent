  ---
  Structural Issues

  1. [MUST-FIX] MAPPING: No chapter abstract and no explicit statement anywhere of which Ch 2 subsection motivates Ch 3. Every lit-review subsection must name the contribution chapter it supports, or the Ch 2 opening must state the mapping.
  2. [MUST-FIX] GAP-PLACEMENT: No research gaps are stated anywhere — neither embedded at the end of each Ch 2 subsection, nor in a closing section. §1.1 has no "Research Gaps" bullet group. Add a gap paragraph at the end of §2.5 (data augmentation) pointing to Ch 3.
  3. [MUST-FIX] MISSING-HISTORY: §1.1 Background asks what ASR / low-resource / code-switching are, but never asks how long has code-switching ASR been studied, how has it progressed, why still relevant today. §2.2 has SFM history; §2.1 ASR, §2.3 evaluation, §2.4 SOTA methods do not.
  4. [MUST-FIX] SIGNPOST-OPENER (absence): None of Ch 1, Ch 2, Ch 3, Ch 4 has a chapter abstract. Each chapter should open with a 3–4 paragraph abstract stating problem → what lit establishes → gap → how this chapter addresses it. Currently the reader drops straight into bullet questions.
  5. [MUST-FIX] NUMBERING inconsistent: Sections are partly numbered (1.1, 2.2, 2.4, 3.3, 3.4, 4.2) and partly unnumbered (every section between them). Either fully number or fully unnumber.
  6. [SHOULD-FIX] BALANCE (thesis vs QE):
    - If this is a thesis: 61 pages is well below NTU's ~100–115 p target, and a thesis needs ≥3 contribution chapters, not 1. Grow Ch 3 and add a Ch 4 and Ch 5 contribution.
    - If this is a QE: 61 pages and 1 contribution is acceptable, but Ch 2 (25 p) is too long relative to Ch 3 (20 p) — the lit review should not dominate a QE. Consider Ch 2 → 18–20 p, Ch 3 → 24–26 p.
  7. [SHOULD-FIX] UNBALANCED-CONTRIB inside Ch 3: Ch 3 carries only five subsections and "Results [4 Page]" is one empty bullet. At Step 2, Results must already list the specific research questions the experiments answer (baseline comparison, ablation, analysis). As it stands, 4 pages of results are unplanned.
  8. [SHOULD-FIX] BENCH-INCONSISTENT: §2.6 introduces a SEAME baseline and §2.5 lists SEAME/ACCENT/ASRU/IMDA as datasets, but Ch 3 does not specify which of these are used in the experiments. Name them explicitly in §3.3 or §3.5.
  9. [SHOULD-FIX] NO-FIGURE-CUE (document-wide): Zero figure placeholders. A thesis on speech-foundation-model adaptation + TTS splicing needs at least: a Ch 1 figure overviewing the code-switching ASR problem, a Ch 2 figure of ASR architectures, a Ch 3 figure of the CS-TTS training pipeline, and a Ch 3 results figure. Figures would be nice — words are not
  eliciting.
  10. [SHOULD-FIX] MISSING-SUMMARY: Ch 1 and Ch 2 have no summary bullet that hands off to the next chapter. Ch 3 declares "3.4 Conclusion [1 Page]" but lists no question underneath it. Every contribution chapter ends with a summary bullet naming what the next chapter picks up.
  11. [MINOR] FLAT-LIST: Ch 2 has seven subsections (ASR, SFMs, Evaluation, SOTA, Datasets, Data-Aug, Baseline). Consider grouping {Datasets, Baseline} and {Data-Aug, SOTA methods} into two top-level themes.
  12. [MINOR] Page math: Section totals sum cleanly (Ch 1 = 6, Ch 2 = 25, Ch 3 = 20, Ch 4 = 8, plus 1 + 1 front matter = 61). ✓

  ---
  Section-by-Section

  Chapter 1: Introduction [6 pages]

  [§1.1 first four bullets] MISSING-HISTORY (MUST-FIX): "What is Speech Recognition? / applications / low-resource / code-switching"
  → All four are what questions. No bullet asks how long code-switching ASR has been studied, how it has progressed, or why it is still an open problem in 2026.
  → Fix: insert between bullets 1 and 2: "How has ASR progressed from HMM-GMM to end-to-end models, and why has code-switching remained unsolved?"

  [§1.1 bullet "Different types of Code-switching"] NON-QUESTION (MUST-FIX):
  → Fragment.
  → Fix: "What are the main types of code-switching (intra-sentential, inter-sentential, tag-switching)?"

  [§1.1 bullets "Lack of Data" / "Language Confusion"] NON-QUESTION (MUST-FIX):
  → Fragments. Appear to be sub-points under "Challenges of Code-switching ASR" but without the question form.
  → Fix: "Why is data scarcity a fundamental challenge for code-switching ASR?" and "What is language confusion and why does it degrade ASR performance on code-switched speech?"

  [§1.1 "Contribution" heading] STRUCTURE (MUST-FIX):
  → "Contribution" sits as a top-level bullet inside §1.1 Background. Should be §1.2 Contributions.
  → Fix: promote to §1.2. Also add §1.3 Thesis Organisation (~0.5 page) summarising how Ch 2–4 are structured.

  [§1.1 Contribution single bullet] VERBOSE-Q + ROLE-UNCLEAR (SHOULD-FIX):
  "How is this thesis solving challenges of Code-switching ASR"
  → Single catch-all bullet for an entire 1-page contributions section. Split into one bullet per contribution.
  → Fix: one bullet per contribution, e.g. "What is the proposed CS-TTS data augmentation pipeline and how does it address the lack-of-data challenge?" If there is only one contribution (Ch 3), state it explicitly and acknowledge Ch 4 as future-work-only.

  Chapter 2: Literature Survey [25 pages]

  [§2.1 "How does ASR model work?"] PYRAMID (SHOULD-FIX):
  → First bullet jumps to mechanism. A 2-page opener should ask broader: "What is the ASR task and how has it evolved from HMM-GMM to end-to-end neural systems?"

  [§2.2 history bullet] — good. ✓ This is the only section with history. Use it as the template for the others.

  [§2.2 methodology sub-bullets "Architecture / Encoder-Decoder (Whisper) / CTC Based (XLSR-Wav2Vec2) / Encoder – LM Decoder (QwenAudio / MERalion)"] NON-QUESTION (MUST-FIX):
  → Fragments disguised as a taxonomy.
  → Fix: wrap under one question "What are the three dominant architectural paradigms for speech foundation models (encoder-decoder, CTC-based, encoder + LM decoder), and what examples represent each?" Keep the three model names as prose inside the answer at Step 5.

  [§2.3 "What is Transliteration Text Normalisation pros and cons"] VERBOSE-Q + PUNCTUATION (SHOULD-FIX):
  → Double space, no question mark, mixes two questions.
  → Fix: split into "What is transliteration-based text normalisation?" and "What are its advantages and limitations for code-switching ASR evaluation?"

  [§2.3 "Why Transliteration might be difficult (for example polis and police Should we punish a model if it has the same meaning but different spelling?)"] VERBOSE-Q (MUST-FIX):
  → Parenthetical embeds a second question.
  → Fix: split into "Why is transliteration-based scoring difficult for phonetically close but orthographically distinct words (e.g. polis vs police)?" and "Should an evaluation penalise a homophonic variant with the same meaning?"

  [§2.4 "(Prof Lee Hung-Yi's Bi-Encoder Transformer Network for Mandarin-English Code-Switching Speech Recognition Using Mixture of Experts)"] NON-QUESTION + SCOPE (MUST-FIX):
  → This is a paper title in parentheses, not a question. §2.4 is labelled "What other existing SOTA methods for Code-switching ASR?" but names only one paper.
  → Fix: convert into questions per method family: "What are the dominant SOTA approaches for code-switching ASR (bi-encoder MoE, unified multilingual SFMs, hybrid LID-conditioned models)?" with the Lu et al. paper cited under the bi-encoder sub-bullet.

  [§2.4 trailing §2.5/§2.6-adjacent bullets] — §2.5 and §2.6 are unnumbered in the source, which blurs the chapter structure. Promote them to explicit numbered sections.

  [§2.5 "Text Synthesis / Audio Slicing (Audio College) / TTS"] NON-QUESTION (MUST-FIX):
  → Three fragments, and "Audio College" looks like a typo for "Audio Collage" / "Speech Collage" (the cited Hussein paper).
  → Fix: "What are the three dominant data-synthesis families (text-side synthesis, audio-splicing / Speech Collage, code-switching TTS), and which scenarios does each perform well or poorly in?"

  [§2.5 "Which scenarios are they good at and bad at?"] — acceptable, but pair it explicitly with the taxonomy question above.

  [§2.6 single bullet] UNBALANCED-CONTRIB (SHOULD-FIX):
  → A 1-page baseline subsection with one question. Needs at least: "What is the zero-shot SEAME performance of current SFMs (Whisper, XLS-R, QwenAudio)?" "What is their full-finetuning ceiling?" "What is the gap you aim to close in Ch 3?" — the last is also the handoff bullet for Ch 3.

  [End of Ch 2] MISSING-SUMMARY (SHOULD-FIX):
  → No summary bullet. Add: "What are the two unaddressed gaps in code-switching ASR research (data scarcity, catastrophic forgetting) and how does Ch 3 address the first?"

  Chapter 3: CS augmentation via VC and TTS [20 pages]

  [§3.1 Motivation bullets "Motivation (What are the issues with lack of data)" / "current issues of audio splicing" / "Current improvements to TTS systems"] NON-QUESTION (MUST-FIX):
  → All three fragments.
  → Fix: "What are the practical consequences of data scarcity for code-switching ASR?" / "What limitations of current audio-splicing methods motivate a TTS-based approach?" / "What recent improvements in multilingual TTS make CS-TTS feasible?"

  [§3.1 Motivation] DUPLICATE-LIT (SHOULD-FIX):
  → The motivation bullets restate what §2.5 already covers (issues with splicing, TTS progress). Either cut and cross-reference §2.5, or reduce to one pointer: "Following the gap stated in §2.5, what specifically are the remaining limitations of splicing and TTS for code-switching data synthesis?"

  [§3.2 CS-TTS Module: "Introducing Cosyvoice / Components / Finetuning Cosyvoice / Existing Problems with TTS Systems and Code-switching"] NON-QUESTION (MUST-FIX):
  → Four fragments describing the method.
  → Fix:
  - "What is Cosyvoice and why is it a suitable base for CS-TTS?"
  - "What are the key components of Cosyvoice (tokeniser, flow-matching, vocoder) that matter for code-switching generation?"
  - "How is Cosyvoice fine-tuned on code-switching data to produce synthetic code-switched speech?"
  - "What known failure modes of TTS systems persist under code-switching (pronunciation drift, speaker leakage, unnatural prosody at switch boundaries)?"

  [§3.3 Training Pipeline architecture] MISSING questions (MUST-FIX):
  → Five pages declared but no bullets beneath the heading.
  → Fix: add at least three bullets: "How is the synthetic CS-TTS data combined with real data (mixing ratio, curriculum)?" / "What speech foundation model is fine-tuned and how (LoRA, full finetuning, soft prompt)?" / "How is catastrophic forgetting controlled during training?"

  [§3.4 Results bullet "Results [4 Page]"] MISSING questions (MUST-FIX):
  → 4 pages of results with zero questions planned.
  → Fix: minimum four questions — "How does the CS-TTS-augmented model compare to zero-shot and full-finetuning baselines on SEAME?" / "What is the effect of synthetic-to-real data ratio on MER?" / "Does the approach transfer to ASCEND/ASRU/IMDA, or is SEAME-specific?" / "What do error analyses reveal about language-confusion reduction?"

  [§3.4 Conclusion] MISSING-SUMMARY (MUST-FIX):
  → 1 page declared but no bullet. Add one summary question handing off to Ch 4: "What are the residual limitations of the CS-TTS approach that Ch 4 will address as future work?"

  Chapter 4: Conclusion and Future Work [8 pages]

  [§4.1 "What are the current limitations of current implemented methods"] PUNCTUATION (MINOR):
  → Missing ? and "of current implemented methods" is verbose.
  → Fix: "What are the main limitations of the proposed methods?"

  [§4.2 three bullets starting "Addressing the data issue / Continual Learning / Language Confusion"] NON-QUESTION (MUST-FIX):
  → All three are statements of intent, not questions.
  → Fix:
  - "How can the data bottleneck be further addressed (stronger TTS, better CS-text generation, multilingual pre-training)?"
  - "How can continual-learning techniques (EWC, LoRA adapters, replay) be applied to prevent catastrophic forgetting during code-switching fine-tuning?"
  - "Can IPA-based phonetic representations reduce language confusion in a future system?"

  [§4] MISSING contribution-recap question (SHOULD-FIX):
  → A conclusion chapter should open with "What are the main contributions of this thesis and how did each address the gaps stated in §2?". Currently absent.

  ---
  Summary Verdict

  The plan is at roughly 60 % of a first-round Step-2 artefact. Page math balances cleanly and the overall chapter arc (problem → lit review → single contribution → future work) is coherent for a QE proposal; for a PhD thesis it is too thin and needs a second and third contribution chapter before Ch 4. The single biggest problem is structural: no chapter
  abstracts, no explicit literature-to-contribution mapping, and no research gaps stated anywhere — resolve these three before anything else, because they block the whole Ch 2 → Ch 3 narrative. The second-biggest problem is that roughly 30 bullets across the plan are statements, not questions — Step 2 is written in question form, and the fragments hide
  unanswered scope (especially in §3.2, §3.3, §3.4). Add figure placeholders in Ch 1.1, §2.2 architecture, §3.2 CS-TTS module, and §3.4 results. Not ready for Step 5. One more Step-2 iteration addressing items 1–5 of the Structural Issues should be enough before moving on.