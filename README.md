<div align="center">

<h1>CaLM</h1>
<h3>A Couinaud-aware Liver Model via Global–Regional Factorization and Multi-Landmark Perihepatic Control</h3>

Duojie Chen<sup>1</sup>, Yunhao Liu<sup>1</sup>, Junhan Liu<sup>1</sup>, Yufei Xu<sup>1</sup>, Jing Zhang<sup>1,†</sup>

<sup>1</sup> School of Computer Science, Wuhan University, Wuhan, China

<sup>†</sup> Corresponding author

<div align="center" style="display: flex; justify-content: center; align-items: center;">
  <a href='https://arxiv.org/abs/2612.17501' style="margin: 0 2px;">
    <img src='https://img.shields.io/badge/arXiv-2612.17501-grey?style=flat&logo=arXiv&logoColor=red' alt='arxiv'>
  </a>
  <a href='https://github.com/MiliLab/CaLM' style="margin: 0 2px;">
    <img src='https://img.shields.io/badge/GitHub-Repo-blue?style=flat&logo=GitHub' alt='GitHub'>
  </a>
  <a href="LICENSE" style="margin: 0 2px;">
    <img src="https://img.shields.io/badge/License-MIT-lightgrey.svg" alt='license'>
  </a>
  <a href="https://www.python.org/" style="margin: 0 2px;">
    <img src="https://img.shields.io/badge/Python-3.8%2B-blue" alt='python'>
  </a>
</div>

</div>

<p align="center">
  <a href="#-updates">Updates</a> |
  <a href="#-abstract">Abstract</a> |
  <a href="#-introduction">Introduction</a> |
  <a href="#-method-overview">Method</a> |
  <a href="#-sa-dmr-couinaud-aware-topology-transfer">SA-DMR</a> |
  <a href="#-calm-liver-globalregionalresidual-factorization">CaLM-Liver</a> |
  <a href="#-observation-conditioned-posterior-inference">Posterior</a> |
  <a href="#-multi-landmark-perihepatic-control">Perihepatic</a> |
  <a href="#-main-results">Results</a> |
  <a href="#-getting-started">Usage</a> |
  <a href="#-citation">Citation</a>
</p>

---

## 🔥 Updates

- **[2026.12]** 📄 Paper released on arXiv: [arXiv:2612.17501](https://arxiv.org/abs/2612.17501).
- **[2026.12]** 🗂️ Repository created with overview, method figures, and results. Code and pretrained bases will follow.

---

## 📖 Abstract

Intraoperative guidance and robotic perception require an up-to-date model of the patient's entire liver, yet only part of its surface is typically observed during surgery. Inconsistent anatomical correspondence across patients makes segment-specific variation difficult to learn, while coupled shape parameters make it difficult to fit an observed segment without deforming its neighbors. We introduce CaLM (Couinaud-aware Liver Model), a liver-centered parametric anatomy model for whole-liver reconstruction and independent control of individual Couinaud segments. Semantic-aware deformable mesh registration (SA-DMR) establishes a shared mesh topology with consistent Couinaud labels across patients. On this mesh, CaLM first learns deformation modes confined to individual segments, then models global shape and residual detail from the remaining variation. CaLM represents vessel and bone poses relative to the liver and models gallbladder attachment separately from intrinsic shape. A joint population prior captures correlations among liver shape parameters to infer unobserved anatomy from sparse observations. On CT-derived surfaces from 1,323 held-out patients, with 10% of vertices observed, the joint prior achieves an RMSE of 5.06 mm in unobserved regions, compared with 10.32 mm for a diagonal prior. For targeted updates, fitting only the seven parameters of a selected segment reduces its RMSE from 10.31 mm for the unadjusted template to 4.72 mm while leaving all vertices outside that segment fixed. With 150 shape parameters in each model, full-surface RMSE is 2.57 mm for CaLM and 2.33 mm for whole-liver PCA.

<div align="center">
  <img src="assets/fig1-sparse-updates.png" alt="Updating a liver shape model from sparse observations" width="70%">
  <p><em>Figure 1. Updating a learned liver shape model from sparse observations (red dots): full-liver propagation, separate perihepatic update, and a local rollback that is withdrawn in the far field.</em></p>
</div>

---

## 🌞 Introduction

Patient-specific liver models provide an anatomical reference for surgical planning, image guidance, and robotic perception. During surgery, guidance relies on an up-to-date model of the **whole** liver, yet the available observations are often limited to a surface patch or a few ultrasound slices. Two obstacles have kept existing statistical liver models from serving this role.

**No consistent anatomical correspondence.** The Couinaud scheme divides the liver into eight functional segments according to their vascular anatomy, and clinicians use it as the reference for planning resections. Directly reconstructed patient surfaces share neither a mesh topology nor a vertexwise segment identity, so how a given segment varies across patients cannot be learned from them. Registration fixes surface alignment, but matched points may still land on *different* Couinaud segments.

**Coupled shape parameters.** A whole-liver shape mode that explains an observed segment also reaches across segment boundaries. Fitting the observation therefore deforms its neighbors, which makes local correction impossible: there is no way to adjust one segment and keep the rest of the liver fixed.

**CaLM** is built around this distinction. Segment-specific deformation modes decide *which vertices a correction can move*; a joint population prior decides *how much one region can inform another*. A shared Couinaud-labelled template (**SA-DMR**) puts every patient in the same vertex space, **CaLM-Liver** factorizes shape into segment, global, and residual blocks that are orthogonal under the mesh mass matrix, and role-specific perihepatic states give vessels, bones, and the gallbladder their own parameters relative to the liver.

Our contributions are threefold:

- **CaLM**, a liver-centered parametric model that first learns deformation modes confined to individual Couinaud segments, then models global liver shape and residual detail from the remaining variation. With 150 shape parameters in each model, full-surface RMSE is 2.57 mm for CaLM and 2.33 mm for whole-liver PCA.
- **A joint population prior** for estimating unobserved liver shape from sparse observations. With 10% of surface vertices observed, RMSE in unobserved regions is 5.06 mm with the joint prior and 10.32 mm with a diagonal prior. A targeted update fits only the selected segment's seven coefficients, reduces its RMSE from 10.31 mm to 4.72 mm, and leaves every vertex outside that segment fixed.
- **SA-DMR**, which fits a common Couinaud-labelled template to CT-derived liver surfaces, producing a cohort of 8,481 meshes with shared topology and vertex labels. On the 1,000-case registration benchmark, Couinaud label agreement is 84.72% with SA-DMR and 81.31% with geometry-only registration.

### At a Glance

| Item | Description |
| :--- | :--- |
| **Input** | Partial liver surface (e.g. 10% of vertices, or simulated ultrasound-like slices) with optional perihepatic observations |
| **Core Output** | Complete liver mesh, per-segment shape coefficients, liver-relative poses for perihepatic structures |
| **Shape Budget** | **150** coefficients = **56** segment + **50** global + **44** residual |
| **Correspondence** | **8,481** registered meshes sharing one fixed-topology, Couinaud-labelled template |
| **Cohort** | **6,168** training / **1,323** patient-held-out cases (patient-level splits) |
| **Local Control** | Editing one segment moves **0.00 mm** outside it |
| **Sparse Completion** | **5.06 mm** RMSE in unobserved regions from **10%** observed vertices |
| **Reconstruction** | **2.57 mm** full-surface RMSE at 150D, versus **2.33 mm** for unconstrained whole-liver PCA |

---

## 🧠 Method Overview

CaLM is organized around one shared host: a Couinaud-labelled template that every patient's liver is registered to. Everything else — shape factorization, posterior inference, and perihepatic control — is defined on that host.

<div align="center">
  <img src="assets/fig2-overview.png" alt="CaLM overview" width="100%">
  <p><em>Figure 2. Why existing liver models fall short (a–d) and how CaLM decomposes the liver into global, regional (Couinaud) and residual shape, with separate perihepatic context and gallbladder states.</em></p>
</div>

| Module | Core Question | Input | Output | Key Capability |
| :--- | :--- | :--- | :--- | :--- |
| **SA-DMR** | How do all patients share one mesh? | CT surface + Couinaud masks | Fixed-topology, labelled template fit | Staged, quality-checked semantic topology transfer |
| **CaLM-Liver** | How is shape disentangled? | Labelled mesh cohort | 56 + 50 + 44 coefficients | Global–regional–residual factorization with $M_3$-orthogonality |
| **Joint Prior** | How is unseen anatomy inferred? | Sparse vertices / slices | Conditional mean over remaining blocks | Cross-block covariance in a joint Gaussian prior |
| **Perihepatic States** | How is surrounding anatomy controlled? | Partial structure observations | 6-DoF poses, GB attachment and shape | Role-specific parameters, zero non-target drift |

CaLM is **not** a segmentation network and **not** a registration-only pipeline. It is a parametric anatomical prior: geometry is produced by an explicit forward model, so every update is attributable to a parameter block and reversible by restoring that block.

---

## 🧩 SA-DMR: Couinaud-Aware Topology Transfer

SA-DMR fits a canonical liver mesh $\mathcal{T}=(\bar{\mathbf V}_0, \mathbf F, \boldsymbol{\ell})$ — fixed vertices, fixed triangulation, and a per-vertex Couinaud label $\boldsymbol{\ell}\in\{1,\ldots,8\}^N$ — to each patient's CT-derived surface. The label is what geometry-only registration cannot preserve: a vertex may sit close to the target surface while having crossed into a neighbouring segment.

The pipeline is a chain of **accepted** updates:

```
coarse (rigid ICP) → geo (LDSM-style deformable fit) → sem (Couinaud topology transfer) → polish (local residual)
```

The semantic stage samples the volumetric Couinaud masks along the local inward surface normal into per-point segment probabilities, so an interior vertex matches only within its own segment and a boundary vertex only to the corresponding boundary. Each update is accepted only if both the surface fit and mesh quality remain valid.

<div align="center">
  <img src="assets/fig3-pipeline-comparison.png" alt="CaLM pipeline comparison" width="100%">
  <p><em>Figure 3. From CT to a controllable model: target Couinaud segments, geometry-only LDSM registration, SA-DMR topology transfer, global-PCA reconstruction, and the full CaLM reconstruction with the gallbladder state.</em></p>
</div>

---

## 🧬 CaLM-Liver: Global–Regional–Residual Factorization

A patient's liver state is $\Theta_L = (\boldsymbol{\eta}, \boldsymbol{\beta}_g, \boldsymbol{\zeta})$, and the canonical surface is generated by

$$\mathbf{V}_L^{\mathrm{can}} = \bar{\mathbf{V}}_L + B_g\boldsymbol{\beta}_g + \sum_{r=1}^{8} B_{\mathrm{Couinaud},r}\,\boldsymbol{\eta}_r + B_{\mathrm{res}}^{\perp}\boldsymbol{\zeta}.$$

- **Segment block** $B_{\mathrm{Couinaud},r}$ is nonzero **only** on vertices labelled $r$ — 7 coefficients per segment, 56 in total, and 80.1% of the cohort's shape variance.
- **Global block** $B_g$ (50 coefficients) carries diffuse whole-liver morphology; no column may concentrate on a single segment.
- **Residual block** $B_{\mathrm{res}}^{\perp}$ (44 coefficients) restores the geometry left unexplained by the first two groups.

Segment modes are learned **first**, then the global basis from what remains — the reverse order absorbs shared variation into the global modes and leaves the segment blocks with only 11.9% of the variance. The three subspaces are mutually orthogonal under $M_3 = M \otimes I_3$ (maximum cross-Gram residual $1.3\times10^{-16}$), so every displacement has a unique, reversible decomposition.

<div align="center">
  <img src="assets/fig4-segment-control.png" alt="Couinaud-local control edits" width="100%">
  <p><em>Figure 4. Sweeping one segment's control group from −8σ to +8σ: only that segment's surface moves; the highlighted surface is the segment owner.</em></p>
</div>

---

## 🔗 Observation-Conditioned Posterior Inference

Several whole-liver shapes agree with the same observed patch, so CaLM learns how the coefficient blocks covary across patients and fits a joint Gaussian prior $\mathcal{N}(\boldsymbol{\mu}, \Sigma)$. Observing one block lets the conditional mean

$$\widehat{\boldsymbol{\theta}}_u = \boldsymbol{\mu}_u + \Sigma_{uo}\Sigma_{oo}^{-1}(\widehat{\boldsymbol{\theta}}_o - \boldsymbol{\mu}_o)$$

move the **unobserved** blocks: a block with zero covariance to everything fitted stays at its population mean.

<div align="center">
  <img src="assets/fig5-posterior-rollback.png" alt="Posterior completion and local rollback" width="60%">
  <p><em>Figure 5. Posterior completion error (top) and S5-only update displacement (bottom) on a held-out case across five observation rounds.</em></p>
</div>

Because the segment modes vanish outside their support, the same machinery gives two different behaviours on purpose:

- **Whole-liver completion** — keep the joint update; cross-block covariance propagates an S5/S6 observation into S7.
- **Targeted correction** — keep only the selected segment's increment and restore every other coefficient; displacement outside that segment is exactly zero.

---

## 🫀 Multi-Landmark Perihepatic Control

CaLM gives each surrounding structure its own parameters relative to the liver, instead of sharing latents with it: the context set $\mathcal{C}$ = portal vein (PV), inferior vena cava (IVC), ribs R8/R9, and vertebrae T10/T12 each carry a six-dimensional pose residual anchored to the liver host, while the gallbladder splits into an **attachment** state ($\Theta_{\mathrm{GB}}^{\mathrm{att}}$) and an **intrinsic shape** state ($\Theta_{\mathrm{GB}}^{\mathrm{shape}}$).

<div align="center">
  <img src="assets/fig6-perihepatic.png" alt="Perihepatic context module" width="85%">
  <p><em>Figure 6. Perihepatic context (T12 example): ground truth, liver-relative prior pose, and posterior update. Only the observed module moves.</em></p>
</div>

---

## 🏆 Main Results

### Comparison with Existing Liver Shape Models

| Model family | Segment-level control | Consistent Couinaud correspondence | Sparse-observation completion | Perihepatic parameters |
| :--- | :---: | :---: | :---: | :---: |
| Whole-liver PCA | ❌ Modes span boundaries | ❌ | ✅ | ❌ |
| Multi-organ SSM (shared latents) | ❌ Fitting one organ moves another | ⚠️ Partial | ⚠️ | ⚠️ Shared |
| Geometry-only registration + SSM | ❌ | ❌ Labels not preserved | ✅ | ❌ |
| **CaLM (Ours)** | **✅ 7 params per segment, 0 leak** | **✅ SA-DMR** | **✅ Joint prior** | **✅ Per-structure states** |

### SA-DMR Benchmark (1,000 strict-clean CT cases)

| Method | ASSD ↓ | HD95 ↓ | HD95$_{p90}$ ↓ | TS$_{p95}$ ↓ | Sem. ↑ | >15 / >20 mm |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Affine | 5.284 | 18.943 | 28.885 | 18.634 | 0.8036 | 668 / 324 |
| LDSM-style | 2.295 | 12.397 | 21.989 | 12.393 | 0.8131 | 241 / 124 |
| LDSM-style + coverage | 2.258 | 12.251 | 21.750 | 12.247 | 0.8131 | 234 / 122 |
| **SA-DMR (Ours)** | **1.714** | **7.950** | **12.167** | **7.947** | **0.8472** | **45 / 16** |

Couinaud-aware supervision does not trade geometry for labels: relative to the strongest geometry-only baseline, SA-DMR improves surface agreement, the worst-case and coverage tails, and exterior Couinaud consistency **jointly**.

### Complete-Surface Reconstruction (1,323 held-out patients, mass-weighted per-case RMSE in mm)

| Model decomposition | Dim. | Full RMSE ↓ | Median ↓ | Max ↓ |
| :--- | ---: | ---: | ---: | ---: |
| Global-PCA $B_g$ | 50 | 2.9106 | 2.8385 | 5.1689 |
| Global + Residual-PCA $B_g + B_{\mathrm{res}}$ | 150 | **2.3324** | **2.2800** | **4.0651** |
| **CaLM-Liver** $B_{\mathrm{Couinaud}} \oplus B_g \oplus B_{\mathrm{res}\perp}$ | 150 | 2.5673 | 2.5037 | 4.2788 |

CaLM-Liver stays within **0.24 mm** of unconstrained whole-liver PCA at the same 150D budget — while its 56 segment modes vanish outside their own segments.

### Sparse-Observation Completion and Local Control (1,323 held-out patients)

| Setting | Metric | Result |
| :--- | :--- | :--- |
| 10% of vertices observed | Unobserved-region RMSE | **5.06 mm** (joint prior) vs **10.32 mm** (diagonal) |
| Five rounds of slice observations | Hidden-region RMSE | **4.53 mm** (joint prior) vs **6.17 mm** (cross-block covariance removed) |
| Single-segment fit (7 params) | Segment RMSE | **10.31 mm** → **4.72 mm** |
| Single-segment fit (7 params) | Displacement outside segment | **0.00 mm** (8.4 × 10⁻¹⁷ mm) |
| Best 7D PCA subspace, same edit | Displacement outside segment | 0.23 mm mean, up to 2.78 mm |

### Perihepatic Companion States (1,661 held-out cases)

| Structure / Setting | Metric | Result |
| :--- | :--- | :--- |
| IVC pose fit | Surface error | **11.48 mm** → **5.76 mm** |
| Rib R9 pose fit | Surface error | **22.43 mm** → **4.71 mm** |
| Vertebra T12 pose fit | Surface error | **12.75 mm** → **3.02 mm** |
| GB, $K=8$ points | Chamfer distance | **7.05 mm** (12.38 mm liver-only, 12.91 mm mean pose) |
| GB, $K=32$ / $K=128$ | Chamfer distance | **5.00 mm** / **3.07 mm** |
| GB, full surface | Chamfer distance | **1.84 mm** |
| Non-target drift during all fits | Displacement | **0** |

### Additional Findings

- **Orthogonality is real, not cosmetic.** The maximum cross-Gram residual between the three subspaces is $1.3\times10^{-16}$; each segment basis produces $8.4\times10^{-17}$ mm of displacement outside its own segment.
- **Learning order matters.** A global-first basis absorbs shared variation and leaves only 11.9% of the variance for the segment blocks; learning segments first reserves 80.1%.
- **Segment coefficients carry the work.** Across the five-round protocol, the 56 segment coefficients hold 72.6% of the displacement energy and deliver 85.9% of the error reduction.
- **Shared latents are the problem.** A BOSS-like liver–gallbladder model reaches 4.32 mm GB RMSE but displaces the liver by **14.01 mm** RMS (95th percentile, 22.67 mm) — the exact coupling CaLM removes.
- **Attachment follows the host.** Under a 12 mm non-rigid liver deformation, attachment drift is 2.93 mm with a surface attachment versus 13.86 mm when placement is fixed in world coordinates.

---

## 📦 Release Plan

- [x] Repository overview, method figures, and result tables.
- [x] [arXiv version of the paper](https://arxiv.org/abs/2612.17501).
- [ ] Couinaud-labelled template mesh with per-vertex segment labels.
- [ ] Learned bases for the segment, global, and residual blocks, plus the joint population prior.
- [ ] SA-DMR registration of the template to new CT-derived surfaces.
- [ ] Posterior inference from sparse vertices and simulated ultrasound-like slices.
- [ ] Liver-relative perihepatic state fitting (PV, IVC, R8/R9, T10/T12) and the gallbladder companion state.

---

## 🔨 Getting Started

Coming soon...

The code and model will be made publicly available at **[github.com/MiliLab/CaLM](https://github.com/MiliLab/CaLM)**. In the meantime, the paper's supplementary material covers the data pipeline, preprocessing, hyperparameters, and hardware used for all numbers reported above.

---

## ⭐ Citation

If you find **CaLM** helpful, please give us a ⭐ and cite it as follows:

```bibtex
@misc{chen2026calm,
  title={CaLM: A Couinaud-aware Liver Model via Global-Regional Factorization and Multi-Landmark Perihepatic Control},
  author={Duojie Chen and Yunhao Liu and Junhan Liu and Yufei Xu and Jing Zhang},
  year={2026},
  eprint={2612.17501},
  archivePrefix={arXiv},
  primaryClass={eess.IV},
  url={https://arxiv.org/abs/2612.17501}
}
```

---

## 🎺 Statement

For any questions, please open an issue in this repository or contact the authors at the School of Computer Science, Wuhan University.

---

## 💖 Acknowledgement

The CT cohorts used in this work are derived from **AbdomenAtlas** and **TotalSegmentator**, which also provides the segmentation tool for organ and Couinaud masks. We thank both teams for making their data and tools publicly available.
