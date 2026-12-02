# Simple FAQ Assistant Using RAG

## Project Overview

This project implements a Retrieval-Augmented Generation (RAG) FAQ assistant for a fictional online shopping platform. It retrieves relevant FAQ content using semantic search and uses Google's Gemini API to generate a concise response grounded in the retrieved context.

## Objectives

- Prepare and validate a structured FAQ dataset.
- Generate text embeddings using Sentence Transformers.
- Store FAQ documents and embeddings in ChromaDB.
- Retrieve relevant FAQs using vector similarity search.
- Generate context-grounded answers using the Gemini API.
- Evaluate retrieval performance and handle questions with no relevant FAQ match.

## Technologies

- Python
- Jupyter Notebook
- Pandas and NumPy
- Sentence Transformers (`all-MiniLM-L6-v2`)
- Scikit-learn
- ChromaDB
- Google Gen AI SDK (Gemini)
- python-dotenv

## Project Structure

```text
day-01/
├── Rag_creation.ipynb
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
└── data/
    └── faqs.json
```

The `chroma_db/` directory is generated when the notebook runs and is excluded from Git.

## Dataset

The sample dataset contains **35 fictional FAQs** across nine categories: Orders, Delivery, Returns, Refunds, Payments, Cancellations, Account, Products, and Support. Each record contains an ID, category, question, and answer. These are demonstration policies, not the policies of a real retailer.

## RAG Workflow

1. Load and validate the FAQ dataset.
2. Convert FAQ question-and-answer pairs into documents.
3. Generate normalized embeddings using `sentence-transformers/all-MiniLM-L6-v2`.
4. Store documents, embeddings, and metadata in a persistent ChromaDB collection.
5. Embed the customer's question and retrieve the nearest FAQ documents.
6. Filter retrieval results using a configurable cosine-distance threshold.
7. Pass the retrieved FAQ context and customer question to Gemini.
8. Return a concise answer or a fallback when no relevant FAQ is retrieved.

## Setup

### 1. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the Gemini API key

Copy `.env.example` to `.env` and add your own API key:

```bash
cp .env.example .env
```

Edit `.env`:

```env
GEMINI_API_KEY=your_actual_gemini_api_key
```

Obtain an API key from [Google AI Studio](https://aistudio.google.com/apikey). Never commit `.env` .

### 4. Run the notebook

Open `Rag_creation.ipynb` in VS Code, select the virtual environment as the notebook kernel, and run the cells in order. Run it with `day-01` as the working directory so relative paths such as `data/faqs.json`, `.env`, and `chroma_db/` resolve correctly.

The notebook creates or refreshes the FAQ JSON file from its embedded sample dataset and builds the ChromaDB collection.

## Evaluation

The notebook evaluates retrieval using Recall@3 and Mean Reciprocal Rank (MRR), inspects sample generated answers, and checks diagnostic in-domain and out-of-domain queries. The cosine-distance threshold is an experimental setting and should be tuned against representative queries.

## Limitations

- The FAQ data is fictional sample content.
- Answers are limited to the information available in retrieved FAQs.
- Retrieval quality depends on the dataset, embedding model, and distance threshold.
- Gemini API availability, quotas, and model access can affect response generation.
- Retrieval metrics do not by themselves guarantee that every generated answer is factually correct; answer quality should also be reviewed.

## Conclusion

This project demonstrates an end-to-end RAG workflow that combines semantic retrieval, vector storage, and a large language model to answer customer questions using a defined FAQ knowledge base.
