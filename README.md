# Financial Stock Analysis Using RAG

## Project Overview
This project implements a Retrieval-Augmented Generation (RAG) system for financial stock analysis. It combines historical stock market data, company information, and recent financial news to answer financial queries using a Large Language Model (LLM).

## Objectives
- Collect historical stock market data using Yahoo Finance.
- Retrieve company fundamentals and recent financial news.
- Build a financial knowledge base.
- Generate text embeddings using Sentence Transformers.
- Store and retrieve relevant information using FAISS.
- Generate context-based answers using the Gemini API.

## Technologies Used
- Python
- Pandas and NumPy
- Yahoo Finance (yfinance)
- Sentence Transformers
- FAISS
- Google Gemini API
- LangChain Text Splitters

## Project Workflow
1. Data Collection
2. Knowledge Base Creation
3. Text Chunking
4. Embedding Generation
5. Vector Database Creation
6. Similarity Search and Information Retrieval
7. Prompt Augmentation
8. Gemini-based Response Generation

## Repository Structure

```text
Financial_Stock_Analysis_RAG/
│
├── Financial_Stock_Analysis_RAG.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the Jupyter Notebook and execute the cells sequentially.

## Example Use Case

The system can answer questions such as:
- What are Apple's recent business developments?
- What does the company's recent financial information indicate?
- What relevant information is available in the collected financial news?

## Disclaimer

This project is for educational and research purposes only. It does not provide financial advice or investment recommendations.
