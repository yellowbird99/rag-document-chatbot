# 🤖 RAG Document Chatbot

## 📌 Overview
This project implements a simple Retrieval-Augmented Generation (RAG) system that answers user queries based on a document.

---

## 🎯 Problem Statement
Traditional models generate responses without context.  
This project improves accuracy by retrieving relevant document sections before answering.

---

## ⚙️ Approach

1. Load document
2. Split into chunks
3. Convert text to vectors using TF-IDF
4. Compute similarity using cosine similarity
5. Retrieve top relevant chunks
6. Generate answer from retrieved context

---

## 🧠 Key Concepts
- Retrieval-Augmented Generation (RAG)
- Text Chunking
- TF-IDF Vectorization
- Cosine Similarity
- Semantic Search

---

## 📊 Visualization
- Similarity score per document chunk (interactive Plotly chart)

---

## 🛠️ Tech Stack
- Python
- Pandas
- Scikit-learn
- Plotly

---

## 📂 Project Structure
rag-document-chatbot/
│
├── data/
│ └── company_info.txt
├── notebooks/
│ └── rag_document_chatbot.ipynb
├── src/
├── README.md
└── requirements.txt


---

## 🚀 Results
The system retrieves the most relevant document chunks and generates answers grounded in source data.

---

## 🔮 Future Improvements
- Use embeddings (OpenAI / Sentence Transformers)
- Add vector database (FAISS)
- Integrate LLM for better responses
- Deploy using Streamlit

---

## 👤 Author
Noveen