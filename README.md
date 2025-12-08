📚 RAG POC – Chat With Your Documents
A minimal Retrieval-Augmented Generation (RAG) proof of concept that lets you ask questions about your own documents (PDF / TXT). The app embeds your files, retrieves the most relevant chunks, and uses an LLM to answer based only on that context.

🚀 Features
Ingests local PDF and TXT files from a data/ folder

Splits text into overlapping chunks for better retrieval

Creates and stores embeddings in a lightweight JSON index

Uses cosine similarity to find the most relevant chunks

Sends fused context to an LLM to generate grounded answers

Optional Streamlit UI to chat with your docs in the browser

🛠 Tech Stack
Python

OpenAI API (text embeddings + chat completions)

NumPy

PyPDF

Streamlit (optional UI)
