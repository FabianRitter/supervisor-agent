# Thesis Blueprint (lab-wide)

Structure standard for a Prof. Chng PhD thesis, taken from two finished lab theses: **J** = John Dennis 2014, **H** = Hu Yuchen 2025. **ES** = what Prof. Chng asked for on later drafts (dated quotes in `*/supervisor-log.md`). Where ES asks for more than J or H show (e.g. numbers), follow ES. Verbatim model sentences are in `john-dennis-2014/exemplar.md` and `hu-yuchen-2025/exemplar.md`. A Step-2 writing plan should already have this shape; `list-of-questions` checks the plan against it and `supervisor-feedback` checks the chapters.

## 1. Thesis level

- **Front matter:** H (current NTU form): Statement of Originality, Supervisor Declaration, Authorship Attribution Statement (lists which chapter is published as which paper), Acknowledgements, Abstract, Contents, Figures, Tables, Symbols and Acronyms; list of publications at the end. J (2014): Abstract, Acknowledgements, List of Publications, Contents, Figures, Tables.
- **Chapters:** 1 Introduction, 2 literature review (J: "Introduction to SER"; H: "Literature Review"), one chapter per research direction (J: 3, H: 3), then Conclusion and Future Work.
- **Counts agree everywhere:** the number of challenges, research problems, contributions and contribution chapters must match between abstract, Ch. 1 and Ch. 2 (ES: "2 directions? 3 chapters?"). H's three stages map one to one onto Chapters 3 to 5.

## 2. Abstract

- J: three paragraphs: objective and challenge; the approach and its advantages ("The advantages of such an approach are twofold. Firstly, ... Secondly, ..."); the three solutions in turn ("In the first study, ... In the final study, ...").
- H: the problem; existing work in three categories, each with its limitation; one bullet per contribution chapter; a closing paragraph on the extension to current models.
- ES adds what neither shows: numbers (corpus, magnitude, baseline) for each contribution, and a short abstract ("Your abstract is too long"). Cut qualitative padding to make room. State the number of novelty chapters.

## 3. Chapter 1: Introduction

1. **Opening** (J, unnumbered): the field, what it enables, the thesis objective.
2. **Motivation:** J opens with a framing quote, then how the problem differs from the neighbouring field, the drawbacks of previous approaches ("twofold. Firstly, ... Secondly, ..."), and the recent trend that motivates the thesis. H names three categories of existing work and gives one paragraph per category, each ending "In Chapter X, we will propose ...", and states what is out of scope.
3. **Overview figure:** H Fig. 1.1 draws the pipeline as stages and labels each stage with its chapter and methods. ES wants a figure per major idea ("In ch 1, it's all words?"), a figure showing how the challenges arise, and a research timeline in Ch. 1 or 2.
4. **Contributions:** one item per contribution chapter. J: bold run-in label with the citation, then the study, then a paragraph naming each venue. H: "Chapter 3: We propose ...". ES adds: numbers per item, and tie each item to its paper and chapter ("tie to your paper and also chapter id").
5. **Organisation / Outline:** one short paragraph per chapter. J: "In Chapter 2, ... is provided, followed by ... Chapter 3 then introduces ... Finally, the thesis concludes in Chapter 6 with ..."

## 4. Chapter 2: Literature review

- **Opening paragraph is a chapter abstract**, then a section map (J, H). ES to Fabian: "it should looks more like an abstract to a paper ... why and how does the above support your thesis".
- **History and progression first**, with a figure. J: SER from the 1980s to 2006 in one paragraph, with a publications-per-year figure annotated with milestones. H: three eras (statistics, deep learning, large data and model) in a staged timeline figure, one paragraph per era. ES: "How long has the problem been? And how is it today?"
- Then the typical system and its components (J §2.1.4), datasets and benchmarks (H §2.3.1), current approaches grouped by category (J §2.2, H §2.3.2), recent trends (H §2.3.3), limitations (J §2.2.3, run-in labels).
- **Results across existing methods:** H §2.3.4 "Experimental Comparison of Existing Methods" gives one table per benchmark, rows grouped by approach, own re-runs marked. J §2.3 runs its own baseline experiments. ES asked for this table in every surveyed area and for its reuse in the contribution chapter ("like a summary and review paper").
- **Gaps:** each gap must name the chapter that addresses it. ES to Fabian: put the gap at the end of the subsection that exposes it.
- **Chapter summary** (J, H): what was reviewed and how it motivates the contribution chapters. H: "Our review identifies the critical gaps in literature and motivates the major contributions of the thesis."

## 5. Contribution chapters

ES told students whose chapter introduction was "too dense with information" to follow John's style. Two accepted layouts:

**J (one method per chapter)**

1. **Opening, no "Introduction" heading** (1 or 2 paragraphs): "In this chapter, a novel X is proposed to improve upon Y that was introduced in the previous chapter. This is motivated by the drawbacks of ..." or "In this chapter, we turn our attention to ...". What, why, and the core idea; no background survey, no result tables.
2. **Roadmap:** "The chapter is organised as follows. Section 4.1 first describes ... Section 4.2 then introduces ... Experiments are then carried out in Section 4.3 to ..."
3. **X.1 Motivation:** "This section discusses the motivation to ...", followed by subsections such as Problem Description (a worked example with a figure), Limitations of the State-of-the-Art, Inspiration from another field. Ends: "Hence, the approach taken in this chapter is to ... This is called ..., and is introduced in the next section."
4. **X.2 Method:** "In this section, X is introduced ... This is motivated by ..., as discussed in the previous section. This section first introduces ..., and then describes ..."
5. **X.3 Experiments:** Experimental Setup; Results with run-in comparison headings ("SPD vs. Spectrogram", "SPD-IF vs. Baseline"); Discussion (limits, practical runtime).
6. **X.4 Summary** (one paragraph): "This chapter proposed X, to improve upon ... The advantage of X over Y is that ... Experiments were carried out to ... This demonstrated that ... The biggest improvement in performance was in ..., which is a 23% improvement over the best-performing ... baseline." J's summaries also point to the next chapter ("In the next chapter, this aspect is further analysed ...").

**H (two methods or papers per chapter)**

1. **Opening:** link to the previous chapter, a footnote "The work in this chapter has been published in [x, y].", the problem with recent evidence, then "This chapter first introduces ... Then, it proposes ... Extending on X, it further proposes ... Experimental results demonstrate ...".
2. **Roadmap:** "Chapter 3 is organized as follows. Sec. 3.1 reviews ... Sec. 3.5 summarizes the chapter with some key findings."
3. **Baseline section** with its own Limitations subsection that motivates the first method.
4. **One block per method:** Introduction, System Architecture, Training Strategy, Experimental Setup, Results and Analysis, Summary. Results subsections are titled by what they test: "Effect of the number of ...", "Effect of each component", "Comparison with other competitive methods", "Visualization of ...".
5. **Extension to Large Model Backbones:** re-test older methods on current models and state the remaining gap to the state of the art.
6. **Chapter Summary** (one paragraph): the approach, each method in one sentence, results, the extension.

ES additions to both: name results with numbers where they are claimed, and do not repeat Ch. 2's related work ("how different to ch 2?").

## 6. Conclusion chapter

- **Opening:** restate the thesis focus and approach, then a roadmap (J: "To conclude the work, Section 6.1 first summarises ... Finally, Section 6.2 discusses ...").
- **Contributions:** J gives one subsection per contribution: the idea with its venue in the first sentence ("..., with the work published in IEEE Signal Processing Letters [5]"), the mechanism, a paragraph of numbers against the best baseline, and which component mattered most. H gives one paragraph per chapter, Ch. 1 and Ch. 2 included.
- **Future directions:** J and H use one subsection per direction. J: the current behaviour, "The problem is that ...", a concrete fix ("To overcome this, a method could be found for ..."), and what it requires. H: the open question ("can a unified framework ... yield further improvements?") and the challenges that remain.

## 7. Section and paragraph patterns (J and H)

- **Section opener:** J and H link back ("In the previous section, ..."), state the purpose ("This section ...") and give a roadmap ("The rest of this section first ..., before ..."). After ES's "too verbose" comment, keep at most one purpose sentence, and only for a section with several subsections; drop the link back and the roadmap when the headings already show the order.
- **Paragraph:** topic sentence carries the claim, then mechanism or evidence, then the reason ("This is because ..."), then the implication ("Therefore, ...", "Hence, ...").
- **Limitation lists:** 2 to 4 items with run-in labels or "Firstly, ... Secondly, ...", each ending with its consequence (J §2.2.3).
- **Results paragraph:** "Table X summarizes ...", the finding with its magnitude, whether it holds across conditions, the reason, and the remaining gap (H: "However, we can still observe a considerable gap ...").
- **Figures are walked through in the text,** naming visual elements (J: "as highlighted by the black oval", "regions highlighted in red in Fig. 4.1b"). ES: "You should spend more lines to describe the fig".
- **Person:** J writes impersonally (passive, "this chapter"); H writes "we". Pick one and keep it throughout.

## 8. Do not copy from the exemplars

- J: British spelling and "novel" throughout (era and author habit); an abstract and contribution list without numbers.
- H: "In this paper," left inside thesis chapters; "to the best of our knowledge"; "Delving into"; typos ("denosing", "lead" for "led"); contribution bullets without numbers. Copy H's structure, not its sentences.
