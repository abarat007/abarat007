# Hi, I'm Abhinav Barat 👋

AI/ML engineer building systems that span **LLMs & retrieval**, **applied deep learning**, and **computational biology** — from training a language model's attention layers by hand to shipping a hybrid-retrieval RAG platform end to end.

Currently at Cornell, looking for **new-grad AI Engineering / Software Engineering roles**.

[![Email](https://img.shields.io/badge/Email-ab3299%40cornell.edu-D14836?style=flat&logo=gmail&logoColor=white)](mailto:ab3299@cornell.edu)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-abhinabha--barat-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abhinabha-barat/)

---

## Publication

**A deep learning framework for comprehensive segmentation of deep grey nuclei** — *first author* · medRxiv preprint, Dec 2025
Abhinabha Barat, Shridhar Singh, Ranjani Ramesh, Alberto Cacciola, Manojkumar Saranathan

Introduces **THOMASINA**, a deep learning pipeline for comprehensive subcortical brain segmentation (thalamus, basal nuclei) from standard T1-weighted and white-matter-nulled MRI — addressing poor intra-subcortical contrast, long preprocessing pipelines, and fragmented toolsets in neuroimaging.
[Read the preprint →](https://www.medrxiv.org/content/10.64898/2025.12.16.25342423v1)

---

## Featured projects

### 🧠 [scholarscope](https://github.com/abarat007/scholarscope) — Research-paper RAG platform
Hybrid retrieval (BM25 + dense + RRF) → cross-encoder reranking → LLM structured extraction → a LangGraph synthesis agent with safety guardrails, surfaced as an interactive "reading map" over arXiv. Full production-shaped stack: Airflow ingestion, Postgres + OpenSearch, Redis cache, Langfuse tracing, Next.js frontend.
`Python` `LangGraph` `Postgres` `OpenSearch` `Redis` `Airflow` `Next.js`

### 🔤 [hindi-llm](https://github.com/abarat007/hindi-llm) — A ~50M-parameter LLM, from scratch
A Hindi causal language model trained from raw PyTorch — no `HuggingFace Trainer`, no `nn.Transformer`. Every component (RoPE, RMSNorm, SwiGLU, causal attention) and the full pretrain → SFT pipeline is hand-written and documented decision-by-decision, built to be defended in an interview, not just run.
`PyTorch` `Tokenization` `RoPE` `SwiGLU` `Nanogpt-style training`

### 🧬 [protein-function-rag](https://github.com/abarat007/protein-function-rag) — Protein function prediction via RAG
A Streamlit app that embeds a protein's FASTA sequence with BioBERT, retrieves relevant literature via FAISS, and generates a function prediction with BioGPT — with an embedded 3D structure viewer (RCSB PDB) and batch evaluation against ground truth.
`BioBERT` `BioGPT` `FAISS` `Streamlit` `Docker`

### 🧪 [tox21-project](https://github.com/abarat007/tox21-project) — Molecular toxicity prediction (Tox21 SR-p53)
Graph neural network vs. Morgan-fingerprint baseline for predicting SR-p53 toxicity across 6,700+ molecules, with depth/dropout sweeps and full AUROC/AUPRC evaluation. Final project for Cornell's CMPB 5002.
`GNNs` `RDKit` `Molecular ML` `scikit-learn`

### 👁️ [AML-Final-Project-EDC-STARE](https://github.com/abarat007/AML-Final-Project-EDC-STARE) — Transfer learning for eye-disease classification
Two-stage EfficientNet-B3 training on retinal fundus images, then three transfer protocols from the EDC dataset to the smaller multi-label STARE dataset, benchmarked against a prevalence-random baseline on macro/micro/samples-F1.
`EfficientNet` `Transfer learning` `Medical imaging` `PyTorch`

### 🌍 [vector-disease-globe](https://github.com/abarat007/vector-disease-globe) — 3D vector-borne disease forecasting
Interactive CesiumJS globe visualizing and forecasting Dengue, Malaria, and Lyme disease risk over time and geography, with XGBoost forecasting beyond observed data and land-masked geospatial rendering.
`XGBoost` `CesiumJS` `GeoPandas` `Forecasting`

---

## Skills

**Languages:** Python · TypeScript · JavaScript
**ML / DL:** PyTorch · GNNs (PyG) · EfficientNet / CNNs · XGBoost · scikit-learn
**LLM & RAG systems:** LangGraph · FAISS · BioBERT / BioGPT · hybrid retrieval & reranking · prompt/agent design
**Infra & data:** Postgres · OpenSearch · Redis · Airflow · Docker · Langfuse
**Domains:** computational biology · cheminformatics · medical & neuroimaging · NLP for low-resource languages

---

[![GitHub stats](https://github-readme-stats.vercel.app/api?username=abarat007&show_icons=true&hide_title=true&hide_border=true)](https://github.com/abarat007)
