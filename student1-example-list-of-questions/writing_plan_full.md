# Towards Streaming Speaker Anonymization: From Offline Systems to Real-Time Full-Duplex Speech Dialogue Models

**Author:** Nikita Kuzmin
**Department:** College of Computing and Data Science
**Degree:** Doctor of Philosophy
**Institution:** Nanyang Technological University
**Year:** 2026

A thesis submitted to the Nanyang Technological University in partial fulfillment of the requirements for the degree of Doctor of Philosophy.

---

## Abstract

Speaker anonymization conceals speaker identity in speech while preserving linguistic content and paralinguistic attributes such as emotion and prosody. As voice-based technologies expand across call centers, telehealth, and voice assistants, protecting speaker privacy has become a pressing concern, reinforced by regulations such as the GDPR. The VoicePrivacy Challenge has established standardized evaluation protocols that have driven significant progress in the field. However, key challenges remain: disentanglement-based approaches have not been fully explored for optimal privacy–utility trade-offs, most systems operate offline and are incompatible with real-time applications, and no prior work has addressed privacy in emerging always-on full-duplex speech dialogue models.

This thesis traces a natural progression across four increasingly challenging settings. (1) We first establish strong offline privacy–utility upper bounds as performance targets for real-time systems. (2) We develop streaming anonymization via neural audio codec language models, narrowing the gap with offline performance. (3) We address the emotion degradation introduced by streaming through emotion-preserving anonymization. (4) We extend anonymization to end-to-end full-duplex speech dialogue models, tackling privacy in always-on conversational AI.

For offline anonymization, we enhance the VoicePrivacy 2024 Challenge baselines with: (i) Mean Reversion F0, a pitch transformation that shifts fundamental frequency toward a speaker-neutral value to improve privacy; and (ii) disentanglement-based speaker removal using $\beta$-VAE and NaturalSpeech3 FACodec. Our systems achieve up to 43.15% equal error rate while maintaining 38.47% unweighted average recall and 4.40% word error rate, placing third in VPC 2024 for privacy protection.

For streaming anonymization, contributions include: (i) Stream-Voice-Anon, a causal neural audio codec language model with speaker-invariant content tokens and pseudo-speaker sampling for real-time anonymization; (ii) a dynamic delay mechanism enabling flexible latency–quality trade-offs without retraining; and (iii) content-emotion disentanglement via supervised finetuning with neutral-emotion pairs and frame-level emotion distillation. Under the VPC 2024 protocol, Stream-Voice-Anon achieves 46% relative word error rate reduction and 28% relative emotion recognition improvement over the streaming baseline at 180 ms latency. The emotion-preserving extension achieves 49.2% unweighted average recall (24% relative improvement) while maintaining 49.0% equal error rate with zero additional latency.

For full-duplex speech dialogue, we analyze speaker identity leakage in end-to-end models (SALM-Duplex and Moshi) and contribute: (i) a systematic analysis showing these always-on models leak substantial speaker identity across all transformer layers; (ii) two streaming anonymization setups, waveform-level (Anon-W2W) and feature-domain (Anon-W2F); and (iii) ablation studies on the effect of conversation length on privacy leakage. Anon-W2F raises the equal error rate by over 3.5 times, approaching the 50% random-chance ceiling, while maintaining sub-second response latency and retaining 78–93% of baseline dialogue quality.

Together, these contributions advance speaker anonymization from offline processing to real-time privacy-preserving speech dialogue, progressively addressing latency, emotion preservation, and integration with full-duplex speech AI systems.

---

# Writing Plan — Key Questions

*Chapters 1–7 [~100–110 pages]*

---

<details>
<summary><h2 style="display:inline">Chapter 1: Introduction [5–6 pages]</h2></summary>

<details>
<summary><h3 style="display:inline">1.1 Background [2 pages]</h3></summary>

#### What is Speaker Anonymization?
- What is SA and how does it conceal speaker identity while preserving content and paralinguistic attributes?

#### Why is Voice Privacy Important?
- Why has voice privacy become a pressing concern? (GDPR, biometric data, routinely recorded speech)

#### What is the VoicePrivacy Challenge?
- What is VPC and how has it evolved from 2020 to 2024? (standardized evaluation, shared baselines)

#### Current State of Speaker Anonymization Research
- What are the dominant SA approaches and what key challenges remain?

</details>

<details>
<summary><h3 style="display:inline">1.2 Motivation [2 pages]</h3></summary>

#### Gap 1: Underexplored Disentanglement-Based Speaker Anonymization
- Why have disentanglement-based approaches ($\beta$-VAE, FACodec) not been fully explored, and why do we need privacy–utility upper bounds?

#### Gap 2: Offline-Only Speaker Anonymization Systems
- Why are most SA systems offline-only, and what challenges arise in streaming? (latency, causal processing, quality)

#### Gap 3: No Privacy in Full-Duplex Speech Dialogue Models
- Why do always-on full-duplex models (Moshi, SALM-Duplex) pose a new, unaddressed privacy risk?

#### From Offline to Full-Duplex: A Natural Progression
- How do the gaps connect: offline (upper bounds) → streaming (real-time) → full-duplex (always-on)?

</details>

<details>
<summary><h3 style="display:inline">1.3 Thesis Objectives and Contributions [1.5 pages]</h3></summary>

- What is the overarching goal of this thesis?
- **Ch.3 — Offline SA:** Mean Reversion F0 + disentanglement ($\beta$-VAE, FACodec); 3rd place VPC2024
- **Ch.4 — Streaming SA:** Causal NAC-LM, dynamic delay, pseudo-speaker sampling; 46% WER reduction
- **Ch.5 — Emotion SA:** SFT with neutral-emotion pairs, frame-level distillation; 24% UAR improvement
- **Ch.6 — Full-Duplex Privacy:** Leakage analysis, Anon-W2W/W2F; EER raised 3.5×

</details>

<details>
<summary><h3 style="display:inline">1.4 Thesis Organization [0.5–1 page]</h3></summary>

- How is the thesis structured and how does each chapter build on the previous one?

</details>

</details>

---

<details>
<summary><h2 style="display:inline">Chapter 2: Literature Review [15–20 pages]</h2></summary>

<details>
<summary><h3 style="display:inline">2.1 Overview [0.5 page]</h3></summary>

- What topics does this chapter cover and how do they connect to Ch.3–6?

</details>

<details>
<summary><h3 style="display:inline">2.2 Speaker Anonymization [6–8 pages]</h3></summary>

#### Formal Definition [1 page]
- How is speech decomposed into speaker ($s$), linguistic ($l$), and paralinguistic ($p$) components?
- What criteria define successful anonymization? (identity removal, content preservation, paralinguistic control)

#### Connection to Voice Conversion and TTS [1 page]
- How does SA differ from VC? (VC has specific target; SA uses pseudo-speaker)
- What components does SA share with TTS? (linguistic extraction, decoder, vocoder)

#### Taxonomy of SA Approaches [3–4 pages]
1. **Speaker Embedding Manipulation:** What methods exist? (adversarial, differential privacy, pseudo-speaker generation)
2. **DSP:** What are the trade-offs vs. neural methods? (McAdams, pitch shifting — low latency but limited privacy)
3. **TTS & VC-Based:** What architectures dominate? (bottleneck features, neural codecs, two-stage cascades)
4. **Streaming & Real-Time:** What methods exist and why is this underexplored?
5. **Domain-Specific:** What challenges arise? (multilingual, emotion trade-off, medical)

#### Comparison of SA Approaches [1–2 pages]
- How do the five categories compare on privacy, utility, latency, and cost?
- What trends emerged across VPC2020 → VPC2022 → VPC2024?
- What is the overall field trajectory? (embedding replacement → discrete content codes)

</details>

<details>
<summary><h3 style="display:inline">2.3 Evaluation Protocol and Metrics [3–4 pages]</h3></summary>

- How has VPC evolved from 2020 to 2024? (baselines, attacker models, datasets, metrics)
- What attacker models are defined? (ignorant, lazy-informed, semi-informed, informed)
- What privacy metrics are used? (EER, Linkability)
- What utility metrics are used? (WER, UAR, RTF/latency)
- What is the privacy–utility trade-off and how is it visualized?

</details>

<details>
<summary><h3 style="display:inline">2.4 Speech Disentanglement and Emotion [2–3 pages]</h3></summary>

#### Speech Disentanglement [1–1.5 pages]
- What is speech disentanglement and why is it fundamental to SA?
- What are the main approaches? ($\beta$-VAE, VQ-based, self-supervised, FACodec)
- What are the limitations? (incomplete separation, quality degradation)

#### Emotion in Speech [1–1.5 pages]
- Why is emotion preservation important for SA? (healthcare, customer service)
- What methods exist for emotion-preserving SA? (EASY, emotion embeddings, distillation)
- What is Emotion2Vec and why is it relevant as a teacher for distillation?

</details>

<details>
<summary><h3 style="display:inline">2.5 Neural Audio Codecs and Language Models [1–2 pages]</h3></summary>

- What are NACs and how do they compress speech into discrete tokens? (SoundStream, EnCodec)
- What is the distinction between semantic tokens (content) and acoustic tokens (speaker)?
- What are NAC language models and how do they generate speech? (VALL-E, two-stage approach)
- Why are NAC-LMs advantageous for SA? (natural content–speaker separation)

</details>

<details>
<summary><h3 style="display:inline">2.6 Full-Duplex Speech Dialogue Models [1.5–2 pages]</h3></summary>

- How do E2E speech dialogue models differ from cascaded ASR → LLM → TTS?
- What is full-duplex dialogue? (always-on, simultaneous listening + speaking)
- What are the key architectures? (Moshi, SALM-Duplex, SyncLLM, dGSLM)
- Why has speaker privacy not been studied in these models?

</details>

<details>
<summary><h3 style="display:inline">2.7 Research Gap [1–2 pages]</h3></summary>

- **Gap 1:** Why are disentanglement-based SA upper bounds not yet established?
- **Gap 2:** What is the current offline-to-streaming gap? (content bottleneck, emotion degradation)
- **Gap 3:** Why is privacy in full-duplex models a fundamentally new challenge?
- How does this thesis address all three gaps through a progressive four-chapter arc?

</details>

</details>

---

<details>
<summary><h2 style="display:inline">Chapter 3: Offline SA for VPC2024 [16–19 pages]</h2></summary>

<details>
<summary><h3 style="display:inline">3.1 Introduction [1–1.5 pages]</h3></summary>

- How does this chapter establish privacy–utility upper bounds? (VPC2024 context, 4 EER conditions)
- Why are these upper bounds important as performance targets for the streaming systems developed in Ch.4–5?

</details>

<details>
<summary><h3 style="display:inline">3.2 Baseline Systems [2–3 pages]</h3></summary>

- What is the B3 pipeline? (phonetic transcription, GST speaker embeddings, WGAN-QC anonymization, FastSpeech2 + HiFi-GAN)
- What is the B5 pipeline? (YAAPT F0, VQ-BN linguistic representation, designated speaker embedding, HiFi-GAN vocoder)

</details>

<details>
<summary><h3 style="display:inline">3.3 Our Methods [3–4 pages]</h3></summary>

- **Modifications of B3:** How do emotion embeddings (Wav2Vec2 Large Robust), alternative speaker embedders (WavLM, ECAPA2), and anonymization strategies (random speaker, cross-gender, prosody multipliers) improve B3?
- **Disentanglement-Based Models:** How were $\beta$-VAE and NaturalSpeech3 FACodec adapted for SA?
- **Mean Reversion F0 for B5:** What is $\hat{F}_0 = (1-\alpha)F_0 + \alpha\bar{F}_0$ (moving average, $n{=}32$)? How does AWGN further increase EER?

</details>

<details>
<summary><h3 style="display:inline">3.4 Experiments [3–4 pages]</h3></summary>

- **Modified B3:** How did emotion embeddings and speaker embedders affect EER, WER, UAR across 4 conditions?
- **Disentanglement-Based Models:** How do $\beta$-VAE and FACodec compare? (Table 4: $\beta$-VAE poor utility WER ~66%; FACodec better utility WER ~2.8% but lower privacy)
- **Modified B5:** How did Mean Reversion F0 + AWGN perform across $\alpha$ and noise levels?
- **Submitted Systems:** What were the final 6 systems and how did they rank? (3rd place VPC2024)

</details>

<details>
<summary><h3 style="display:inline">3.5 Summary [0.5–1 page]</h3></summary>

- What upper bounds were established? What limitations of offline processing motivate streaming in Ch.4?

</details>

</details>

---

<details>
<summary><h2 style="display:inline">Chapter 4: Stream-Voice-Anon: Real-Time SA [22–25 pages]</h2></summary>

<details>
<summary><h3 style="display:inline">4.1 Introduction [1–1.5 pages]</h3></summary>

- Why is streaming SA needed? How does this chapter address Gap 2 (offline-only SA) by narrowing the offline–streaming gap?
- How do the offline upper bounds from Ch.3 serve as performance targets?

</details>

<details>
<summary><h3 style="display:inline">4.2 Proposed Approach [5–7 pages]</h3></summary>

- **Overview:** What is the overall architecture? (content encoder, acoustic encoder, speaker encoder, ARVC, prompt pool)
- **Content Encoder:** How does the causal encoder extract speaker-invariant tokens? (ConvNeXt + Transformer, HuBERT distillation, VQ bottleneck with 8192 entries, zero look-ahead)
- **Acoustic Encoder:** How does it extract multi-codebook acoustic tokens? (Firefly-GAN based, frozen during ARVC training)
- **Speaker Encoder:** How are speaker embeddings extracted? (CAM++, SparkTTS, global condition at Slow AR start)
- **ARVC:** How does the two-stage Slow AR + Fast AR decoder work? (interleaved AR factorization, dynamic delay $d \sim \mathcal{U}\{1,\ldots,8\}$ vs fixed delay)
- **Inference-Time Anonymization:** How is pseudo-speaker embedding generated? ($g_\text{anon} = \alpha \cdot \text{mean}(g_k) + (1{-}\alpha) \cdot g_s$, prompt selection strategies: vctk-1fix/1rnd/4rnd, cross-ds-4rnd, cremad-emo-4rnd)

</details>

<details>
<summary><h3 style="display:inline">4.3 Experimental Setup [2–3 pages]</h3></summary>

- What datasets (LibriHeavy, CommonVoice), evaluation protocol (VPC2024), and model configurations were used?

</details>

<details>
<summary><h3 style="display:inline">4.4 Results and Discussion [4–5 pages]</h3></summary>

- **Model Comparison:** How does Stream-Voice-Anon compare to DarkStream and offline EASY? (46% WER reduction, 28% UAR improvement)
- **Prompt Diversity:** How does selection strategy affect semi-informed attacker EER?
- **Latency vs Privacy vs Utility:** What is the dynamic vs fixed delay trade-off? Why does dynamic delay preserve privacy while fixed does not?
- **Latency and RTF:** What are the real-time performance numbers? (H200 server vs RTX 3060 laptop, RTF 0.11–0.93)

</details>

<details>
<summary><h3 style="display:inline">4.5 Summary [0.5–1 page]</h3></summary>

- What streaming–offline gap remains? What emotion degradation motivates Ch.5?

</details>

</details>

---

<details>
<summary><h2 style="display:inline">Chapter 5: StreamVoiceAnon+: Emotion-Preserving Streaming SA [16–19 pages]</h2></summary>

<details>
<summary><h3 style="display:inline">5.1 Introduction [1–1.5 pages]</h3></summary>

- Why does NAC-based streaming SA degrade emotion? How does this chapter build on Ch.4's architecture to address the emotion–privacy trade-off?

</details>

<details>
<summary><h3 style="display:inline">5.2 Proposed Method [4–5 pages]</h3></summary>

- **Problem Statement:** What are the two root causes of emotion degradation? (audio continuation copies prompt emotion; VQ discards fine-grained prosody) Why is this a training paradigm problem, not model capacity?
- **SFT with Neutral-Emotion Pairs:** How do same-speaker neutral-emotion pairs force emotion from source content? What are [SEP] tokens? Why include neutral-to-neutral pairs?
- **Frame-Level Emotion Distillation:** How does Emotion2Vec+ → causal $f_\theta$ → acoustic hidden states work? Why acoustic branch instead of semantic? ($\mathcal{L} = \mathcal{L}_\text{LM} + w \cdot \mathcal{L}_\text{emo}$) Why is there zero inference latency overhead?

</details>

<details>
<summary><h3 style="display:inline">5.3 Experiments [3–4 pages]</h3></summary>

- **Setup:** What datasets (CREMA-D neutral-emotion pairs), protocol (VPC2024), and training details were used?
- **Main Results:** How does the method compare to prior streaming SA? (49.2% UAR, +24% relative) Does emotion distillation also improve privacy? (EER: 47.19% → 48.98%)
- **Ablation Study:** What does each component contribute? (Exp1–7; neutral-emotion pairs +4.1 UAR; sad: 8.0% → 42.6%; happy over-prediction corrected)

</details>

<details>
<summary><h3 style="display:inline">5.4 Summary [0.5–1 page]</h3></summary>

- What gap to offline remains? (EASY: 63.8% UAR) How does this work motivate extending SA to new domains in Ch.6?

</details>

</details>

---

<details>
<summary><h2 style="display:inline">Chapter 6: Privacy in Full-Duplex Speech Dialogue Models [16–19 pages]</h2></summary>

<details>
<summary><h3 style="display:inline">6.1 Introduction [1–1.5 pages]</h3></summary>

- Why do always-on full-duplex models pose a fundamentally new privacy risk? How does this chapter address Gap 3 by extending SA from conventional speech processing to E2E dialogue systems?

</details>

<details>
<summary><h3 style="display:inline">6.2 Methodology [5–7 pages]</h3></summary>

- **E2E Full-Duplex Dialogue Models:** What are Moshi and SALM-Duplex? (decoder-only, dual-stream, always-on) How was SALM-Duplex reimplemented?
- **User Encoder Variants:** How do discrete (RVQ) vs continuous (ASR-initialized) encoders differ in speaker leakage? Why do discrete encoders preserve more speaker information?
- **Anonymization Setups:** What is Anon-W2W (waveform pre-processing) vs Anon-W2F (encoder replacement)? Why does W2F achieve stronger privacy by eliminating redundant waveform synthesis?
- **Hidden State Extraction:** How are states probed? (early/mid/late layers + mean-pooled, ECAPA-TDNN lazy-informed attacker)
- **Setup:** What datasets, metrics (EER, Linkability, sBLEU/sBERT for S2T and S2S, RTFx), and attacker models were used?

</details>

<details>
<summary><h3 style="display:inline">6.3 Results [3–4 pages]</h3></summary>

- What does layer-wise analysis reveal? (Moshi: uniform 5.6–7.3%; SALM-Duplex: decreasing with depth)
- **Ablation Studies:** How does turn length affect privacy? (Linkability degrades rapidly in first few turns) What privacy–quality trade-offs emerge? (W2F: EER 41.0%, retains 78–93% of baseline sBERT)

</details>

<details>
<summary><h3 style="display:inline">6.4 Summary [0.5–1 page]</h3></summary>

- What are the implications for privacy-by-design in always-on speech AI?

</details>

</details>

---

<details>
<summary><h2 style="display:inline">Chapter 7: Conclusion and Future Work [5–6 pages]</h2></summary>

<details>
<summary><h3 style="display:inline">7.1 Summary of Contributions [2–3 pages]</h3></summary>

- How did each chapter address the three research gaps?
- What were the key results? (3rd VPC2024; 46% WER ↓, 28% UAR ↑; +24% UAR; 3.5× EER)

</details>

<details>
<summary><h3 style="display:inline">7.2 Revisiting the Research Gaps [1–1.5 pages]</h3></summary>

- To what extent has each gap been closed? What gaps remain?

</details>

<details>
<summary><h3 style="display:inline">7.3 Future Work [1.5–2 pages]</h3></summary>

- What directions emerge? (stronger disentanglement, CPU streaming, dimensional emotion, Anon-W2F to Moshi)
- What is the broader vision for privacy-by-design in speech AI?

</details>

</details>
