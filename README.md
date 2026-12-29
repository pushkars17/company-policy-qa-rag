# company-policy-qa-rag

A Retrieval-Augmented Generation (RAG) system for answering policy questions with traceable citations, grounded responses, and explicit refusal handling.

## Overview

`company-policy-qa-rag` is designed to turn structured and semi-structured policy documents into an auditable question-answering workflow. The project prioritizes retrieval precision, source attribution, and safe fallback behavior when supporting evidence is missing or ambiguous.

## Key Capabilities & Scope

* **Ingestion & Preprocessing:** Normalization of policy records, metadata preservation, and text-length profiling.
* **Chunking & Indexing:** Section-aware segmentation paired with dense embeddings and lexical retrieval.
* **Grounded Generation:** Context-constrained answer synthesis with explicit citation formatting.
* **Safety & Refusal Checks:** Confidence gating and abstention logic for out-of-scope or conflicting queries.
* **Evaluation:** Retrieval metrics, faithfulness checks, and regression testing across policy scenarios.

## Repository Structure

```text
company-policy-qa-rag/
├── data/               # Raw and processed policy datasets
├── notebooks/          # Exploratory analysis and prototyping notebooks
├── src/                # Ingestion, retrieval, generation, and evaluation modules
├── models/             # Local model artifacts or configuration references
├── reports/            # Technical notes and clarification logs
│   └── brief_questions.md
├── tests/              # Unit and integration tests
└── README.md
```

## Setup & Installation

Create and activate an isolated Python 3.11 environment, then install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install --upgrade pip
pip install -r 3_Resources/requirements.txt
```

## Current Milestone

* **Week 1 (Foundation & Verification):** Established the local Python 3.11 environment, configured the `origin` remote (`https://github.com/pushkars17/company-policy-qa-rag.git`), ran baseline exploratory checks on the 25-row policy dataset, documented scope and citation questions in `reports/brief_questions.md`, and validated clean-environment dependency resolution.

## Roadmap

1. **Data & Analytics Foundations:** Tabular transformations, aggregations, joins, vectorized operations, and diagnostic visualizations.
2. **Retrieval Pipeline:** Chunking strategies, embedding benchmarks, and hybrid search integration.
3. **Generation & Guardrails:** Prompt grounding, citation verification, and refusal test suites.
4. **Observability & Iteration:** Latency profiling, error analysis, and reproducible evaluation reports.