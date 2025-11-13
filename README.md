# Privacy-Preserving-Knowledge-Graph-for-Medical-Text
ivkg-med: A lightweight, reproducible pipeline for building privacy-preserving knowledge graphs from clinical/free-text medical narratives using NLP, rule-based relation extraction, utility-preserving perturbation (UPP), and embedding-based hybrid retrieval — with built-in privacy leak &amp; utility evaluation.
# 🛡️ privkg-med: Privacy-Preserving Knowledge Graph Construction for Medical Text

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Colab](https://img.shields.io/badge/Run%20in-Colab-orange?logo=google-colab)](https://colab.research.google.com/github/your-username/privkg-med/blob/main/notebook.ipynb)

A **reproducible, end-to-end pipeline** to extract structured knowledge from unstructured medical narratives — while rigorously preserving patient privacy through **Utility-Preserving Perturbation (UPP)** — ideal for thesis research, clinical NLP prototyping, or privacy-aware AI systems.

---

## 🔍 Overview

This notebook demonstrates a holistic workflow for:

| Stage | Function |
|-------|----------|
| **1. NER** | Detect entities (PERSON, ORG, DATE, etc.) using spaCy |
| **2. Relation Extraction** | Rule-based relations (e.g., `VISITED`, `MEDICATES`, `HAS_RECORD`) |
| **3. Knowledge Graph Build** | Construct document-local graph with `networkx` |
| **4. Privacy Protection** | Apply **UPP**: mask diseases, coarsen dates, anonymize IDs/orgs, add Laplace noise |
| **5. Embeddings & Indexing** | Sentence-BERT + FAISS (flat IP) for fast similarity search |
| **6. Hybrid Retrieval** | Combine document- and node-level retrieval via embedding similarity |
| **7. Evaluation** | ✔️ **Privacy**: NER-based leak detection<br>✔️ **Utility**: BLEU & ROUGE-L vs. original |

💡 Designed for **small-to-mid scale clinical data**, with clarity and auditability prioritized over black-box deep learning.

---

## 🎯 Use Cases

- Academic research (e.g., thesis on **diagrammatic knowledge representation + privacy**)
- Clinical note de-identification + structuring
- Building anonymized corpora for downstream ML
- Prototyping queryable medical KBs compliant with HIPAA/GDPR principles

---

## 📦 Requirements

Install dependencies (or see `requirements.txt`):

```bash
pip install spacy sentence-transformers faiss-cpu transformers torch \
             rouge-score nltk scikit-learn tqdm networkx
python -m spacy download en_core_web_sm

privkg-med/
├── notebook.ipynb                 # Main pipeline (fully self-contained)
├── outputs/                       # Generated embeddings & FAISS indices
│   ├── doc_embeddings.npz
│   ├── node_embeddings.npz
│   ├── doc_index.faiss
│   └── node_index.faiss
├── LICENSE
├── README.md
└── requirements.txt
