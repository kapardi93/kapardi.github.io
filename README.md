# Mallampalli Kapardi, PhD

**Computational Neuroscientist & AI Researcher · Motor Control · Neural Interfaces · Multimodal Machine Learning**
Hyderabad, India

[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Profile-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=YOUR_SCHOLAR_ID)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--5412--4605-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-5412-4605)
[![Scopus](https://img.shields.io/badge/Scopus-57200280774-E9711C?style=flat-square&logo=elsevier&logoColor=white)](https://www.scopus.com/authid/detail.uri?authorId=57200280774)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-kapardi93-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/kapardi93)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mallampalli-kapardi-67585984/)
[![Website](https://img.shields.io/badge/Website-kapardi93.github.io-181717?style=flat-square&logo=github&logoColor=white)](https://kapardi93.github.io)

---

## About

I completed my PhD (2026) in the Department of Biomedical Engineering at IIT Hyderabad, where I studied how the nervous system produces movement. I built **neuro-musculoskeletal models of the human upper limb**, capturing the neuromechanics of movement from spinal circuits and proprioceptive feedback to muscle activation. I used them to reproduce the movements evoked by **spinal micro-stimulation** and, together with Prof. Ravi Balasubramanian (Oregon State University), to simulate **virtual patients** after pulley-based tendon-transfer surgery. I trained these musculoskeletal models with **deep reinforcement learning** (Stable-Baselines3, OpenSim-RL).

Before that, during my M.E. in Medical Electronics, I **designed and ran my own human EEG study**. I recorded with both a wearable headset (Emotiv) and a clinical wired system (RMS), built a reusable Python pipeline for preprocessing and feature extraction, decoded theta-band functional connectivity during episodic memory, and presented the work at ICOM in Hungary. I also built a **gaze-driven human–computer interface**. Since my PhD I have built deep learning systems that turn noisy, high-dimensional, multimodal signals (audio, video, physiological sensors) into reliable, calibrated decisions that can be deployed.

I want to bring these strands together: **motor neuroscience, neural signal decoding, reinforcement learning for control, and production-grade ML**, applied to brain–computer interfaces and neurotechnology that restore movement and communication.

---

## Research Interests

| Area | Topics |
|---|---|
| **Motor control and neuromechanics** | Spinal circuits and proprioceptive feedback loops, neuro-musculoskeletal simulation (NEUROiD, NEURON, OpenSim), neuromodulation and spinal stimulation, virtual patients |
| **Neural decoding and BCI** | EEG decoding and functional connectivity, intention and movement decoding, closed-loop control, human–machine interfaces (gaze-based) |
| **Learning for control** | Deep reinforcement learning for biomimetic and musculoskeletal control, latent movement representations in motor cortex, generalisation |
| **Robust machine learning on signals** | Representation learning across modalities, calibration and uncertainty, state-space sequence models (Mamba), efficient and quantized models for real-time inference |
| **Biomedical signal processing** | EEG (wired and wireless), PPG, IMU, heart-rate variability, physiological monitoring |

---

## Research Highlights

**Neuro-musculoskeletal virtual patient.** I developed an in-silico model of the human upper limb that captures the neuromechanics of movement, linking spinal neural circuits to muscle activation and limb motion. It reproduces the movement types seen experimentally under spinal micro-stimulation *(Computer Methods and Programs in Biomedicine, 2022)*, and I used it to study spinal feedback loops after tendon-transfer surgery, in collaboration with Oregon State University *(IEEE EMBC 2024, NextGen Scholar Award)*.

**Deep reinforcement learning for biomimetic control.** I co-developed a training paradigm in which deep RL agents learn to drive biologically realistic neuro-musculoskeletal systems *(bioRxiv, 2021)*, and helped study latent movement representations in motor cortex learned through RL *(SSRN preprint)*.

**Human EEG acquisition and decoding.** I designed and ran an EEG study end to end, with participant groups, wearable and wired acquisition, and a Python analysis pipeline. In it I assessed functional connectivity for episodic memory by decoding theta waves *(IJCINI 2018; IEEE ICCI\*CC 2017; ICOM, Hungary)*. I also built a gaze-based image-annotation interface *(IEEE SPCOM 2020)*.

**Physiological sensing in practice.** I built signal-processing and ML pipelines for wearable PPG and IMU sensors (heart rate, HRV, SpO₂, sleep), designed the data-collection studies, and modelled the resulting data statistically.

**Multimodal learning on noisy signals.** I design zero-shot, cross-lingual audio–visual models with calibrated decisions: 5th worldwide in the IEEE ICASSP 2027 FLAG Challenge, with [open-source code and checkpoints](https://huggingface.co/kapardi93/FLAG2027-FaceVoice-mkapardi). This is the kind of robust, cross-subject, cross-condition generalisation that BCI decoders also need.

---

## Publications

Full list: [Google Scholar](https://scholar.google.com/citations?user=YOUR_SCHOLAR_ID) · [ORCID](https://orcid.org/0000-0001-5412-4605) · [Scopus](https://www.scopus.com/authid/detail.uri?authorId=57200280774)

### Motor control, neuromechanics and computational neuroscience
1. **M. Kapardi**, M. V. Pithapuram, Y. M. Rangayyan, R. S. Iyengar, A. K. Singh, et al. *In-silico neuro musculoskeletal model reproduces the movement types obtained by spinal micro stimulation.* **Computer Methods and Programs in Biomedicine**, vol. 220, 106804, 2022. [[DOI]](https://doi.org/10.1016/j.cmpb.2022.106804)
2. **K. Mallampalli**, K. Sarathy, R. Balasubramanian, M. Raghavan. *Studying spinal feedback loops post tendon transfer surgery using the pincer grasp task: a neuro-musculoskeletal study using NEUROiD.* **IEEE EMBC**, 2024. [[DOI]](https://doi.org/10.1109/EMBC53108.2024.10782641) — *NextGen Scholar Award*
3. R. S. Iyengar, **K. Mallampalli**, A. K. Singh, et al. *The NEUROiD neuromusculoskeletal movement simulation platform.* In **Digital Human Modeling and Medicine**, pp. 161–197, Academic Press, 2023. (Book chapter)
4. R. S. Iyengar, **K. Mallampalli**, M. Raghavan. *A novel paradigm for deep reinforcement learning of biomimetic systems.* **bioRxiv**, 2021. [[DOI]](https://doi.org/10.1101/2021.03.28.437396)
5. **M. Kapardi**, et al. *Neuro-musculoskeletal upper limb in-silico as virtual patient.* **bioRxiv**, 2021. [[DOI]](https://doi.org/10.1101/2021.05.16.444298)
6. Y. M. Rangayyan, R. S. Iyengar, **K. Mallampalli**, A. K. Singh, K. Sarathy, M. Raghavan. *Generalisation is not an afterthought: exploring the latent movement representation in the motor cortex using reinforcement learning.* **SSRN** (preprint).

### Neural signals and human–machine interfaces
7. **M. Kapardi**, et al. *Functional connectivity assessment for episodic memory by decoding theta wave.* **International Journal of Cognitive Informatics and Natural Intelligence**, 12(2), 2018. [[DOI]](https://doi.org/10.4018/IJCINI.2018040102)
8. **M. Kapardi**, et al. *Functional connectivity assessment for episodic memory.* **IEEE ICCI\*CC**, 2017. [[DOI]](https://doi.org/10.1109/ICCI-CC.2017.8109759)
- **M. Kapardi**, et al. *[Title of EEG paper].* **ICOM**, Hungary, [year].
9. **M. Kapardi**, et al. *Tool for image annotation based on gaze.* **IEEE SPCOM**, 2020. [[DOI]](https://doi.org/10.1109/SPCOM50965.2020.9179496)
10. *Growth and development of the postsynaptic active region of an excitatory glutamatergic synapse: an integrated model.* **Frontiers in Neuroinformatics** (conference abstract), 2014.
11. *Morphological changes associated with the genesis and development of an excitatory glutamatergic synapse: an integrated framework model.* **Frontiers in Systems Neuroscience** (conference abstract), 2014.

### Machine learning and multimodal analysis
12. **M. Kapardi**, et al. *Forensic challenges in face manipulated videos.* **International Conference on Multimedia Analysis and Pattern Recognition (MAPR)**, 2025. [[DOI]](https://doi.org/10.1109/MAPR67746.2025.11134019)

---

## Open-Source Models

| Model | Description | Result |
|---|---|---|
| [FLAG2027-FaceVoice](https://huggingface.co/kapardi93/FLAG2027-FaceVoice-mkapardi) | Zero-shot, cross-lingual face–voice verification using 28 frozen encoders, contrastive (InfoNCE) two-tower heads and calibrated score fusion | Mean EER 19.69% (baseline 35.32%) · **5th worldwide**, IEEE ICASSP 2027 FLAG Challenge |
| [LongVQU-Eval](https://huggingface.co/kapardi93/LongVQU-Eval-mkapardi) | Long-term video understanding with calibrated vision-language model pipelines and LoRA adaptation | Test accuracy 0.583 · **6th**, IEEE SPS LongVQU-Eval Challenge 2026 |

---

## Honours and Awards

- **NextGen Scholar Award**, IEEE EMBC 2024
- **5th place worldwide**, FLAG Face–Voice Association Challenge, IEEE ICASSP 2027
- **6th place**, LongVQU-Eval Challenge, IEEE Signal Processing Society Challenge Program 2026
- **Summer school**, Max Planck Institute, Dresden, Germany
- **Top 10%**, IIT Kharagpur AI Programme

---

## Education

| Degree | Institution | Years |
|---|---|---|
| **PhD**, Biomedical Engineering (Computational Neuroscience) | Indian Institute of Technology Hyderabad · advisors: Dr. Mohan Raghavan, Dr. Kousik Sarathy Sridharan | 2017 – 2026 |
| **M.E.**, Medical Electronics | Sri Sivasubramaniya Nadar (SSN) College of Engineering, Chennai · thesis advisor: Dr. A. Kavitha | 2015 – 2017 |
| **B.E.**, Electrical and Electronics Engineering | Easwari Engineering College, Chennai | 2011 – 2015 |

---

## Technical Skills

**Neuroscience and simulation:** NEURON, OpenSim, OpenSim-RL, NEUROiD, neuro-musculoskeletal modelling, human EEG study design and acquisition (Emotiv wearable, RMS wired)
**Machine learning:** PyTorch, Stable-Baselines3, Hugging Face, TensorFlow, scikit-learn; deep reinforcement learning, sequence and state-space models, contrastive and multimodal learning, calibration, quantization, LoRA
**Signal processing:** EEG, PPG, IMU, time–frequency analysis, real-time pipelines
**Engineering:** Python, FastAPI, Docker, CI/CD, AWS, Azure, GCP, CUDA

---

## Contact

For research collaboration, please reach me through [LinkedIn](https://www.linkedin.com/in/mallampalli-kapardi-67585984/).
