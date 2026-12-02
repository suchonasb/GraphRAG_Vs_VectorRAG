# GridTrace: GraphRAG vs. Vector RAG

Comparative evaluation of **GraphRAG** (Neo4j Aura) and **Vector RAG** (ChromaDB) for explainable smart-grid blockchain transaction investigation (`AIML506`, East West University).

---

## Overview

This repository contains the exploratory data analysis and unified RAG pipelines comparing graph-based path retrieval against dense vector retrieval over the same smart-grid transaction dataset:

* `EDA(Task1).ipynb` — Exploratory data analysis, delivery-payment reconciliation, and block hash-link continuity audit.
* `energy-graphrag-phi.ipynb` — GraphRAG pipeline using Neo4j Aura (`(:Block)`, `(:Transaction)`, `(:Participant)`), evaluated with `Qwen/Qwen3-4B-Instruct-2507`, `microsoft/Phi-3.5-mini-instruct`, `Qwen/Qwen3-8B` (ablation), and `Qwen/Qwen2.5-7B-Instruct` (LLM-as-a-Judge).
* `energy-vectorrag-phi.ipynb` — Vector RAG pipeline using ChromaDB (`all-MiniLM-L6-v2`), evaluated with the exact same models, prompt template, context budget (top-5), and 30-question benchmark suite.
* `energy-graphrag.ipynb` / `energy-vectorrag (1).ipynb` / `VectorRAG` — Earlier baseline runs (`Qwen3-4B-Instruct-2507` & `Qwen3-8B`).

---

## Dataset

* **Source:** *Smart Grid Blockchain Transaction Dataset* (`blockchain_transactions.csv`) — Mendeley Data DOI: [`10.17632/w59j6hyc25.1`](https://data.mendeley.com/datasets/w59j6hyc25.1)
* **Size:** `10,206` rows (`10,205` transaction records + `1` genesis block row at `block_index = 0`)
* **Scope:** `490` consecutive blocks (`0..489`), `31` participants (`PRO-xx`, `CON-xx`, `GRID-OP-01`), `5,193` `energy_delivery` records, and `5,012` `energy_payment` records.

---

## Reproducibility

1. **Environment:** Run on **Kaggle** with GPU enabled (`T4 x2` or `P100`) and **Internet** turned **On** (for `pip` installs and Hugging Face model weights).
2. **Dataset Input:** Attach the *Smart Grid Blockchain Transaction Dataset* (`blockchain_transactions.csv`) to `/kaggle/input/`.
3. **Neo4j Aura Credentials** (required for GraphRAG notebooks): Add the following Kaggle Secrets (or environment variables):
   * `NEO4J_URI`
   * `NEO4J_USERNAME` (defaults to `neo4j`)
   * `NEO4J_PASSWORD`
   * `NEO4J_DATABASE` (defaults to `neo4j`)
4. **Execution:** Run `EDA(Task1).ipynb` first to inspect the dataset, then run `energy-graphrag-phi.ipynb` and `energy-vectorrag-phi.ipynb` sequentially. Both notebooks use deterministic decoding (`temperature = 0.0`) and 4-bit NF4 quantization via `bitsandbytes`.
