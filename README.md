# Synaura — Uncertainty-Aware, Dual-Path Evidence Retrieval RAG for Grounded Radiology Analysis

[![Paper Status](https://img.shields.io/badge/Paper-Accepted%20%28In%20Press%29-174c82?style=flat-square)](#citation)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776ab?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-ee4c2c?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Frontend-Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Live Demo](https://img.shields.io/badge/Demo-synaura.vercel.app-0f4c5c?style=flat-square&logo=vercel&logoColor=white)](https://synaura.vercel.app/)

> **Accepted (In Press):** *A Hybrid Dense Embedding Retrieval and Type-2 Fuzzy Logic Enhanced Retrieval-Augmented Generation Framework for Radiographic Analysis* — Ashish Kumar, Sonakshi Vij, Oscar Castillo (*Journal of Multiple-Valued Logic and Soft Computing*).

---

## Overview

Automated chest X-ray report generation with Large Language Models (LLMs) commonly suffers from three failure modes: **clinical hallucination**, **confirmation bias** (single-path retrieval only fetching supporting evidence), and **weak spatial-to-text alignment**.

**Synaura** is a multi-stage, evidence-grounded radiology RAG framework designed to address all three by combining:

1. **Visual Grounding to Explicit Textual Regions:** Extracts Grad-CAM anatomical localization and converts spatial focus into explicit anatomical region descriptors injected into the prompt.
2. **Type-2 Fuzzy Interval Uncertainty Calibration:** Converts point classifier probabilities into confidence intervals `[p - δ, p + δ]` mapped to structured linguistic qualifiers (e.g., *strongly suggestive*, *suggestive*, *possible*) so downstream LLM generation avoids overconfident statements.
3. **Hybrid Sparse–Dense Retrieval (`BM25 + FAISS`):** Combines lexical precision (`BM25`) with semantic dense search (`FAISS` + Hugging Face embeddings) over a curated clinical abstract corpus.
4. **Dual-Path Evidence Retrieval (DER):** Issues two complementary queries — a **positive evidence path** (supporting findings) and a **negative / differential path** (contradictory findings & ruling-out criteria) — to reduce confirmation bias.
5. **Structured Report Refinement:** Validates consistency across predicted findings, spatial region text, uncertainty intervals, and retrieved evidence before emitting the final report.

---

## Benchmark Results (MIMIC-CXR Controlled Evaluation, N = 125)

A key empirical finding of our study is the **Vanilla RAG Penalty**: naive single-pass RAG introduced retrieval noise that degraded clinical graph structure (`RadGraph-F1`: `0.411 → 0.361`). Rationale-guided querying (`RAG2`), Dual-Path Evidence Retrieval (`DER`), hybrid `BM25 + FAISS`, and refinement recovered factual consistency while substantially improving diagnostic and spatial grounding metrics:

| System Configuration | CheXbert-F1 | RadGraph-F1 | Region-F1 | MeanSim@1 | MeanSim@3 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Baseline LLM | 0.406 | **0.411** | 0.460 | 0.915 | 0.915 |
| Vanilla RAG | 0.432 | 0.361 | 0.550 | 0.942 | 0.938 |
| RAG2 (Rationale-Guided) | 0.466 | 0.388 | 0.557 | 0.947 | 0.946 |
| + Dual-Path Evidence Retrieval (DER) | 0.471 | 0.398 | 0.689 | 0.965 | **0.966** |
| + Hybrid Retrieval (BM25 + FAISS) | 0.517 | 0.401 | **0.720** | **0.969** | **0.966** |
| **Synaura (Full + Refinement)** | **0.521** | 0.407 | **0.720** | **0.969** | **0.966** |

*Note on LLM backends:* Paper benchmark evaluations used `LLaMA 3.3 70B` via the Groq API; the interactive web app defaults to a lighter model (`Llama-3.1-8b-instant`) for low-latency demo responsiveness (configurable via environment variables).

---

## Architecture Pipeline

| Stage | Module | Responsibility |
| :---: | :--- | :--- |
| **1** | **Preprocessing** | Converts PNG/JPG/DICOM radiographs to normalized `224×224` PyTorch tensors |
| **2** | **Classification & Visual Grounding** | DenseNet-121 multi-label backbone + Grad-CAM anatomical region extraction |
| **3** | **Type-2 Fuzzy Calibration** | Maps classifier confidence into uncertainty intervals & linguistic constraints |
| **4** | **Hybrid Retrieval (`BM25 + FAISS`)** | Lexical + dense embedding retrieval (`sentence-transformers/all-MiniLM-L6-v2`) |
| **5** | **Dual-Path Evidence Retrieval (DER)** | Parallel supporting & counterfactual differential evidence retrieval |
| **6** | **Structured Generation & Refinement** | Prompt-grounded report synthesis, consistency verification, and PDF report export |

---

## Tech Stack

- **ML / Retrieval:** PyTorch, torchvision, Hugging Face `sentence-transformers`, LangChain, FAISS, BM25, OpenCV
- **Backend:** FastAPI, Uvicorn, Pytest, Ruff, Docker
- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS, jsPDF

---

## Quick Start

### Prerequisites
- Python 3.10+
- Node.js 18+
- Groq API key (for LLM inference)

### 1. Clone the repository
```bash
git clone https://github.com/AshParmar/Synaura.git
cd Synaura
```

### 2. Configure environment variables
Create a `.env` file in the project root (do **not** commit API keys):
```env
GROQ_API_KEY=your_groq_api_key_here
```

### 3. Run the backend
```bash
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

### 4. Run the frontend
```bash
cd frontend
npm install
npm run dev
```
Open `http://localhost:3000` in your browser.

---

## Citation

If you build on this work, please cite:

```bibtex
@article{kumar2027synaura,
  title   = {A Hybrid Dense Embedding Retrieval and Type-2 Fuzzy Logic Enhanced Retrieval-Augmented Generation Framework for Radiographic Analysis},
  author  = {Kumar, Ashish and Vij, Sonakshi and Castillo, Oscar},
  journal = {Journal of Multiple-Valued Logic and Soft Computing},
  note    = {Accepted, In Press},
  year    = {2027}
}
```

---

## Research Disclaimer

**For academic research and educational demonstration only.** Synaura is **not** a certified medical device, has not undergone clinical trials or FDA/CE/MDR approval, and should **never** be used for clinical diagnosis, treatment, or with protected patient health information (PHI).
