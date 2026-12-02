# GridTrace: GraphRAG vs. Vector RAG for Smart-Grid Blockchain Transaction Investigation

**AIML506 · Department of Computer Science and Engineering · East West University · Fall 2026**

**GridTrace** is a comparative RAG evaluation project that investigates whether explicit knowledge-graph relationships (**GraphRAG** with Neo4j Aura) improve multi-hop retrieval, evidence traceability, and grounded explanation compared with dense semantic retrieval (**Vector RAG** with ChromaDB) over the same smart-grid blockchain transaction dataset.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `energy-graphrag.ipynb` | End-to-end **GraphRAG** pipeline using Neo4j Aura, entity catalog & IDF ranking, 1-hop/2-hop Cypher path retrieval, and `Qwen3` generation + 30-question benchmark evaluation. |
| `energy-vectorrag (1).ipynb` | End-to-end **Vector RAG** pipeline using ChromaDB (`all-MiniLM-L6-v2` embeddings), hybrid exact-ID + dense cosine retrieval, and `Qwen3` generation + benchmark evaluation. |
| `VectorRAG` | Executed Kaggle notebook export (`Energy_VectorRAG`, Version 3) containing saved cell outputs and evaluation tables. |
| `README.md` | Project documentation, architecture overview, fairness design, and benchmark results. |

---

## Dataset & Exploratory Findings

Both pipelines are evaluated on the **Smart Grid Blockchain Transaction Dataset** (`blockchain_transactions.csv`, Mendeley Data DOI: [`10.17632/w59j6hyc25.1`](https://data.mendeley.com/datasets/w59j6hyc25/1)).

* **Total CSV rows:** `10,206` (`10,205` transaction rows + `1` genesis block row at `block_index = 0`)
* **Transaction breakdown:** `5,193` `energy_delivery` records and `5,012` `energy_payment` records
* **Blockchain structure:** `490` consecutive blocks (`0..489`), with `489` non-genesis blocks all recorded under miner `GRID-OP-01` and unbroken `block_previous_hash` links
* **Participants:** `31` distinct participants (`PRO-xx`, `CON-xx`, and `GRID-OP-01`)
* **Reconciliation pattern:** Under a same-block, same-consumer, exact-amount matching rule, `5,012` delivery-payment pairs match cleanly, while `181` `energy_delivery` records for `CON-09` (across blocks `258–488`) have no corresponding payment record.

---

## Pipeline Architectures & Fairness Alignment

To isolate the impact of retrieval representation (**graph path traversal** vs. **dense vector similarity**), both pipelines share an identical generation and evaluation setup:

| Evaluation Dimension | Vector RAG (`energy-vectorrag (1).ipynb`) | GraphRAG (`energy-graphrag.ipynb`) |
| :--- | :--- | :--- |
| **Dataset Source** | `blockchain_transactions.csv` | `blockchain_transactions.csv` |
| **Retrieval Engine** | ChromaDB (HNSW cosine) + exact-ID lookup | Neo4j Aura Cypher 1-hop & 2-hop path traversal |
| **Embedding / Indexing** | `sentence-transformers/all-MiniLM-L6-v2` | Property graph (`(:Block)`, `(:Transaction)`, `(:Participant)`) + Entity IDF catalog |
| **Primary Generator** | `Qwen/Qwen3-4B-Instruct-2507` | `Qwen/Qwen3-4B-Instruct-2507` |
| **Ablation Generator** | `Qwen/Qwen3-8B` | `Qwen/Qwen3-8B` |
| **Prompt & Schema** | Identical `SYSTEM_MESSAGE` + structured JSON `ANSWER_SCHEMA` | Identical `SYSTEM_MESSAGE` + structured JSON `ANSWER_SCHEMA` |
| **Context Budget** | Top-5 retrieved chunks | Top-5 retrieved graph paths |
| **Decoding Parameters** | `temperature = 0.0`, `max_tokens = 300` | `temperature = 0.0`, `max_tokens = 300` |
| **Benchmark Suite** | 30 questions across 5 categories | 30 questions across 5 categories |

### GraphRAG Knowledge Graph Schema
* **Nodes:** `(:Block)`, `(:Transaction)`, `(:Participant)`
* **Relationships:** `SENT`, `RECEIVED_BY`, `INCLUDED_IN`, `PRECEDES`, `MINED_BY`

### Benchmark Categories (30 Questions)
1. **Single-hop (6):** Direct transaction attributes, block index, miner ID, genesis hash.
2. **Multi-hop (6):** Delivery-to-payment reconciliation and cross-entity traces.
3. **Aggregation (6):** Dataset-wide counts, participant totals, and unmatched record counts.
4. **Semantic / Descriptive (6):** Blockchain consistency, miner role, and structural explanations.
5. **Unanswerable (6):** Out-of-scope queries (e.g., fiat currency, residential addresses, fraud intent) testing strict refusal (`{"claims": []}`).

---

## Benchmark Results

### Overall Comparison

| Metric | GraphRAG (`Qwen3-4B`) | GraphRAG (`Qwen3-8B`) | Vector RAG (`Qwen3-4B`) | Vector RAG (`Qwen3-8B`) |
| :--- | :---: | :---: | :---: | :---: |
| **Retrieval Hit@5 (%)** | 87.5 | 87.5 | 90.0 | 90.0 |
| **Retrieval Precision@5 (%)** | **77.1** | **77.1** | 36.0 | 36.0 |
| **Retrieval MRR** | 0.792 | 0.792 | **0.900** | **0.900** |
| **nDCG@5** | 0.940 | 0.940 | — | — |
| **Entity Linking F1 (%)** | 100.0 | 100.0 | — | — |
| **Answer Key-Item Accuracy (%)** | **63.3** | 43.3 | 49.7 | 59.7 |
| **Answer Token F1 (%)** | 32.3 | 28.2 | **41.1** | **41.8** |
| **Faithfulness / Groundedness (%)** | 46.1 | 47.5 | **92.5** | **90.0** |
| **Citation Validity (%)** | **100.0** | **100.0** | — | — |
| **Refusal Accuracy (%)** | **100.0** | **100.0** | **100.0** | **100.0** |
| **Median Retrieval Latency (s)** | — | — | **0.011** | **0.011** |
| **Median Generation Latency (s)** | 8.113 | 8.602 | **3.522** | **5.147** |

### Key Takeaways

1. **Retrieval Precision & Multi-Hop Traceability:** GraphRAG achieves **77.1% Precision@5** (vs. **36.0%** for Vector RAG) and **100.0% Hit@5 / 86.7% Precision@5** on multi-hop queries because explicit graph edges (`SENT`, `RECEIVED_BY`, `INCLUDED_IN`) directly connect deliveries, participants, blocks, and payments.
2. **Vector RAG Multi-Hop Blindspot:** Flat-chunk vector similarity retrieves individual transaction records accurately on single-hop lookups (73.3% Key-Item Accuracy) with sub-15 ms retrieval latency, but struggles to link separate delivery and payment documents within the same block (25.0% Key-Item Accuracy on multi-hop).
3. **Aggregation Trade-Off:** Standard top-5 flat-chunk Vector RAG cannot aggregate across 10,205 rows without pre-computed summary documents (`summary-dataset-overview-v1`), whereas GraphRAG can traverse connected subgraphs directly.
4. **Generator Scale Cannot Fix Retrieval:** Scaling from `Qwen3-4B-Instruct-2507` to `Qwen3-8B` improves Vector RAG Key-Item Accuracy (`49.7% → 59.7%`), but neither model overcomes missing evidence when the retriever omits required hops.
5. **Refusal Safety:** Both pipelines achieve **100.0% Refusal Accuracy** on unanswerable queries when instructed to abstain under the strict JSON evidence schema.

---

## Running the Notebooks

1. **Environment:** Recommended on **Kaggle** with GPU accelerator (`T4 x2` or `P100`) and **Internet** enabled (for `pip` dependencies and Hugging Face model downloads).
2. **Dataset:** Attach the *Smart Grid Blockchain Transaction Dataset* (`blockchain_transactions.csv`) to `/kaggle/input/`.
3. **Neo4j Aura (GraphRAG only):** Configure Kaggle Secrets (or environment variables) for:
   * `NEO4J_URI`
   * `NEO4J_USERNAME`
   * `NEO4J_PASSWORD`
4. **Execution:** Run cells sequentially to ingest data (Neo4j Aura or ChromaDB), run retrieval inspection, and execute the primary (`Qwen3-4B-Instruct-2507`) and ablation (`Qwen3-8B`) benchmarks.
