AI-Powered PDF Q&A (RAG-Based) 

A smart tool that enables question-answering directly from your own PDF files using Retrieval-Augmented Generation (RAG). Upload one or many PDFs, and the system extracts their content, embeds them into a vector database, and answers your queries with precision — always citing the source document and page number.

🚀 Core Highlights

Multi-Document Upload – Process several PDFs together.

Context-Aware Chunking – Breaks text into overlapping segments for better accuracy.

Vectorized Knowledge Base – Stores embeddings in ChromaDB for persistent retrieval.

Embeddings – Powered by Sentence Transformers (MiniLM) for compact & reliable vectors.

Answer Engine

Uses OpenAI GPT if API key available.

Falls back to HuggingFace models for local inference.

Explainable Responses – Displays source, page, and snippet with every answer.

Access Options

Web App (Streamlit) – Chat-style querying.

CLI – Command-line ingestion & querying.

🛠 Tech Stack

UI: Streamlit

PDF Parsing: PyMuPDF

Embeddings: Sentence Transformers

Vector Store: ChromaDB

LLMs: OpenAI API (optional) / HuggingFace Transformers

