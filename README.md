# Group 06 — Final MRI Quality Assessment

**Automated Image Quality Assessment for Cranial MRI Using AI Metrics**

A Google Colab research prototype for evaluating cranial MRI image quality, applying image enhancement, and generating a summary PDF report.

---

## Overview

This project provides an end-to-end Google Colab workflow designed to assess cranial MRI images using AI-based quality metrics and enhancement steps[cite: 1].

- **Target Resolution:** `256 × 256` pixels[cite: 1]
- **Quality Categories:** `Good`, `Medium`, `Bad`[cite: 1]
- **Output Artifacts:** Quality metrics (estimated SSIM and PSNR), processing time, visual comparisons, evaluation plots, and a PDF report[cite: 1]
- **Prototype Note:** This is a research prototype using synthetic, reference-SSIM-derived quality bands[cite: 1]. Earlier mixed test/validation outputs were cleared in this version so results remain consistent across runs[cite: 1].

---

## Planned Pipeline & Workflow

The notebook documents a 10-step workflow (`Steps 1–10`) covering[cite: 1]:

1. **Setup & Dependencies** — Installs missing packages while keeping Colab's PyTorch/CUDA environment[cite: 1].
2. **MRI Data & EDA** — Data loading and exploratory data analysis (missingness, correlations, distributions, count plots)[cite: 1].
3. **U-Net Enhancement** — Image enhancement stage[cite: 1].
4. **Baseline QA (Warm Start)** — Initial quality assessment stage[cite: 1].
5. **Improved QA** — Refined quality assessment stage (preserving the two-stage QA training methodology)[cite: 1].
6. **Test Evaluation & Diagnostics** — Model accuracy, confusion matrices, ROC/AUC, loss curves, residual diagnostics, and feature-importance plots[cite: 1].
7. **Interactive Image Upload & PDF Export** — Upload an MRI image for before/after assessment, metrics, and PDF report generation, followed by exporting results[cite: 1].

*(Note: The shared notebook snippet includes the introductory guide, dependency/setup section, and an interactive upload/inference run; make sure your full `.ipynb` file with Steps 1–10 is committed to the repository[cite: 1].)*

---

## Sample Output (From Notebook Run)

In the recorded Colab execution on a sample image (`WhatsApp Image 2026-11-11 at 10.34.36 (1).jpeg`), the notebook reported[cite: 1]:

| Stage | Estimated Quality | Estimated SSIM | Estimated PSNR |
| :--- | :---: | :---: | :---: |
| **Uploaded Image** | Medium | `0.738` | `27.67 dB` |
| **After Enhancement** | Good | `0.963` | `28.80 dB` |

- **Processing Time:** `416.3 ms` (assessed at `256 × 256` pixels)[cite: 1]
- **Model Path Used in Run:** `/content/drive/MyDrive/MRI_Model_jtaozq6z/MRI_Group06_Final`[cite: 1]

---

## How to Run in Google Colab

1. Open the notebook in **Google Colab**.
2. Go to **Runtime → Change runtime type** and select **T4 GPU**[cite: 1].
3. Ensure your Google Drive is accessible if loading pre-trained weights from Drive (e.g., `MRI_Group06_Final`)[cite: 1].
4. Run the cells in order (`Steps 1–10`)[cite: 1].
5. When **Run all** reaches the interactive file upload widget, select an MRI image (or cancel upload to continue)[cite: 1].

---

## Repository Tips & Caveats

- **Interactive Widgets:** Colab file-upload widgets (`google.colab.files.upload()`) are tied to an active browser session and appear disabled in static GitHub/Colab previews until executed[cite: 1].
- **Sensitive Data:** Avoid committing real patient-identifiable medical images or personal files to public GitHub repositories.
- **Clinical Disclaimer:** Intended for academic/research prototyping only—not for clinical diagnosis or medical decision-making[cite: 1].

---

## Contributors & Acknowledgments

- **Team:** Group 06[cite: 1]
