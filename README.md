# Research Paper Assistant (RAG-based)

This project implements a Retrieval-Augmented Generation (RAG) pipeline for answering questions from machine learning research papers.

## Features
- PDF ingestion and text extraction
- Chunking and semantic embeddings
- FAISS-based similarity search
- Grounded prompt construction to prevent hallucinations

## How it works
1. Research papers (PDFs) are loaded and chunked
2. Chunks are embedded using sentence-transformers
3. FAISS retrieves the most relevant chunks for a query
4. A grounded prompt is generated using retrieved context

## How to run
1. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
2. Place PDFs inside `data/pdfs/`
3. Open `notebooks/rag_pipeline.ipynb`
4. Call:
   ```
   ask_question("Your question here")
   ```

## Note
This project demonstrates retrieval and grounding only.
The generated prompt is intended to be passed to a language model in production.
Generation is kept optional to avoid API dependency.
