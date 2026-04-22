# Efficient Self-Supervised Learning Representations for Speech and Music Applications

**Total: Chapters 1–7, 111 pages**

## Thesis Abstract

This thesis advances the efficiency and versatility of self-supervised learning (SSL) representations for speech and music applications. Current SSL models achieve strong downstream performance but are difficult to deploy due to their size. Their compressed counterparts degrade under noisy conditions, and mainstream models such as HuBERT and MERT treat speech and music separately, limiting their use in unified audio understanding scenarios. This thesis addresses these limitations through three contributions spanning noise-robust compression, flexible domain unification, and training-free model merging.

**Noise robustness**: In Chapter 3, we address the noise robustness vulnerability of distilled SSL models by introducing a correlation-based knowledge distillation framework. This approach combines cross-correlation maximization between teacher and student representations with self-correlation minimization on the student model, decorrelating features to prevent the modelling of noise characteristics. Unlike prior methods that depend on teacher model robustness to noise, our approach produces a compressed student model with increased noise robustness regardless of the teacher's noise characteristics.

**Flexible domain unification**: In Chapter 4, we propose a task arithmetic approach to integrate speech and music knowledge into a single compressed SSL model. The method decouples the distillation of speech and music teachers into separate student models, computing domain-specific task vectors that can be linearly interpolated to create a unified encoder. This design reduces GPU memory requirements during training, avoids competing gradient signals between domains, and allows post-hoc adjustment of domain emphasis through the interpolation weights to suit specific deployment scenarios.

**Structural alignment of domains**: In Chapter 5, we extend the idea of flexible domain unification. Rather than interpolating two distilled models that were initialized from a common parameter set, we propose to interpolate independently trained speech and music encoders via a correlation-permutation framework. By aligning internal channel representations through layer-wise correlation maximization before linear interpolation, this approach achieves improved unification of speech and music domains over naive linear interpolation without requiring shared initialization or retraining. This removes the constraint of the task arithmetic approach and allows for a wider variety of independently trained models to be combined.

The proposals presented throughout this thesis have been evaluated across five speech tasks from the SUPERB benchmark, five music tasks from the MARBLE benchmark, and the ESC-50 environmental sound classification task. The correlation-based distillation framework improves speech task performance under both clean and noisy conditions. The task arithmetic approach achieves competitive performance with ensemble distillation while providing post-hoc control over domain emphasis. The correlation-permutation framework improves over naive model merging as well as task-arithmetic without requiring retraining or shared initialisation.

---

## Publications

### Primary Papers

1. **Ritter-Gutierrez, Fabian**, Kuan-Po Huang, Dianwen Ng, Jeremy HM Wong, Hung-yi Lee, Eng Siong Chng, and Nancy F. Chen. "Noise robust distillation of self-supervised speech models via correlation metrics." In 2024 IEEE International Conference on Acoustics, Speech, and Signal Processing Workshops (ICASSPW), pp. 495-499. IEEE, 2024.

2. **Ritter-Gutierrez, Fabian**, Yi-Cheng Lin, Jui-Chiang Wei, Jeremy HM Wong, Eng Siong Chng, Nancy F. Chen, and Hung-yi Lee. "Distilling a speech and music encoder with task arithmetic." Interspeech 2025.

3. **Ritter-Gutierrez, Fabian**, Yi-Cheng Lin, Jeremy HM Wong, Hung-yi Lee, Eng Siong Chng, and Nancy F. Chen. "A correlation-permutation approach for speech-music encoders model merging." ASRU 2025.

### Secondary Papers

4. Wei, Jui-Chiang, Yi-Cheng Lin, **Fabian Ritter-Gutierrez**, and Hung-yi Lee. "Multi-Distillation from Speech and Music Representation Models." ASRU 2025.

5. Huang, Kuan-Po, Yu-Kuan Fu, Tsu-Yuan Hsu, **Fabian Ritter Gutierrez**, Fan-Lin Wang, Liang-Hsuan Tseng, Yu Zhang, and Hung-yi Lee. "Improving generalizability of distilled self-supervised speech processing models under distorted settings." In 2022 IEEE Spoken Language Technology Workshop (SLT), pp. 1112-1119. IEEE, 2023.

---

## Chapter 1: Introduction [5 pages]

### 1.1 Motivation and Challenges [2 pages]
   - What is Self-Supervised Learning (SSL) for audio?
   - Why is SSL important for speech and music processing?
   - What are the mainstream SSL models for speech (HuBERT, WavLM) and music (MERT)?
   - What are some of the key limitations of current SSL models?
      - Model Size and deployment constraints
      - Noise Robustness degradation
      - Domain Separation (speech and music treated independently)
   - Why is it important to address these limitations?
   - What are the 2 main challenges this thesis focuses on?


### 1.2 Thesis Objectives and Contributions [2 pages]
   - What is the overarching goal of this thesis?

#### 1.2.1 Noise-Robust Distillation via Correlation Metrics (Chapter 3) [1 page]
   - What is the correlation-based knowledge distillation framework?
   - How does the combination of cross-correlation maximization and self-correlation minimization achieve noise robustness?
   - What makes this approach teacher-agnostic in its noise-robustness guarantees?
   - What is the gap this approach solves?


#### 1.2.2 Task Arithmetic for Speech and Music Distillation (Chapter 4) [0.5 page]
   - What is the gap this approach solves?
   - How does task arithmetic enable flexible creation of unified speech+music encoders?
   - What are the key advantages of task arithmetic over ensemble distillation (memory, training time, post-hoc control)?
   - How does this method connects with previous and subsequent chapters?


#### 1.2.3 Correlation-Permutation for Training-Free Model Merging (Chapter 5) [0.5 page]
   - What is the gap this approach solves?
   - What is the key limitation of task arithmetic that Chapter 5 addresses?
   - How does correlation-permutation enable merging of independently pre-trained models without shared initialization or retraining?

### 1.3 Thesis Organization [1 page]
   - What is the structure of the thesis and how do the three contributions build on each other?

---

## Chapter 2: Literature Review [25 pages]

### 2.1 Self-Supervised Learning for Speech and Music [11 pages]

#### 2.1.1 Introduction to Self-Supervised Learning [1 page]
   - What is Self-Supervised Learning (SSL) and how does it differ from supervised learning?

#### 2.1.2 SSL Pre-training Approaches [4 pages]
   - What are the main SSL pre-training approaches (generative, contrastive, predictive)?
   - Which approaches are used in modern speech and music SSL?
   - What is the Barlow Twins objective and why is it effective for representation learning?

#### 2.1.3 SSL Models Used in This Thesis [4 pages]
   - What are the important SSL models for speech and music used in this thesis?
   - What are HuBERT and WavLM and why are they important for speech?
   - What is MERT and how is it designed for music understanding?
   - How do these models compare in terms of architecture, pre-training data, and downstream capabilities?

#### 2.1.4 Typical Usage of SSL Representations [2 pages]
   - How are SSL models typically deployed in downstream tasks?

### 2.2 Benchmarking SSL Representations [4 pages]

#### 2.2.1 SUPERB Benchmark [2 pages]
   - What is the SUPERB benchmark and why is it important for evaluating speech SSL models?
   - Which downstream tasks does SUPERB include?
   - Which SUPERB tasks are used in this thesis and why were they selected?

#### 2.2.2 MARBLE Benchmark [2 pages]
   - What is the MARBLE benchmark and its role in evaluating music SSL models?
   - Which music downstream tasks does MARBLE cover?
   - Which MARBLE tasks are used in this thesis for speech-music unification and why?

### 2.3 Knowledge Distillation for SSL Models [3 pages]

#### 2.3.1 Overview of Knowledge Distillation [0.5 page]
   - What is knowledge distillation and why is it critical for deploying SSL on resource-constrained devices?

#### 2.3.2 Distillation Methods for Speech SSL [1.5 pages]
   - What are existing distillation approaches for speech SSL models?
   - How does DistilHuBERT differ from other distillation frameworks?

#### 2.3.3 Noise-Robust Distillation [0.5 page]
   - What methods exist for improving noise robustness in distilled models?
   - What are the key limitations of standard distillation under noisy conditions?

#### 2.3.4 Research Gap: Toward Teacher-Agnostic Noise-Invariant Distillation [0.5 page]
   - What are the unaddressed gaps in noise-robust distillation for SSL models?
   - How does the identified gap motivate the correlation-based approach in Chapter 3?
   - How does our proposed method fit within the earlier proposed solutions?


### 2.4 Model Merging [7 pages]

#### 2.4.1 Introduction [0.5 page]
   - What is model merging and why is it gaining importance in modern ML?

#### 2.4.2 Importance and Applications [0.5 page]
   - Why is model merging important? What are its applications?


#### 2.4.3 Main Approaches to Model Merging [2 pages]
   - What are the primary approaches to model merging (parameter averaging, attention-based merging, alignment-based approaches)?

#### 2.4.4 Task Arithmetic [1 page]
   - What is task arithmetic? How does it work?
   - How does it enable post-hoc composition of fine-tuned models?
   - How has it been applied in the context of speech domain?
   - What are the advantages of task arithmetic for speech domain adaptation?

#### 2.4.5 Permutation Symmetry in Neural Networks [0.5 page]
   - What is permutation symmetry in neural networks ?
   - Why do independently trained networks may exhibit this property?

#### 2.4.6 Git Re-Basin [1 page]
   - What is Git Re-Basin and how does it use permutation matching for model merging?

#### 2.4.7 Limitations of Existing Merging Methods [0.5 page]
   - What are the key limitations of current model merging approaches?
   -  how does this limitations motivate next chapters?

#### 2.4.8 Research Gap: Flexible Speech-Music SSL Combination [1 page]
   - What gaps exist in methods for unifying independently pre-trained speech and music encoders?
   - How do the identified gaps motivate the task arithmetic and correlation-permutation approaches in Chapters 4 and 5?

---

## Chapter 3: Noise-Robust Distillation via Correlation Metrics [27 pages]

*(Includes 1-page chapter cover before §3.1.)*

### 3.1 Motivation [1 page]
   - Why is noise robustness critical for deployed SSL models?
   - What is the core challenge: why do distilled models lose noise robustness?
   - What is the proposed solution conceptually?

### 3.2 Related Work [1 page]
   - What existing methods address noise robustness in SSL?
   - How does this work differ from prior approaches (e.g., teacher-dependent robustness)?

### 3.3 Proposed Method [6 pages]

#### 3.3.1 Overview [0.5 page]
   - What are the key components of the correlation-based distillation framework?

#### 3.3.2 Adapting Cross-Correlation for SSL Distillation [0.5 page]
   - How is the Barlow Twins cross-correlation objective adapted for knowledge distillation?

#### 3.3.3 Cross-Correlation Term [1 page]
   - What is the cross-correlation term and why does it align student representations with teachers?

#### 3.3.4 Self-Correlation Term [2 pages]
   - Why is the self-correlation term necessary for noise suppression?
   - How does decorrelating student features prevent the modeling of noise?

#### 3.3.5 Combined Correlation Loss [1 page]
   - How are cross-correlation and self-correlation terms combined?

#### 3.3.6 Correlation Weight Strategies [1 page]
   - How are correlation weights determined across features?

### 3.4 Experimental Setup [2 pages]

#### 3.4.1 Pre-training Data and Noise Configuration [0.5 page]
   - What is the pre-training data?
   - How are noise conditions generated and applied?

#### 3.4.2 Teacher and Student Model Configuration [1 page]
   - What teacher models are used and what are their characteristics?

#### 3.4.3 Downstream Tasks and Evaluation Protocol [1 page]
   - Which downstream tasks are evaluated and under what conditions?

### 3.5 Experimental Results [14 pages]

#### 3.5.1 Comparison with Previous Methods under Different Teachers [4 pages]
   - How does the proposed method compare to standard distillation across teachers?
   - Does the method achieve noise robustness regardless of teacher characteristics?

#### 3.5.2 Heuristic Correlation Weight Strategy [1 page]
   - What is the heuristic weighting approach and is it effective?

#### 3.5.3 Understanding the Effect of the Teacher Model [3 pages]
   - What does noise classification analysis reveal about feature specialization?
   - What does layer-wise representation analysis show about noise modeling?

#### 3.5.4 Mechanistic Analysis of the Correlation Loss Components [6 pages]
   - What is the individual contribution of cross-correlation vs. self-correlation?
   - How does independent noise sampling enable noise suppression?
   - What does per-dimension feature analysis reveal about noise distribution?

### 3.6 Unified Evaluation and Cross-Chapter Comparison [1 page]
   - How do the noise-robust distilled models establish a baseline for later chapters?

### 3.7 Chapter Summary [1 page]
   - What are the main contributions of this chapter?

---

## Chapter 4: Unifying Speech and Music Representations via Task Arithmetic [19 pages]

*(Includes 2-page chapter cover before §4.1.)*

### 4.1 Problem Definition and Motivation [1 page]

#### 4.1.1 The Problem [0.25 page]
   - What is the problem being addressed?
   - Why is creating unified speech+music encoders challenging?
   - What is catastrophic failure under naive model averaging?

#### 4.1.2 Why Unified Models Matter [0.25 page]
   - Why is a unified speech+music model desirable?
   - What are the deployment advantages of a single unified encoder?

#### 4.1.3 Why Naive Merging Fails [0.5 page]
   - Why can't we directly merge HuBERT and MERT?
   - What causes catastrophic interference when directly averaging HuBERT and MERT?

### 4.2 Related Work [1 page]

#### 4.2.1 Multi-Teacher Distillation for Audio [0.5 page]
   - What prior multi-teacher distillation approaches exist for audio?

#### 4.2.2 Task Arithmetic for Speech [0.5 page]
   - How has task arithmetic been applied in speech processing?

### 4.3 Task Arithmetic for Distillation [2 pages]

#### 4.3.1 Methodology [2 pages]
   - How is task arithmetic applied to distillation?
   - What are the advantages over ensemble distillation (memory, decoupling, post-hoc control)?
   - How are interpolation weights chosen?

### 4.4 Experimental Setup [1 page]

#### 4.4.1 Distillation Configuration [0.5 page]
   - What are the student model architectures and training configurations?

#### 4.4.2 Evaluation Tasks and Metrics [0.5 page]
   - Which 9 downstream tasks are evaluated?
   - How is the composite score defined?

### 4.5 Results and Discussion [6 pages]

#### 4.5.1 Comparison to Baselines [1 page]
   - How does task arithmetic compare to ensemble distillation on Average Score and per-task metrics?
   - Which configuration achieves the best overall performance?

#### 4.5.2 Effect of Interpolation Weights [3 pages]
   - What happens to performance as the balance between speech and music shifts?
   - Which tasks are most sensitive to interpolation weight changes?

#### 4.5.3 Effect of Pre-training Data [1 page]
   - Does the choice of pre-training corpus affect merged model quality?

#### 4.5.4 Effect of Student Capacity [0.5 page]
   - How do 2-layer, 3-layer, and wide student models compare?

#### 4.5.5 Limitations of Task Arithmetic for Distillation [0.5 page]
   - What are the key constraints (shared initialization, distillation loss, intermediate weight trade-offs)?

### 4.6 Correlation-Based Distillation for Task Arithmetic [4 pages]

#### 4.6.1 Motivation [0.25 page]
   - Why would replacing standard KD loss with correlation loss improve task arithmetic?

#### 4.6.2 Experimental Setup [0.25 page]
   - How does the correlation loss affect task vector computation?

#### 4.6.3 Wide Model Results [0.5 page]
   - Do wide models (1536D, 62M params) show improved performance with correlation loss?

#### 4.6.4 Interpolation Robustness Across Configurations [2 pages]
   - How does correlation loss stabilize performance across different interpolation weights?

#### 4.6.5 Discussion [1 page]
   - Why does correlation loss create more robust interpolation landscapes?

### 4.7 Summary [2 pages]
   - What are the key findings and how do they motivate Chapter 5?

---

## Chapter 5: Training-Free Model Merging via Correlation-Permutation [23 pages]

### 5.1 Correlation-Permutation for Pre-trained Models [8 pages]

#### 5.1.1 Motivation [2 pages]
   - What is the key limitation of task arithmetic that this section addresses?
   - Why would merging independently pre-trained HuBERT and MERT be valuable?

#### 5.1.2 Mathematical Formulation [1 page]
   - How is the correlation-permutation alignment objective formulated?
   - What is the role of the Jonker-Volgenant algorithm?

#### 5.1.3 Permutation for CNN Layers [0.5 page]
   - How are CNN layer channels permuted to maximize alignment?

#### 5.1.4 Permutation for Transformer Layers [0.5 page]
   - Why is multi-step permutation needed for attention heads?
   - How are FFN layers permuted?

#### 5.1.5 Experimental Setup [2 pages]
   - What calibration data is used?
   - Which permutation configurations are tested?

#### 5.1.6 Results and Discussion [2 pages]
   - How much does correlation-permutation improve over naive interpolation?
   - Which components (CNN vs. attention vs. FFN) contribute most?
   - What does layer-wise analysis reveal about alignment quality?

### 5.2 Correlation-Permutation for Distilled Models [10 pages]

#### 5.2.1 Motivation [1 page]
   - Can correlation-permutation also merge distilled students from Chapter 4?
   - How does it compare to task arithmetic on the same student models?

#### 5.2.2 Experimental Setup [2 pages]
   - What are the distilled model configurations?
   - How is permutation adapted for smaller architectures?

#### 5.2.3 Results: Shared Initialisation [2 pages]
   - When both students share initialization, how do task arithmetic and correlation-permutation compare?

#### 5.2.4 Results: Different Initialisation [1 page]
   - Can correlation-permutation merge students trained from different random seeds?
   - What is the performance gap compared to shared initialization?

#### 5.2.5 Analysis: Distilled vs Pre-trained Permutation [4 pages]
   - How does alignment quality differ between distilled and pre-trained models?
   - Why are upper transformer layers better aligned than low-level CNN features?

### 5.3 Comparative Analysis [3 pages]

#### 5.3.1 Three Merging Paradigms [1 page]
   - How do ensemble distillation, task arithmetic, and correlation-permutation relate as merging paradigms?

#### 5.3.2 When to Use Each Approach [1 page]
   - Under what conditions is task arithmetic preferred vs. correlation-permutation?

#### 5.3.3 Trade-offs [1 page]
   - What are the computational and quality trade-offs between the two methods?

### 5.4 Summary [2 pages]
   - What are the main conclusions about training-free alignment for model merging?

---

## Chapter 6: Cross-Chapter Discussion: Effect of Evaluation Task Selection [7 pages]

### 6.1 Motivation [0.5 page]
   - Why are Speaker Identification (SID) and Pitch Identification (PitchID) evaluated separately?
   - What do these tasks reveal about representational trade-offs in unified encoders?

### 6.2 Tasks Reserved for This Chapter [0.5 page]
   - What are the characteristics of SID and PitchID tasks?
   - What is the empirical relationship between SID and PitchID performance?

### 6.3 Effect on Task Arithmetic (Chapter 4) [1 page]
   - How does the 11-task evaluation change conclusions from Chapter 4?
   - Does the ranking between task arithmetic and ensemble distillation shift?
   - Is the interpolation-robustness advantage of correlation loss preserved?

### 6.4 Effect on Correlation-Permutation (Chapter 5) [3 pages]
   - How does adding SID and PitchID affect Chapter 5 conclusions?
   - Which method (task arithmetic or correlation-permutation) achieves the highest score on the extended benchmark?

#### 6.4.1 The SID-PitchID Representational Frontier [1 page]
   - What is the negative correlation between SID and PitchID accuracy?
   - How do different merging strategies navigate this frontier?
   - Is the frontier an inherent property of bounded-capacity shared encoders?

### 6.5 Summary [2 pages]
   - What do SID and PitchID results reveal about the limitations of unified speech-music encoders?
   - How does task set sensitivity affect method selection for deployment?

---

## Chapter 7: Conclusion and Future Work [5 pages]

### 7.1 Concluding Remarks [1 page]
   - What is the unifying theme across Chapters 3, 4, 5, and 6?
   - How do correlation geometry and representational alignment enable noise robustness, flexible domain unification, and training-free merging?

### 7.2 Areas of Improvement [2 pages]
   - What are the explicit limitations of noise-robust distillation?
   - What are the constraints of task arithmetic (shared initialization, distillation loss)?
   - What are the remaining challenges in correlation-permutation (attention layer alignment, CNN feature sharing)?
   - What is the SID-PitchID frontier and what does it imply about encoder design?

### 7.3 Future Works [2 pages]
   - How can alignment methods be extended beyond permutation symmetries?
   - What is the role of unified encoders in audio large language models?
   - How can merging extend to other audio tasks (deepfake detection, multilingual ASR)?
   - What are the ways to address the SID-PitchID trade-off through architectural innovation?

