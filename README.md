# LangChain Advanced Retrievers

## Overview

This project explores advanced document retrieval techniques using LangChain. It demonstrates four different retriever approaches used in Retrieval-Augmented Generation (RAG) applications.

## Learning Objectives

- Understand vector store-backed retrieval.
- Implement Multi-Query Retriever.
- Explore Self-Querying Retriever.
- Understand Parent Document Retriever.
- Compare different retrieval strategies.
- Learn how advanced retrieval improves RAG applications.

## Retrievers Covered

1. **Vector Store-backed Retriever** – Retrieves relevant documents using vector similarity search.
2. **Multi-Query Retriever** – Generates multiple variations of a user query to improve retrieval.
3. **Self-Querying Retriever** – Converts natural language questions into structured searches with metadata filters.
4. **Parent Document Retriever** – Retrieves smaller document chunks while returning their larger parent documents for additional context.

## Project Structure

- `notebooks/` – Lab exercises and implementations.
- `src/` – Python implementation modules.
- `data/` – Dataset location.
- `docs/` – Learning notes and concepts.

## Technologies Used

- Python
- LangChain
- ChromaDB
- Vector Search
- Embeddings
- Retrieval-Augmented Generation (RAG)
- Jupyter Notebook

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/langchain-advanced-retrievers.git
cd langchain-advanced-retrievers

python -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

## Learning Source

IBM / Coursera – Build a Smarter Search with LangChain Context Retrieval.

## Disclaimer

This repository contains personal learning notes and implementations developed while studying the course. It is not an official IBM repository.
