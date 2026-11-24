# John Dennis (2014): exemplar

*Sound Event Recognition in Unstructured Environments using Spectrogram Image Processing*, NTU PhD, supervisors Tran Huy Dat and Chng Eng Siong. Source PDF: `2014_JohnDennis_PhDThesis2014.pdf` in this folder. ES pointed Duc-Tuan to this thesis when his chapter openings were "too dense with information" (Nov 2026). Use it for structure and sentence function, not for spelling (British) or vocabulary ("novel" everywhere).

## Skeleton (204 pp.)

```
1 Introduction            1.1 Motivation · 1.2 Contributions · 1.3 Organisation
2 Introduction to SER     2.1 Overview (What is a sound event? Applications,
                          Challenges, Typical system) · 2.2 State-of-the-Art
                          (Features, Auditory modelling, Limitations) ·
                          2.3 Baseline Experiments · 2.4 Summary
3,4,5 Contribution        X.1 Motivation (Problem description, Limitations of
                          the state-of-the-art, Inspiration from ...) ·
                          X.2 <Method> (Overview/Framework, components) ·
                          X.3 Experiments (Setup, Results, Discussion) · X.4 Summary
6 Conclusions and Future Work   6.1 Contributions (one subsection each) ·
                          6.2 Future Directions (Modelling, Scoring, ...)
```

## Model sentences by function

**Thesis opening (Ch. 1, before 1.1):** "The environment around us is rich in acoustic information, extending beyond the speech signals that are typically the focus of ASR systems. ... The objective of this thesis is to develop ... which address the significant challenges associated with ..."

**Contribution item (run-in bold label + citation):** "**Spectrogram Image Feature (SIF) [5]** In the first study, a method is developed for robust sound classification, which is based on ... The experiments on a large database of environmental sounds show that this technique can outperform a range of well-performing baselines ..." Followed by one paragraph listing the venue of each piece of work.

**Organisation:** "In Chapter 2, a thorough overview of ... is provided, followed by ... Chapter 3 then introduces ... Finally, the thesis concludes in Chapter 6 with a summary of the contributions and possible future research directions."

**History in the literature review:** "Historically, the early investigations into SER as a separate topic from ASR began in the 1980s ... However, the next step forward for the field came in the mid-90's ... The next major advancement for SER was in 2001 ... Then, in 2006, the first challenge ... More recently, the field has been growing rapidly ..." (paired with a publications-per-year figure annotated with milestones).

**Chapter opening (contribution chapter):** "In this chapter, a novel sound event image representation is proposed to improve upon the SIF that was introduced in the previous chapter. This is motivated by the drawbacks of ... The proposed representation is called ... [6, 7], which ..." Alternative: "In this chapter, we turn our attention to the challenging task of ... This problem naturally occurs in ..., in addition to the problem of noise robustness that has been studied in the previous chapters."

**Chapter roadmap:** "The chapter is organised as follows. Section 4.1 first describes the motivation for ... Section 4.2 then introduces ..., before detailing ... Experiments are then carried out in Section 4.3 to compare ..."

**Motivation section opener:** "This section discusses the motivation to find ... The problem is that ..., which leads to two issues in mismatched noise conditions. Firstly, ... Secondly, ... These two aspects are now discussed below, and lead to the development of ... in Section 4.2."

**Closing a motivation subsection:** "Therefore, it is challenging to ... Hence, the approach taken in this chapter is to find an alternative ... This is called the ..., and is introduced in the next section."

**Method section opener:** "In this section, the ... is introduced as an alternative ... This is motivated by the challenges of ..., as discussed in the previous section. ... This section first introduces the idea behind ..., and then describes ..."

**Limitations list (run-in labels):** "Three common limitations are identified: ..., ... and .... These motivate the research in this thesis ... **Frame-based Features** These represent ... The limitation of frame-based features is most evident when ..."

**Results:** "The results comparing X and Y ... are shown in Fig. 4.6. It can be seen that the average improvement for X over Y is around 6%, and this is found to be consistent across all noise conditions ... The reason for this result is that ..."

**Figure walkthrough:** "Here, the sparse harmonic of the bell sound can be clearly seen in both clean and noisy conditions, as highlighted by the black oval overlaid on the spectrograms. However, the diffuse noise masks some of the low power bell sound information, for example at the onset ..."

**Chapter summary (one paragraph, ends on the biggest number):** "This chapter proposed X, to improve upon ... The advantage of X over Y is that ... This enables ... Experiments were carried out to validate the proposed approach ... This demonstrated that X is both discriminative in clean conditions, and robust to noise, achieving ... The biggest improvement in performance was in severe noise, where X achieved an accuracy of over 90% in 0dB noise, which is a 23% improvement over the best-performing ... baseline."

**Conclusion, per contribution:** first sentence names the idea and the venue ("The idea of the SIF is to ..., with the work published in IEEE Signal Processing Letters [5]."), then mechanism, then a paragraph of numbers against the best baseline, then which component mattered most.

**Future direction subsection:** current behaviour, the problem it causes ("The problem is that ..."), a concrete fix ("To overcome this, a method could be found for ..."), and what it requires.
