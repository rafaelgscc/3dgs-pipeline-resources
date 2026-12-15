---
title: PPGI/UnB Selection (Edital 07/2026) & Research Proposal
date: 2026-12-15
tags:
  - 3dgs
  - msc-research
  - ppgi-unb
  - research-proposal
  - mpeg-gsc
  - 3dgs-qa
status: in-progress
---

# PPGI/UnB Selection (Edital 07/2026) & Research Proposal

> [!info] Selection Target
> **Program:** Programa de Pós-Graduação em Informática (PPGI) — Universidade de Brasília (UnB)
> **Notice:** Edital PPGI nº 07/2026 (2027/1 intake — M.Sc. Academic)
> **Research Line:** Sistemas de Computação
> **Research Area:** Visão Computacional e Processamento Multimídia (1 M.Sc. seat)

---

## Key Deadlines & Rules (Edital 07/2026)

| Milestone | Date / Time | Notes |
| :--- | :--- | :--- |
| **SIGAA Registration** | 2026-11-16 to **2026-12-23 (18:00)** | No document resubmission after deadline |
| **Preliminary Homologation** | 2027-01-11 *(tentative)* | Appeals: 2027-01-12 to 2027-01-13 |
| **Final Homologation** | 2027-01-20 *(tentative)* | — |
| **Preliminary Result** | 2027-02-12 *(tentative)* | Appeals: 2027-02-15 to 2027-02-16 |
| **Final Result** | 2027-02-19 *(tentative)* | — |
| **Enrollment Confirmation** | **2027-02-22 to 2027-02-23 (18:00)** | Mandatory via e-mail (failure disqualifies) |

### Critical Compliance Rules
- **Stage weights (M.Sc.):** Academic Performance (**5**, eliminatory), Pre-Project (**3**, eliminatory, min. 6.0), Curriculum (**2**, classificatory); minimum final score **5.0**.
- **Item 3.7.9.b (Eliminatory trap):** Choose **either** Undergraduate Transcript calculation **or** POSCOMP (2021–2026) — never fill/submit both criteria simultaneously.
- **Item 4.2.2 (Pre-Project format):** A4, single column, Times New Roman 12pt, 1.5 line spacing, **max 4 pages** for M.Sc. (excluding Anexo 2 cover, *including* references and any supplementary material), strict anonymity after the cover page.
- **Item 4.2.2.a (Authorship & AI):** Pre-project must be original and authored exclusively by the candidate; AI tools are permitted strictly for mechanical spelling/grammar review and formatting.
- **Anexo 3 (Recommendation Letter):** Confirmed not scored and not listed among mandatory registration documents (Item 3.7).

---

## Progress Log — 2026-12-14 to 2026-12-15

### 1. Edital Analysis & Proposal Template Setup
- Reviewed the full **Edital PPGI/UnB nº 07/2026** and compared requirements against three reference pre-projects.
- Created a compliant LaTeX template (`main.tex`) following Anexo 2 cover layout, Times 12pt (`newtxtext`), 1.5 line spacing, clean PDF metadata (`pdfauthor={}`), and 4-semester M.Sc. schedule table.
- Added the official high-resolution UnB emblem (`logo_unb.png`) to the repository for the cover header.

### 2. Pre-Project Sections Drafted & Reviewed
All mandatory sections required by Item 4.2.2 have been drafted by the candidate and reviewed for grammar, punctuation, consistency, and LaTeX formatting:
1. **Introduction:** Positioned 3DGS vs. NeRF (explicit Gaussians + GPU rasterization), highlighted memory/storage overhead, linked to **MPEG-I GSC**, and framed the compression investigation problem.
2. **Justification:** Connected 3DGS potential (XR, digital twins, web, mobile) with storage bottlenecks, native 3DGS artifacts (*needle-like*, *floaters*, *popping*, *cloud-like blur*), limitations of 2D render-domain metrics (PSNR/SSIM), subjective benchmarks (`3DGS-IEval-15K`, `3DGSQA`), and parameter-domain metrics (`GS-PQM`).
3. **Objectives:** Defined the General Objective (evaluating 3DGS compression strategies/profiles such as GS4 and GS5, computational cost, and quality metrics) and 4 Specific Objectives (mapping compression/QA techniques, reproducible pipeline setup, rate-distortion & artifact evaluation, and perceptually guided bit-allocation guidelines).
4. **Literature Review:** Consolidated into 3 concise paragraphs covering:
   - 3DGS parameterization (5 parameter groups, SH degree 3 → 59 `float32` values = 236 bytes/Gaussian, ~236 MB/1M to >2.3 GB/10M);
   - MPEG-I GSC standardization and short-term profiles (**GS4/V-PCC** and **GS5/G-PCC**);
   - 3DGS Quality Assessment (Liu *et al.* survey, `3DGS-IEval-15K`, `3DGSQA`, and rendering-free `GS-PQM`).
5. **Methodology:** Organized into three subsections:
   - *Materials and Tools:* Python, PyTorch, COLMAP, `diff-gaussian-rasterization`, `gsplat`, and GPU infrastructure (e.g., GPDS/UnB).
   - *Experimental Procedure:* 3-stage pipeline (scene preparation, multi-parameter compression, controlled camera trajectory rendering).
   - *Datasets and Evaluation:* MPEG-I GSC CTC, `3DGS-IEval-15K`, and `3DGSQA`; efficiency metrics (Rate-Distortion, BD-Rate, encoding/decoding time, RAM/VRAM); quality metrics (2D: PSNR, SSIM, LPIPS; parameter-domain: `GS-PQM`); MOS correlation metrics (SRCC, PLCC, RMSE).
6. **Work Plan & Schedule:** 24-month M.Sc. execution plan (2027/1–2028/2) with anonymized note on hybrid work/research compatibility and 4-semester activity table.

### 3. Bibliography Audit
- Audited all `\cite{...}` keys in `main.tex` against the repository references.
- Kept the **10 cited references**: `kerbl2023`, `xing2025ieval`, `wan20263dgsqa`, `liu2026survey`, `martin2026gspqm`, `mpeggsc`, `iso23090_5`, `iso23090_9`, `colmap`, and `gsplat`.
- Removed **3 unused entries**: `tang2024lgm`, `spirula`, and `brush`.

---

## Next Steps

- [ ] Fill in the final **Title** on the Anexo 2 cover page (`main.tex`).
- [ ] Fix word order in the General Objective (*"nos domínios de imagem e de parâmetros"*).
- [ ] Confirm the exported PDF has **at most 4 numbered content pages** (5 total pages including cover); adjust reference font/spacing (`\footnotesize`, `\itemsep 1pt`) if page 5 overflows.
- [ ] Do a final read-through to ensure natural personal voice across all transitions (especially the 1st paragraph of the Work Plan and schedule labels) and decide whether to keep or remove the AI support disclaimer box.
- [ ] Double-check anonymity across all pages after the cover.
- [ ] Compile and submit all mandatory SIGAA documents before **2026-12-23 at 18:00** (Lattes updated within 3 months, ID/CPF/Voter/Military docs, English proficiency or commitment letter, undergraduate diploma/transcript, pre-project PDF, curriculum proofs, and *only one* Academic Performance criterion).

---

## Related Notes
- [[00 - Introduction]]
