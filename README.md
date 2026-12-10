![Ravindranath Sedidi — Applied AI Research, ML Systems and Statistical Evaluation](assets/profile-banner.png)

# Ravindranath Sedidi

### Applied AI Research · ML Systems · Statistical Evaluation

I'm an **M.S. Applied Data Science student at UMBC** with seven years of prior industry experience, including leadership as a Lead Data Scientist. My work connects applied AI research, statistical evaluation, and ML systems—from experiments with randomized algorithms to computer vision on NVIDIA Jetson.

I'm pursuing **applied AI research and research engineering opportunities**, with related interests in applied scientist and ML engineering roles. I bring a combination of industry delivery, technical leadership, and hands-on graduate research.

[LinkedIn](https://www.linkedin.com/in/ravindranath-sedidi-21bb88317/) · [Email](mailto:ravindra1597@gmail.com)

[Selected work](#selected-work) · [Research](#research) · [Experience](#experience) · [Skills](#technical-skills) · [Education](#education)

---

## Selected work

### [PCB Edge Inspection](https://github.com/ravindra1597/pcb-edge-inspection)

**Computer vision from model training to edge deployment.** Built a PCB defect-inspection prototype around YOLOv8n, a FastAPI service, and a browser dashboard with image upload and camera capture. The system runs on NVIDIA Jetson Orin Nano with a TensorRT FP16 inference engine and Docker deployment.

The project also investigates what the evaluation actually measures: an audit identified overlap between training and test boards, leading to a separate unseen-board evaluation. Image-quality checks, temporal detection confirmation, and explicit uncertainty handling connect model predictions to application decisions. Real-camera accuracy remains unvalidated, and automatic PASS decisions are disabled by default.

`Python` · `YOLOv8n` · `FastAPI` · `TensorRT` · `NVIDIA Jetson` · `Docker`

[Explore the system and evaluation](https://github.com/ravindra1597/pcb-edge-inspection)

### DPTiny — deep-learning framework contributions

**Working with model internals.** Proposed extensions to [3dimaging's DPTiny](https://github.com/3dimaging/DPTiny), an educational deep-learning framework:

- **[Dilated convolution — PR #18](https://github.com/3dimaging/DPTiny/pull/18):** effective kernel dimensions, dilated forward and backward indexing, parameter validation, and updated CNN examples.
- **[Fashion-MNIST support — PR #1](https://github.com/3dimaging/DPTiny/pull/1):** cached downloads, interrupted-download handling, IDX parsing and validation, and a CNN training example. Developed as coursework.

Both are **open, unmerged contributions**. The framework is upstream work; these links lead directly to my proposed changes rather than the fork's default branch.

`Python` · `NumPy` · `Automatic differentiation` · `Convolution` · `Dataset pipelines`

### [CEEWS — Cardiac Event Early Warning System](https://github.com/ravindra1597/ceews)

**A healthcare-oriented AI application prototype.** Built a simulated multi-patient dashboard with explainable heuristic risk scoring, a prioritized triage queue, Gemini-generated assessments, and Firestore incident history. A solo project for the hackUMBC Mini Hackathon.

This demonstrates application design and AI integration using simulated telemetry. It is a proof of concept, not a clinically validated prediction system.

`React` · `JavaScript` · `Vite` · `Tailwind CSS` · `Gemini` · `Firebase`

[Explore the application and screenshot](https://github.com/ravindra1597/ceews)

**Additional ML coursework:** [Predictive Discounting Engine](https://github.com/ravindra1597/Predictive-Discounting-Engine) — e-commerce purchase-intent classification with preprocessing pipelines, cross-validation, ensemble models, and probability-threshold exploration.

## Research

- **Randomness in machine learning:** studying quantum versus pseudo-random number generation in randomized ML algorithms, with controlled experiments, equivalence testing, Bayesian evidence, and power analysis. Ongoing research and manuscript work at UMBC under Dr. Ajinkya Borle.
- **Healthcare predictive modeling:** collaborative research into nursing-home closures, combining longitudinal data analysis with predictive modeling.

**Published work:** Lead author, *Key Exchange Protocols for Secure Device-to-Device (D2D) Communication in 5G*, IEEE Wireless Days, 2016, from undergraduate research at IIT Hyderabad.

## Experience

**Invincible Tech Systems · August 2017–July 2024**  
Progressed into Lead Data Scientist responsibilities, leading a team of 10+ and helping deliver enterprise ML pipelines. My work included predictive modeling, scalable data processing, model deployment, LLM fine-tuning, and technical training for clients and team members.

That experience informs my current focus: connecting careful experimentation with systems that people can use and evaluate.

## Technical skills

**Demonstrated in public projects:** Python, NumPy, pandas, scikit-learn, PyTorch, Ultralytics YOLO, FastAPI, Docker, TensorRT, NVIDIA Jetson, React, and Firebase.

**Industry experience:** SQL, Apache Spark/MLlib, PEFT/LoRA, LangGraph, LlamaIndex, retrieval-augmented generation, and ML deployment and monitoring.

**Research methods:** hypothesis testing, effect-size estimation, TOST equivalence testing, Bayesian inference, experimental design, and statistical power analysis.

## Education

- **UMBC — M.S. Applied Data Science**, expected May 2027 · GPA: 4.0/4.0.
- **IIT Hyderabad — B.Tech Electrical Engineering**, 2017.
- **Radboud University — Quantum in Summer**, 2017.

Recognition includes an IEEE Research Travel Grant and Regional Winner / National Finalist honors in the ARM/ATMEL Creative Design Challenge.

---

**Current focus:** applied AI research, reliable evaluation, edge AI, and healthcare applications.  
For research and engineering opportunities: [LinkedIn](https://www.linkedin.com/in/ravindranath-sedidi-21bb88317/) · [ravindra1597@gmail.com](mailto:ravindra1597@gmail.com).
