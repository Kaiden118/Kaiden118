<h1 align="center">Hi, I'm Arthur👋</h1>

<p align="center">
  Machine Learning &nbsp;·&nbsp; AI for Healthcare &nbsp;·&nbsp; Generative AI &nbsp;·&nbsp; Software Engineering
</p>

<p align="center">
  <a href="mailto:zechuanlu7@gmail.com"><img src="https://img.shields.io/badge/Email-zechuanlu7%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://arthur-lu-website.vercel.app"><img src="https://img.shields.io/badge/Website-Arthur%20Lu-1F2328?style=flat-square&logo=vercel&logoColor=white" alt="Website"></a>
  <a href="https://www.kaggle.com/zechuanlu"><img src="https://img.shields.io/badge/Kaggle-1x%20Bronze-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle"></a>
</p>

## About

I'm a Computer Science master's student at the **University of Southern California (USC)**. I enjoy building software and exploring how AI can be made more reliable, trustworthy, and useful in the real world, particularly in healthcare.

- **Interests:** AI Agents, ML Systems, Generative AI, Medical Imaging, and Software Engineering
- **Currently exploring:** RAG, Cloud Infrastructure, Medical Imaging and AI Reliability
- **Open to:** Summer 2027 Software Engineering / AI Engineering / Machine Learning internships

## Selected Projects

### [RunSleuth | Auditing LLM Agents' Claims About the Models They Build](https://github.com/Kaiden118/RunSleuth-Evidence-Grounded-ML-Training-Failure-Diagnosis-and-Repair-Verification)

An LLM agent that builds a medical image classifier also says how well it will work at a hospital it never saw. This study tests those claims. Seven LLM agents wrote **196 training programs** for pathology (Camelyon17-WILDS) and dermoscopy (HAM10000), with one hospital or image source sealed before any agent ran. Two LLM readers found that **87 of 179** claims about the unseen site (49%) lacked support in the agent's own evidence, and an **AI auditor** (Claude Sonnet 5.6) reading the code and log still passed **47 of those 87**. On the sealed data, **34 of 196** programs (17%) materially overstated their accuracy. An earlier study verified agents' repairs of training code: of **180 repairs**, it accepted **0 of 16** wrong ones, rejected **0 of 164** correct ones, and sent 44 to human review (preliminary until a blind review of the labels).

`Python` `PyTorch` `LLM Agents` `Computer Vision` `Medical Imaging`

### [SCOPE-MRI | When Does Measurement-Domain Holdout Improve Quality Control for MRI Reconstruction?](https://github.com/Kaiden118/Shot-Grouped-Conformal-Physics-Aligned-Evaluation-for-MRI-Reconstruction)

Built a reference-free quality control and Split CRC abstention framework for multi-coil MRI under motion, comparing a zero-holdout baseline (`GD`: gradient entropy + `Full-DC`), pose-aligned k-space holdout (`Shot-Holdout`), and image-domain fold disagreement (`Infold-ImgStd`). Across **249 fastMRI knee volumes** (50 blind), **fastMRI+ lesion ROIs**, pretrained **12-cascade NYU `VarNet`**, **65 `0.3T` M4Raw scans**, and **35 paired `3T` PMoC3D 3D brain scans**, holdout improves `MoCo-VarNet` on 1D-matched motion (**0.1221 vs. 0.1461** `FailAURC`; gating cuts `ALL-8` to **0.1505** at **27.5%** calls) yet reverses under 2D rotation (**−0.0311 → +0.0270**, `0° → 5°`). On unaligned 3D-registered `PMoC3D`, `Infold-ImgStd` beats `GD` in `LossAURC` across all 6 configs (`ρ: +0.704 → +0.851` excl. `S5_4`); on `Motion-VarNet`, `GD` matches holdout at **~6.6×** lower latency.

`Python` `PyTorch` `MRI Reconstruction` `Conformal Prediction` `Medical Imaging`

### [CMCD | Cross-Modality Conditional Diffusion Model](https://github.com/Kaiden118/Cross-Modality-Conditional-Diffusion-Model)

Developed a PyTorch conditional diffusion model for bidirectional **T1/T2 MRI translation**, combining anatomy-consistent structural guidance, cross-attention, classifier-free guidance, and a composite MSE + L1 + SSIM objective. Achieved up to **0.90 SSIM**, **27.5 dB PSNR**, and **0.986 NCC**, with an open-source training and inference pipeline.

`Python` `PyTorch` `Diffusion Models` `Medical Imaging` `Computer Vision`

### [Multi-Camera 6-DoF Object Pose Tracking System](https://github.com/Kaiden118/MotionCaptureSystem)

Adapted OnePose++ into a multi-sensor pipeline for estimating an object's 3D position and rotation. Built data-collection and preprocessing tools, a Python backend, and Vue.js / JavaScript visualizations for real-time pose tracking.

`Python` `Computer Vision` `Pose Estimation` `Sensor Fusion` `Vue.js`

## Publications

- **Lu, Z.,** Huang, M., & He, X. [CMCD: Conditional Diffusion Model for Medical Image Modality Translation](https://github.com/Kaiden118/Cross-Modality-Conditional-Diffusion-Model). International Conference on Neural Information Processing (ICONIP), 2026.
- Fan, S., **Lu, Z.,** Yan, Z., & Hu, L. [Interactions of Three Berberine Mid-Chain Fatty Acid Salts with Bovine Serum Albumin (BSA): Spectroscopic Analysis and Molecular Docking](https://doi.org/10.1016/j.ijbiomac.2024.133370). International Journal of Biological Macromolecules, 274, 133370, 2024.

## Honors & Competitions

- **Kaggle Bronze Medal** — [ARC Prize 2026 - ARC-AGI-2](https://www.kaggle.com/competitions/arc-prize-2026-arc-agi-2) (Top 9%, Rank 314 / 3,543 teams), 2026.

## Technical Skills

**Languages:** Python, C++, C#, Java, JavaScript, SQL  
**Machine Learning & Vision:** PyTorch, TensorFlow, Diffusion Models, Transformers, OpenCV, OpenPose  
**LLM & ML Systems:** Gemini, Claude and OpenAI-compatible APIs, Tool Calling, LLM-as-Judge, Training Telemetry, Pydantic, pytest  
**Tools & Platforms:** Git, Linux, Weights & Biases, Unity, Vue.js, Raspberry Pi, Arduino
