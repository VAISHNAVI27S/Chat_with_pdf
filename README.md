# Chat with PDF 💬

A Streamlit app that lets you upload PDF files and chat with their content using Google Palm AI and LangChain.

## Features

- Upload multiple PDF files
- Ask questions about the content
- Conversational memory — remembers previous questions
- Powered by Google Palm LLM and FAISS vector store

## Tech Stack

- [Streamlit](https://streamlit.io/) — UI
- [LangChain](https://www.langchain.com/) — LLM orchestration
- [Google Palm](https://developers.generativeai.google/) — LLM & Embeddings
- [FAISS](https://faiss.ai/) — Vector store
- [PyPDF2](https://pypdf2.readthedocs.io/) — PDF text extraction

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/chat-with-pdf.git
cd chat-with-pdf
```

### 2. Create and activate virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set your Google API Key

Create a `.env` file in the root directory:

```
GOOGLE_API_KEY=your_api_key_here
```

### 5. Run the app

```bash
streamlit run chat_with_pdf.py
```

## Usage

1. Upload one or more PDF files using the sidebar
2. Click **Process**
3. Ask any question in the text input
4. The bot will answer based on the PDF content

## Notes

- Make sure your Google API key has access to the Palm API
- Python 3.10+ recommended
