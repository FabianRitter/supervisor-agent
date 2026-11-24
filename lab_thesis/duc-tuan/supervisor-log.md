# Supervisor comments and how they were addressed: Duc-Tuan Truong

*Towards Robust and Secure Automatic Speaker Verification Against Noisy and Deepfake Speech* (ASV and speech deepfake detection), finished Nov 2026.

Sources: his `prof_comment_log.txt` (verbatim quotes), commit messages that record a request (marked "commit"), and the before → after text in those commits. The `.tex` history starts on 26 Aug 2026, so for earlier comments only the final text is shown. "–" means the outcome was not re-checked. Labels are from `.claude/skills/supervisor-feedback/SKILL.md` and, for the writing plan, `.claude/skills/list-of-questions/SKILL.md`. The 16 and 30 Mar comments were on the Step-2 writing plan ("The questions looks ok" approved it); the rest were on prose drafts.

## 16 Mar 2026: writing plan

- **"In 2.1.3 there should be a comprehensive table showing performance against corpus and this is used to compare again in ch 3"** (NO-LIT-TABLE). Added `tab:sota_vox1` to §2.1: prior noise-robust ASV methods by noise type and SNR, best result per condition in bold. Ch. 3 then compares the distilled student with the same methods under the same setting.
- **"In 2.2 as well - we are interested to hear what's done as well as performed of introduced methods on introduced corpus - like a summary and review paper"** (NO-LIT-TABLE). `tab:sdd_summarize` (method families) and `tab:sdd_sota` (results by corpus) in §2.2.
- **"So ch 2.2 and 2.1 can join because appear like three problems"** (REDUNDANT). –

## 30 Mar 2026

- **"change thesis title 'In defence' is a bit loud"** (TITLE-TONE). "In Defense of Automatic Speaker Verification (ASV) Systems Against Noisy and Deepfake Speech" → "Towards Robust and Secure Automatic Speaker Verification Against Noisy and Deepfake Speech".
- **"Your abstract is too long"** (VERBOSE). The final abstract is 458 words in four paragraphs and still carries the numbers asked for on 22 Apr.
- **"The questions looks ok"** (approval). Nothing to fix.

## 22 Apr 2026: abstract, Ch. 1, Ch. 2

- **"The abstract read better, you need numbers in the conclusion for performance"** and **"Name of corpus, etc when discussing experiment results"** (MISSING-NUMBERS). The abstract closes with corpora, magnitude and baseline for each contribution, e.g. "improves the robustness of ASV systems under noisy speech by an average of 11.58% relative EER reduction over conventional distillation methods".
- **"In ch 1, it's all words? Is there a picture to overview the problems"** (NO-CH1-FIGURE). `fig:asv-problem-timeline`: known ASV problems split into reliability (genuine speaker falsely rejected) and security (impostor falsely accepted), with the two studied problems highlighted.
- **"A picture to indicate the ASV task under the two challenges, how the two challenges come about etc"** (NO-CH1-FIGURE). `fig:asv_two_challenges`: two worked examples, a noisy test utterance causing a false reject and a cloned voice causing a false accept.
- **"A picture to describe ch 1.2"** (NO-CH1-FIGURE). No separate figure in the final Ch. 1; the timeline figure carries the research problems.
- **"In Ch 1.3, tie to your paper and also chapter id"** (LOGIC). Each contribution item ends "This contribution is presented in \cref{} and has been published as:" followed by the full reference(s), author name in bold.
- **"Ch 2.1.1, I don't see the history? Of ASV? How long has the problem been? And how is it today? A very broad overview in the beginning"** and **"The idea is to present big to small -> ... What is this problem, how long has it been, its history, progression and why still relevant today"** (NO-HISTORY). §2.1 now opens: "Early research on automatic speaker verification relied on template-matching techniques. Over the years, the field has evolved from template matching to statistical modeling and subsequently to deep learning-based speaker embedding approaches ... \fref{fig:asv_history_teaser} provides an overview of this progression" (a timeline figure), then why it is still relevant (overfitting to the training conditions). The first version was a long paragraph; it was cut once the figure carried the history (9200f1e).
- **"Figures would be nice -> words are not eliciting"**. Applied to Ch. 2 as a whole: history figures for ASV and SDD models, pipeline and deployment figures.
- **"Fig 2.3 first?"** (STRUCTURE). –
- **"Fig 2.1 is unclear. What is top vs bottom wave file, what is blue vs orange? You should spend more lines to describe the fig"** (UNDER-EXPLAINED-FIGURE). –
- **"The above is just an overview -> you need to correct based on the idea i give, the suggestions are not comprehensive"**. Each principle was applied to sibling sections: the SDD review (§2.2) also opens broad (the four spoofing attack categories, then why TTS and VC matter today) and got its own model-history figure and results table.

## 7 Sep 2026: counts across abstract and Ch. 1

- **"in the abstract -> you must clearly articulate there are 3 chapters of novelty"**, **"'To defend against deepfake speech, this thesis explores two research directions:' -> 2 directions? 3 chapters?"**, and **"in ch 1? 1.3 Contributions In this thesis, we address the two research problems discussed in Section 1.2,? but 3 points in contribution"** (COUNT-MISMATCH). Abstract before (Aug): "To defend against deepfake speech, this thesis explores two research directions: attention-based architectural design and generalization-oriented training." After (Oct): "These two challenges give rise to three research problems, which this thesis addresses through three contribution chapters: one on noise-robust ASV and two on speech deepfake detection." Ch. 1 now says "three research problems" and lists three contributions.
- **"is this clear in abstract and ch 1? and maybe the 2 approaches must collapse to 1 chapter?"** (SCOPE). Kept two SDD chapters and named the split everywhere: Ch. 4 is the architecture level, Ch. 5 the training level.
- **"Draw a fig - an overview time line showing the research from SV to Deepfake in ch 1 or 2"** (NO-CH1-FIGURE). `fig:asv-problem-timeline` in Ch. 1.

## 16 Oct 2026

- **"Some parts are too verbose and still sounds like AI (ch 1)"** (VERBOSE, AI-TELL). Ch. 1 first (7af31a7, 98df3ed), then the same pass on every chapter (50fcf82 "based on prof chng first review", then one "remove verbose", one "important information first" and one "AI writing issues" commit per chapter). The fixes were mostly deletions:
  - Restating or announcing sentences deleted: "Each research problem is addressed by one contribution chapter, as discussed below." / "These two problems are also presented in the order in which they emerged in the field, ..."
  - Trailing benefit clauses deleted: "... fine-grained frame modeling, thereby improving the detector's ability to focus on localized and subtle spoofing cues." → "... fine-grained frame modeling."
  - Padded verb phrases shortened: "can be broadly categorized into" → "fall into"; "One of the properties of speech is that it depends on" → "It also carries"; "have become vital to modern ASV systems and have significantly improved performance compared with" → "have become the dominant approach in modern ASV systems, substantially outperforming".
  - Claim first, reference last: "\sref{sec:litreview_intro_asv} showed that ..." → "Adopting large SSL models as acoustic front-ends ... is one direction for improving the robustness of modern ASV systems, as reviewed in \sref{sec:litreview_intro_asv}."
  - Re-expanded acronyms dropped: "Convolutional Neural Networks (CNNs)" → "CNNs" after first definition; "the false accept rate (FAR)" → "FAR" (75cecba).
  - Importance re-assertions deleted: "..., as addressing this issue is crucial for the practical deployment of ASV systems in real-world scenarios." → "." (7af31a7); "speech, with an emphasis on SDD due to its broader security and societal impact." → "speech." (98df3ed).
  - Benefit sentences after a reviewed method deleted (50fcf82): "By learning the distributions of these factors, the model effectively isolates the speaker-specific information required for accurate verification."; "This enhances the generator's ability to generate high-quality cleaned speech."
  - Result re-interpretations deleted: "Since the VoxCeleb1 test trials are recorded in the wild, these results reflect how well each model verifies speakers under real-world noisy conditions." (ee5ae90); "These findings confirm that the enhancement step is beneficial for refining the voted attention map." (e9c1d2f).
  - Method recap in the results deleted (e9c1d2f): "TCM therefore does not change the shape of the input and output token sequences of each Conformer block."
  - Preambles restating known facts cut: "Given that the self-attention of each head is independently computed along the temporal axis of the input sequence, if" → "If" (e9c1d2f); "Building on the front-end representations described above, the" → "The" (2749bb9); "which, due to the normalized output distribution," → "which" (ee5ae90).
  - Repeated pointers deleted (b66df14): "As discussed in Section \sref{sec:litreview_intro_asv},"; "..., both addressed within Chapter~\ref{ch:chapter4}. The first aspect is that" → "... . First,".
  - Nominalizations and hedges: "suffer performance degradation" → "degrade", "aims to develop" → "develops" (cdc92f3); "provides a promising means of addressing" → "can address" (b66df14); "leads to the suppression of $\mathcal{L}_{\text{NSKD}}$. This could potentially hinder" → "suppresses $\mathcal{L}_{\text{NSKD}}$ and hinders" (ee5ae90); "demonstrate promising performance" → "perform well", "findings underscore the importance of leveraging" → "results indicate that" (61fcdd9).
  - Short references: "The TCM module architecture" → "It" (61fcdd9); "the Classification Token Enrichment component of the proposed TCM module." → "this component." (e9c1d2f); "SDD in this thesis." → "SDD.", "In recent years, transformer-based" → "Transformer-based" (cdc92f3).

## Late Oct to Nov 2026 (commit messages)

- **Minor writing issues in §2.1** (5932045). A figure pointer that the sentence did not need was cut ("..., as illustrated in \fref{fig:asv_stage_diagram}." → "."); "this" → "the" where the referent was not the previous sentence.
- **More corpus information in §2.1** (43fca4c). New table `tab:itw_asv` summarizing "in the wild" ASV corpora (SITW onward), with one sentence defining "in the wild" (speech from real-world media rather than controlled recording).
- **Mention replay and impersonation attacks in the SDD dataset review** (aa106da). Addressed by stating the scope instead of reviewing them: "this thesis focuses on deepfake speech generated by text-to-speech (TTS) and voice conversion (VC) systems. Accordingly, this section reviews only the corpora covering these two attack types, while excluding replay and impersonation". A paragraph on how utterances are labelled was added.
- **Add Diff-SV as a recent ASV method** (229d003). Added to the §2.1 text and `tab:sota_vox1`. It became the strongest baseline, so the Ch. 3 headline changed from "34.54% over ExU-Net" to "23.59% relative to Diff-SV" in Ch. 3, Ch. 6 and the summary (eec5a39). A test-time adaptation example (NoiseLoRA-SV) was added at the same time (52e0b0a).
- **"Restructure chapter 3/4/5 intro and motivation and conclusion ... to follow John style as the current intro is too dense with information"** (DENSE-OPENING; fa596cb, 302ddde, 7850b77).
  - Before: a `\section{Introduction}` of six paragraphs (thesis threats, SSL front-ends with EERs, parameter and FLOP counts, the KD types, the non-target-speaker hypothesis, the method steps and all results).
  - After: no Introduction heading. One paragraph: "This chapter addresses the first of the two challenges to ASV systems studied in this thesis: noisy speech. Recent state-of-the-art ASV systems achieve robustness to noise by leveraging large SSL models ... However, ... The approach taken in this chapter is motivated by a limitation of conventional label-level KD ... this chapter adapts decoupled knowledge distillation (DKD) to ASV ...\footnote{The work in this chapter has been published as \cite{enskd}.} Averaged over ..., the proposed method reduces the EER by 11.58% relative to ..." Then "The remainder of this chapter is organized as follows." with one sentence per section.
  - The removed background became a new `\section{Motivation}` ("This section discusses the motivation for distilling a large SSL-based ASV system into a lightweight one, ...") with subsections for the background, the problem description and the limitations of KD for ASV.
  - Chapter summaries were rewritten to lead with the finding ("This chapter demonstrated that improving how MHSA captures spoofing artifacts can enhance ...") and end with a bridge ("However, better architectures alone do not guarantee ... \cref{ch:chapter5} therefore turns from the model architecture to the training strategy").

## Own revision passes before submission (no ES comment)

Not supervisor feedback: fixes from the author's own and Claude-assisted passes (Oct to Nov 2026). They are the real examples behind the general patterns in `.claude/skills/academic-writing/SKILL.md` §2, §3 and §5.

- **Citation fidelity**, one "fix mismatch claim & wrong format" commit per chapter (db94346, 30bd89c, 517f322, eec5a39, 82f5746, 5fc38b9, 76b3502): "Studies by \cite{lit_se_frontend_1} and \cite{intro_7} have shown" → "A survey \cite{intro_7} has shown"; one citation block for data augmentation, feature adaptation, model adaptation and speech enhancement split so each category cites only its own papers; unsupported keys removed; derived numbers recomputed ("around 8.37%" → "10.14%", "24.13%" → "24.14%"). Bibliography: wrong DOI fixed and a retracted paper removed (0798ecf), unused entries deleted (cc220c2).
- **Headline numbers** repeat in the abstract, Ch. 1, chapter opening, chapter summary and Ch. 6. Re-running VoxCeleb1 (384c67c) changed 13.67% to 11.58% in all five; adding Diff-SV changed "34.54% over ExU-Net" to "23.59% relative to Diff-SV".
- **Terminology and macros**, all occurrences at once (ce3f7c6, e77ab64, 2749bb9): "close-domain" → "near-domain", "OC-Softmax" → "OCL", "pretrained" → "pre-trained", `Figure~\ref{}` → `\fref{}` (the thesis class `Thesis.cls` defines `\cref`, `\sref`, `\fref`, `\tref`, `\eref`, so `cleveref` must not be loaded), head index `$W_i^Q$` → `$W_h^Q$`.
- **Attribution of an adapted method** (c4d61fc): "this thesis proposes a knowledge distillation method for robust speaker verification that explicitly emphasizes ..." → "this thesis adapts decoupled knowledge distillation \cite{dkd} to robust speaker verification, with an emphasis on ...".
- **Quantify instead of intensify** (308556e): "maintaining a substantially smaller model size" → "using at least 97.73% fewer parameters".
- **Concede in the same sentence** (kept from the QAMO paper): "QAMO lowers the EER ... on 21LA and 21DF, although OCL remains slightly better on ITW and FoR."
- **Plain verbs** (2749bb9): "The strong performance of SSL models can be attributed in part to their pretraining" → "SSL models perform well because they are pre-trained".
- **Meta-list before results deleted** (384c67c): "Three points follow from the table. First, on clean speech our CAM++ student ..." → the results stated directly.
- **Impersonal thesis register** (308556e, 58006c9): "our" → "the proposed"; "We hypothesize" → "This chapter hypothesizes"; "We define" → "Let $p_{\bar{\tau}}$ denote". The final thesis has "we" 11 times against "this chapter" 74 and "the proposed" 68.

## Lessons for the next student

- ES checks counts (challenges, problems, chapters) across abstract and Ch. 1. Fix the count in every place at once.
- Numbers and brevity are asked for together; cut padding to make room.
- A chapter opening is an abstract of the chapter; background goes to a Motivation section.
- A request to cover more literature can be met by stating the scope explicitly when the topic is outside the thesis.
- Adding a newer baseline can change the headline numbers; re-check all five places they appear.
