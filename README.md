# Agentic Hybrid RAG System

## Overview

This project implements an Agentic Retrieval-Augmented Generation (RAG)
system that combines semantic vector search and keyword-based search
to provide knowledge-grounded answers.

The system uses FAISS for vector retrieval and BM25 for keyword
retrieval. The results from both retrieval methods are normalized,
combined using a weighted hybrid score, and ranked to select the most
relevant information from the knowledge base.

An agent uses the retrieved information as context and generates the
final response using the Qwen2.5-72B-Instruct language model.

---

## Architecture

User Query
    |
    v
CodeAgent
    |
    v
knowledge_base_search()
    |
    +----------------------+
    |                      |
    v                      v
Vector Search            BM25
    |                      |
    v                      v
FAISS                    Keyword
    |                      |
    +----------+-----------+
               |
               v
       Score Normalization
               |
               v
     Hybrid Ranking (70/30)
               |
               v
          Top 4 Results
               |
               v
      Retrieved Context
               |
               v
     Qwen2.5-72B-Instruct
               |
               v
         Final Answer

---

## Technologies Used

- Python
- FAISS
- BM25
- Sentence Transformers
- all-MiniLM-L6-v2
- LangChain Core
- LangChain Text Splitters
- Smolagents
- Qwen2.5-72B-Instruct
- Hugging Face Inference
- NumPy

---

## Main Components

### 1. Knowledge Base

The project contains a predefined knowledge base consisting of
documents related to AI, RAG, embeddings, chunking, vector search,
BM25, FAISS, hybrid search, and RAG evaluation.

Each document contains:

- Document ID
- Title
- Content

### 2. Document Chunking

Documents are divided into smaller chunks using
RecursiveCharacterTextSplitter.

Configuration:

- Chunk size: 500
- Chunk overlap: 100

Chunking helps retrieve smaller and more relevant portions of the
documents while maintaining contextual continuity.

### 3. Vector Embeddings

The project uses:

`sentence-transformers/all-MiniLM-L6-v2`

to convert document chunks and user queries into numerical vector
representations.

### 4. FAISS Vector Search

FAISS is used to store document embeddings and perform semantic
similarity search.

The system retrieves the top 6 vector-search results.

### 5. BM25 Keyword Search

BM25 provides lexical keyword-based retrieval.

It is useful for queries involving exact terms, technical expressions,
names, or identifiers.

The system retrieves the top 6 BM25 results.

### 6. Hybrid Retrieval

The vector and keyword scores are normalized before combination.

The hybrid score is calculated as:

Hybrid Score =
0.7 × Vector Score +
0.3 × Keyword Score

Therefore:

- Vector retrieval weight: 70%
- BM25 retrieval weight: 30%

The results are sorted according to the hybrid score and the top
4 results are returned as the final retrieval context.

### 7. Agent

The retrieval functionality is exposed to the agent through:

`knowledge_base_search()`

The agent can call this tool when information from the knowledge base
is required.

### 8. Language Model

The system uses:

`Qwen/Qwen2.5-72B-Instruct`

for final response generation.

The model is accessed through `InferenceClientModel`.

The language model receives the retrieved knowledge-base information
through the agent workflow.

### 9. Knowledge Grounding

The agent is instructed to:

- Use the knowledge-base search tool when required.
- Base answers on retrieved information.
- Avoid inventing unsupported information.
- Indicate when the knowledge base does not contain enough information.

The current implementation uses agent instructions for this grounding
behavior rather than a separate numerical relevance threshold.

---

## Project Structure

```text
AgenticAi/
│
├── main.py
├── README.md
├── requirements.txt
├── .gitignore
└── .env