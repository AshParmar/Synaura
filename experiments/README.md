# Experiment & Ablation Runners

Reproducible evaluation scripts corresponding to the ablation ladder reported in the Synaura manuscript:

- `baseline/` & `baseline_llm/` — Unaugmented LLM report generation baselines.
- `baseline_rag/` — Vanilla single-stage RAG baseline.
- `fuzzy/` & `gradcam/` — Type-2 fuzzy uncertainty modeling and spatial Grad-CAM localization checks.
- `final_hybrid/`, `final_der/`, `final_rag2/`, `final/` — Dual-path evidence retrieval, hybrid dense+BM25 scoring, and full Synaura pipeline ablations.
- `run_all.py` — Orchestrates sequential benchmark execution.
