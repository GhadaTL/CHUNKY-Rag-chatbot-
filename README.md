# CHUNKY – RAG Chatbot for Data Science & AI Learners

## Description
**CHUNKY** is a **Retrieval-Augmented Generation (RAG) chatbot** designed for **Data Science and AI learners**.  
It answers questions based on uploaded documents using advanced semantic retrieval techniques.  

Key features include:
- **Sentence Similarity Thresholding chunking** for semantic coherence
- **Transformer-based embeddings** for document understanding
- **Hugging Face LLM** for generating natural language responses
- **Gradio interface** for easy interaction
- Developed and executed on **Google Colab**, with files stored in **Google Drive**

---
**PIPELINE**
```
┌───────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              DATA PREPARATION                                                     │
│                                                                                                   │        
│                                                                                                   │
│ 
│ 
│         ┌──────────────────┐
│         │ Data Collection  │
│         └─────────┬────────┘
│                   ▼
│         ┌──────────────────────────┐
│         │ Extract Text from PDFs   │
│         └─────────┬────────────────┘
│                   ▼
│         ┌──────────────────────────┐
│         │ Text Cleaning            │
│         └─────────┬────────────────┘
│                   ▼
│  ┌─────────────────────────────────────────────────────────────────────────────────────────┐
│  │        Semantic Chunking (Sentence Similarity Thresholding)                             │
│  │
│  │     
│  │     ┌─────────────┐    ┌──────────────┐    ┌──────────────┐    ┌─────────────────┐    │
│  │     │ Sentence    │    │ Chunk Size   │    │ Sentence     │    │ Semantic        │    │
│  │     │ Splitting   │───>│ Control      │───>│ Embeddings   │───>│ Grouping        │    │
│  │     └─────────────┘    └──────────────┘    └──────────────┘    └─────────────────┘    │
│  └───────────────────────────────────────────────────────────────────────────────────────┘                               │
│                                   ▼
│        ┌─────────────────────────────────────────────────────┐
│        │ Hugging Face Sentence Transformers                  │
│        │ Embedding Generation                                │
│        └──────────────────────────┬──────────────────────────┘
│                                   ▼
│        ┌─────────────────────────────────────────────────────┐
│        │ Vector Store (FAISS)                                │
│        │ Persistent Semantic Index                           │
│        └─────────────────────────────────────────────────────┘
└──────────────────────────────────│─────────────────────────────────────────────────────────────────┘
                                   │  
┌──────────────────────────────────▼────────────────────────────────────────────────────────┐
│                     RETRIEVAL AUGMENTED GENERATION (RAG)                                  │
│ 
│         ┌───────────────────────┐
│         │ User Query            │
│         └─────────┬─────────────┘
│                   ▼
│         ┌────────────────────────────────────────┐
│         │ Dense Retrieval (FAISS Similarity)     │
│         └─────────┬──────────────────────────────┘
│                   ▼
│         ┌────────────────────────────────────────┐
│         │ Top-k Relevant Semantic Chunks         │
│         └─────────┬──────────────────────────────┘
│                   ▼
│         ┌────────────────────────────────────────┐
│         │ Hugging Face Inference API             │
│         │ Context-Aware Prompting                │
│         └─────────┬──────────────────────────────┘
│                   ▼
│         ┌────────────────────────────────────────┐
│         │ Large Language Model                   │
│         │ Final Answer Generation                │
│         └────────────────────────────────────────┘
└────────────────────────────────────────────────────────────────────────────────────────────┘
```
---
##  Features
- Upload PDFs and extract text automatically
- Advanced **chunking** using semantic similarity thresholds
- Embedding documents using **Transformer models**
- Fast semantic retrieval of relevant chunks
- Interactive chatbot interface with **Gradio**
- Designed specifically for **Data Science and AI learners**

---

##  Chunking Strategy
The chunking process uses **sentence similarity thresholding**:
1. Split text into sentences  
2. Compute semantic similarity between consecutive sentences  
3. Merge sentences into chunks when similarity exceeds a defined threshold  

This approach preserves semantic coherence and improves the relevance of chatbot responses.

---

## 📁 Project Structure

```
data_science_rag/
├── 0_raw_data/                  # All original data
│   ├── pdfs/                     # PDFs: courses, books, notes
│   
│
├── 1_processed_data/             # Cleaned, RAG-ready text
│   ├── texts/                    # Extracted text from PDFs/docs/web
│   ├── cleaned/                  # Cleaned & normalized text
│   └── chunks/                   # Split text chunks (200-500 tokens)
│
├── 2_embeddings/                 # Vector representations of chunks
│   └── vectors/                  # Local embeddings or DB info
│
├── 4_notebooks/                  # Colab / Jupyter notebooks
│   └── chatbot.ipynb                # Run & test full RAG pipeline
│── requirements.txt
│── README.md

```
---


## ⚙️ Installation
Install dependencies using:

```
pip install -r requirements.txt
```

▶️ Usage (Google Colab + Gradio)

Open app.ipynb in Google Colab

Mount Google Drive:
```
from google.colab import drive
drive.mount('/content/drive')
```

Run all cells to set up embeddings and load the model

Launch the Gradio interface and start chatting


## ⚙️ Set Your Hugging Face API Key
You need to provide your **Hugging Face API key** before running the code.

**1**Go to https://huggingface.co/settings/tokens

**2**Click “New token” (if you don’t have one)

**3**Copy the generated token
import os

# Replace YOUR_API_KEY_HERE with your actual Hugging Face token
```
os.environ["HF_TOKEN"] = "YOUR_API_KEY_HERE"
```

---


🛠 Technologies Used

Python

Google Colab

Google Drive

Hugging Face Transformers (LLM)

Sentence-Transformers (Embeddings)

PDFPlumber (PDF extraction)

Gradio (Interactive chatbot interface)

FAISS / Chroma (Semantic search backend, if applicable)



