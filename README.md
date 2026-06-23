# PDF Chatbot using RAG, Gemini, and FAISS

## Overview

This project is a Retrieval-Augmented Generation (RAG) based PDF Question Answering system. Users can upload PDF documents and ask questions about their contents. The application retrieves the most relevant information from the PDF and uses a Large Language Model (LLM) to generate accurate responses.

## Features

- Upload PDF documents
- Extract text from PDFs
- Split documents into manageable chunks
- Generate embeddings using Google Gemini
- Store embeddings in FAISS vector database
- Retrieve relevant document sections
- Generate answers using Gemini/Ollama
- Simple Streamlit user interface

## Tech Stack

### Frontend
- Streamlit

### Backend
- Python

### AI/ML Components
- Google Gemini API
- Ollama
- LangChain
- FAISS Vector Store

### Data Processing
- PyPDF2
- Pandas

## Project Structure

```text
project/
│
├── app.py
├── requirements.txt
├── .env
├── README.md
│
├── data/
│   └── uploaded_pdfs/
│
├── vector_store/
│   └── faiss_index/
│
└── utils/
    ├── pdf_processing.py
    ├── embeddings.py
    └── retrieval.py
```

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd project-folder
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## Environment Variables

Create a `.env` file in the project root directory.

```env
GOOGLE_API_KEY=your_google_api_key
```

## Running Ollama (Optional)

Pull a model:

```bash
ollama pull llama3
```

Start Ollama:

```bash
ollama serve
```

## Running the Application

```bash
streamlit run app.py
```

## Workflow

1. User uploads a PDF.
2. Text is extracted from the PDF.
3. Text is divided into chunks.
4. Embeddings are generated using Gemini.
5. Embeddings are stored in FAISS.
6. User asks a question.
7. Relevant chunks are retrieved from FAISS.
8. Retrieved context is sent to the LLM.
9. The generated answer is displayed to the user.

## Example Use Cases

- Research paper analysis
- Document summarization
- Legal document assistance
- Academic study support
- Company policy document search
- Technical documentation querying

## Requirements

- Python 3.10+
- Google Gemini API Key
- Ollama (optional)
- Internet connection for Gemini API

## Future Improvements

- Support multiple PDFs
- Chat history
- Source citations
- Hybrid search
- Conversation memory
- Multi-user support
- Cloud deployment

## Author

Developed as a Retrieval-Augmented Generation (RAG) application using LangChain, Gemini, FAISS, and Streamlit.