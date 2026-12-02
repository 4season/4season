<p align="center">
  🇺🇸 English | 🇰🇷 <a href="./README.ko.md">한국어</a>
</p>

<h2 align="center">
  <em>"Finding structure in complex problems is an art."</em>
</h2>

<p align="center">
  Computer Engineering Undergraduate (graduating Feb 2027)<br>
  BCI · Brain Dynamics · Neurological and Psychiatric Disorders · Neuromodulation · Computational Modeling
</p>

<p align="center">
  <a href="https://junho.art"><img src="https://img.shields.io/badge/Website-junho.art-1f6feb?style=for-the-badge"/></a>
  <a href="mailto:junho@junho.art"><img src="https://img.shields.io/badge/Email-junho%40junho.art-6f42c1?style=for-the-badge"/></a>
</p>

---

## Hello, I'm Junho Heo 👋

I am a Computer Engineering undergraduate graduating in February 2027. I want to understand how changes in the external environment and internal state, as well as neurological and psychiatric disorders, affect brain dynamics. Beyond that, I want to explore from a computational perspective how pharmacological intervention and closed-loop neurostimulation can modulate disease-related changes in the nervous system.

Ultimately, I hope to become a researcher who uses biologically plausible computational models to connect phenomena across levels, from microscopic neural mechanisms to the pathophysiology of brain disorders, and validates them together with experimental data.

These questions began with my own experience of processing information differently across states of attention and arousal. I treat that experience as a source of research questions to be tested, not as scientific evidence.

## Research Interests

- Neural decoding and brain–computer interfaces (BCI)
- Environmental and internal-state changes and brain dynamics
- Neural dynamics of neurological and psychiatric disorders; computational psychiatry
- Modeling neural responses to pharmacological intervention (pharmacodynamics) (long-term interest)
- Closed-loop neurostimulation (long-term interest)
- Biologically plausible multiscale computational models (long-term interest)

## Current Research Experience

I am currently an undergraduate research trainee in the Brain–AI Interface Lab at Baekseok University. My current activities include:

- Decoding reach direction from M1 spikes with a cross-validated population vector ([Population-vector-decoding](https://github.com/Brain-AI-Interface-lab/Population-vector-decoding))
- Inspecting spike waveforms in Blackrock Central/BOSS and PCA-based spike sorting on lab training data
- Reviewing papers in computational neuroscience and neural data analysis
- Participating in journal discussions
- Learning foundational workflows for neural data preprocessing
- Contributing to early-stage research-question development and analysis-environment setup

## Questions I Am Curious About

I am still learning the foundations, but these are the questions that interest me:

- How changes in internal states such as arousal and attention alter the dynamics of neural circuits and brain networks
- Which microscopic neural mechanisms give rise to the altered dynamics seen in neurological and psychiatric disorders
- How drugs, acting at receptor and cellular levels, change circuit-level dynamics
- How closed-loop neurostimulation can estimate neural states in real time and modulate disease-related changes
- Whether phenomena at different levels (cells, circuits, networks, behavior) can be linked in one model and validated with experimental data

## Main Project

### [Population-vector-decoding](https://github.com/Brain-AI-Interface-lab/Population-vector-decoding)

<a href="https://github.com/Brain-AI-Interface-lab/Population-vector-decoding"><img src="https://raw.githubusercontent.com/Brain-AI-Interface-lab/Population-vector-decoding/main/outputs/population_vector/pv_direction_mean_tet.gif" width="380" align="right" alt="Population vectors for eight reach directions"/></a>

Directional tuning and population-vector decoding (Georgopoulos et al., 1982, 1986) applied to public monkey M1 reaching data (Flint et al., 2012), written in Julia.

- Cosine tuning fitted on per-direction mean rates; 34 of 82 units tuned (R² ≥ 0.7)
- Cross-validated population vector: median error 12° from the target (direction-averaged), 59% 8-way accuracy on single trials (chance 12.5%)
- Time-resolved analysis: the population vector grows about 100 ms before hand speed

<br clear="right"/>

## Selected Projects

### [TrendXiv](https://github.com/4season/TrendXiv)

A machine-learning pipeline for classifying short-term attention levels of approximately 82,000 arXiv computer-science papers. The project emphasizes temporal validation, data-leakage control, and analysis of model dependence on subject-category features.

### [ConvDDI](https://github.com/4season/ConvDDI)

A CNN-based pill-image classification pipeline linked to ingredient and contraindication databases for rule-based drug–drug interaction checking.

### [sobdm-project](https://github.com/4season/sobdm-project)

An MLP-based bus-arrival prediction project integrating operational, traffic, weather, and cyclic temporal features, with a focus on aligning independently collected data sources.

### [Magnolia](https://github.com/4season/Magnolia) (in progress)

An API server and Android application for processing notifications and forwarding them to KakaoTalk.

### Voice mind (in progress)

A machine-learning model for estimating depression risk from phonetic speech features.

### [zotero-reading-shelf](https://github.com/4season/zotero-reading-shelf)

An open-source Zotero 10 plugin that turns a paper collection into a reading planner, with reading order, reading-status tracking, and an Eisenhower (urgent/important) layout.

### [junho.art](https://github.com/4season/junho.art)

A responsive research portfolio website developed with HTML, CSS, and JavaScript, with automated GitHub project synchronization through the GraphQL API.

## Technical Foundation (Learning)

These are not skills I claim to have mastered; they are tools I am **learning** by using them in practice exercises and projects.

### Neural Data Analysis · BCI (learning through practice)

<p>
  <img src="https://img.shields.io/badge/Julia-9558B2?style=flat-square&logo=julia&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square"/>
</p>

- Learning directional tuning and population-vector decoding by implementing them in Julia on public monkey M1 data
- Learning PCA-based spike sorting by inspecting waveforms from practice recordings in Blackrock Central and BOSS
- Learning neural data analysis in MATLAB

### Machine Learning (learning through projects)

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow%2FKeras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
</p>

- PyTorch (ConvDDI), TensorFlow/Keras (sobdm-project), scikit-learn and Pandas (TrendXiv)

### Programming Languages

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
</p>

- Mainly using and learning: Python, Julia
- Used in projects: Go and Rust (Magnolia, TrendXiv), JavaScript (junho.art, Zotero plugin)
- Basic coursework/self-study: C/C++

### Development Tools

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=black"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Oracle%20Cloud-F80000?style=flat-square&logo=oracle&logoColor=white"/>
</p>

## Current Learning Goals

- Neural dynamics models (spiking neuron and neural population models)
- Dynamical systems theory and probabilistic modeling
- Computational models of reinforcement learning and decision-making
- Foundations of pharmacodynamic modeling
- Closed-loop control and real-time neural signal processing

## Contact

- Website: [junho.art](https://junho.art)
- Email: [junho@junho.art](mailto:junho@junho.art)
- ORCID: [0009-0004-8594-9000](https://orcid.org/0009-0004-8594-9000)
