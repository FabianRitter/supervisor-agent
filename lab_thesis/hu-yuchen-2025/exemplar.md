# Hu Yuchen (2025): exemplar

Noise-robust end-to-end ASR thesis, NTU, supervisor Chng Eng Siong. The PDF is not in this repository; ask the lab for a copy. Most recent lab thesis: use it for chapter architecture, the Ch. 1 overview figure, the literature-review comparison tables, and the "extension" pattern. Its sentences contain typos and paper leftovers ("In this paper,", "to the best of our knowledge", "Delving into"); copy the structure, not the wording.

## Skeleton (176 pp.)

```
Front matter   Acknowledgements · Abstract · Symbols and Acronyms · list of
               which chapter is published as which paper(s)
1 Introduction 1.1 Motivation and Challenges · 1.2 Contributions · 1.3 Outline
2 Literature   chapter abstract + "Chapter 2 is organized as follows" ·
  Review       2.1 ASR Overview (Background, Recent Advances + timeline fig) ·
               2.2 Challenges Affecting Robustness · 2.3 Noise-robust ASR
               (Background, Recent Advances, Latest Trends, Experimental
               Comparison of Existing Methods) · 2.4 Chapter Summary
3,4,5 Contrib. opening (link to previous chapter + abstract + footnote) ·
               X.1 baseline or first method · X.2 second method, each with
               Introduction / System Architecture / Training Strategy /
               Experimental Setup / Results and Analysis / Summary ·
               X.n Extension to Large Model Backbones · Chapter Summary
6 Conclusion   6.1 Conclusion (chapter by chapter) · 6.2 Future Work (subsections)
```

## Patterns worth reusing

**Ch. 1 overview figure that maps the problem to the chapters.** Fig. 1.1 draws the ASR pipeline as three stages and labels each stage with "Chapter 3: Front-end SE denoising", "Chapter 4: Robust representation learning", "Chapter 5: ASR post-processing", listing prior methods and "(ours)". The text then gives one paragraph per stage, each ending "In Chapter 3, we will propose ... to mitigate ...". It also states what is out of scope: "The other robust ASR approaches, for example ... data augmentation, are investigated only in the literature review ... without empirical studies."

**Contribution bullet keyed by chapter:** "Chapter 3: We propose two methods to progressively mitigate ... First, we introduce ... Extending on IFF-Net, we further propose ... Experimental results demonstrate ..." (Hu gives no numbers here; a Chng student today must add them.)

**Literature-review chapter abstract:** "This chapter reviews key advancements and limitations in ..., providing relevant background and motivating the proposed contributions of this thesis. The chapter first traces ... Despite significant progress, ... To overcome these challenges, this thesis focuses on ... Our experiments reveal the trade-offs between ..."

**History with a staged timeline figure:** Fig. 2.1 "Development of ASR research during the past decades": Statistics era (1980s to 2000s, HMM-GMM), Deep learning era (2006 to 2020, CTC, RNN-T, Transformer), Large data and model era (2020 to now, Wav2vec2, Whisper, Qwen2-audio), with one paragraph per era.

**Experimental comparison of existing methods (§2.3.4):** one table per benchmark (CHiME-4, LibriSpeech-FreeSound, RATS); rows grouped by approach category, columns for training data and LM; the author's own methods in bold; rows the author re-ran marked "*". The prose walks the table category by category.

**Contribution-chapter opening:** "The previous chapter reviews three mainstream approaches of robust ASR, and this chapter[footnote: The work in this chapter has been published in [122, 143].] focuses on the first approach ... In particular, it proposes two novel methods to alleviate ... This chapter first introduces ... Then, it proposes ... Extending on IFF-Net, it further proposes ... Experimental results demonstrate ..." then "Chapter 3 is organized as follows. Sec. 3.1 reviews ... Sec. 3.2 introduces ... Sec. 3.5 summarizes the chapter with some key findings."

**Baseline section with explicit Limitations subsection** (§3.1.6): the baseline's weakness, stated with citations, becomes the next section's motivation.

**Results subsections as questions turned into titles:** "Effect of the number of RA blocks and filters", "Effect of each component", "Comparison with other competitive methods", "Visualization of Spectrums". Each opens "Table X summarizes ..." / "We observe that ...", reports absolute or relative gains, and ends with an honest gap: "However, we can still observe a considerable gap between the fused speech features and the parallel clean spectrums ... It indicates that there is still a long way to go before ..."

**Extension to Large Model Backbones:** for methods developed on an older backbone, a short section re-tests them on current models (Whisper, Qwen2-audio), states the motivation ("the field has since shifted toward larger-scale models"), and concedes the remaining gap to SOTA with the reason.

**Chapter Summary:** one paragraph: the approach studied, each method in one sentence, results, and the extension. **Conclusion:** opening sentence of intent, then one paragraph per chapter, then Future Work subsections that each pose the open question and the concrete challenges.
