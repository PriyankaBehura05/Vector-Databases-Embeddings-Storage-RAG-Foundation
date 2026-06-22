# Vector Databases, Embeddings Storage & RAG Foundation

## Project Overview

This project demonstrates the complete workflow of a Retrieval-Augmented Generation (RAG) system using Vector Databases, Embeddings, Semantic Search, and Large Language Models (LLMs).

The project covers:

- Text Embeddings
- Vector Databases
- Document Chunking
- Semantic Search
- Retrieval-Augmented Generation (RAG)
- Knowledge Base Assistant
- Retrieval Evaluation

---

## Project Structure

```text
day10-vector-db-rag/
│
├── embedding_generator.py
├── vector_store.py
├── document_processor.py
├── document_search.py
├── basic_rag.py
├── rag_evaluation.py
├── knowledge_assistant.py
│
├── docs/
│   ├── vector_database_fundamentals.md
│   ├── chunking_report.md
│   └── evaluation_report.md
│
├── datasets/
├── vector_db/
│
├── requirements.txt
├── .env.example
└── README.md

Technologies Used
Python
Sentence Transformers
ChromaDB
LangChain
Groq LLM
PyPDF
Dotenv
Features
1. Embedding Generation
Converts text into vector embeddings
Uses Sentence Transformers
Stores vectors in memory
Performs semantic similarity comparison

File:

embedding_generator.py
2. Vector Database
Uses ChromaDB
Stores embeddings
Stores metadata
Performs similarity search

File:

vector_store.py
3. Document Processing

Pipeline:

Load Document
      ↓
Clean Text
      ↓
Split into Chunks
      ↓
Add Metadata
      ↓
Generate Embeddings
      ↓
Store in Vector Database

Supports:

PDF Files
Text Files

File:

document_processor.py
4. Semantic Search
Converts user query to embedding
Searches vector database
Returns most relevant chunks

File:

document_search.py
5. Basic RAG Pipeline

Workflow:

User Question
      ↓
Retriever
      ↓
Top Relevant Chunks
      ↓
Prompt Template
      ↓
LLM
      ↓
Generated Answer

Features:

Context-based answering
Grounded responses
Information-not-found handling

File:

basic_rag.py
6. Retrieval Evaluation

Evaluates:

Different Chunk Sizes
Different Top-K Values
Different Embedding Models

Metrics:

Retrieval Accuracy
Response Relevance
Response Completeness
Hallucination Rate

File:

rag_evaluation.py
7. Knowledge Base Assistant

Features:

Upload Documents
Index Documents
Generate Embeddings
Store in ChromaDB
Ask Questions
Retrieve Context
Generate Answers
Display Source Documents

Supported Use Cases:

HR Chatbot
Product Documentation Assistant
Technical Support Assistant
Legal Document Assistant

File:

knowledge_assistant.py
Setup Instructions
Clone Repository
git clone <repository-url>
cd day10-vector-db-rag
Create Virtual Environment
python -m venv venv

Activate:

Windows

venv\Scripts\activate

Linux/Mac

source venv/bin/activate
Install Dependencies
pip install -r requirements.txt
Environment Variables

Create a .env file:

GROQ_API_KEY=your_api_key_here

Never commit .env to GitHub.

Running the Project
Generate Embeddings
python embedding_generator.py
Create Vector Store
python vector_store.py
Process Documents
python document_processor.py
Perform Semantic Search
python document_search.py
Run Basic RAG
python basic_rag.py
Evaluate Retrieval
python rag_evaluation.py
Launch Knowledge Assistant
python knowledge_assistant.py
Example Query
Question:
What is machine learning?

Example Output:

Machine learning is a subset of artificial intelligence that enables systems to learn patterns from data and improve performance without being explicitly programmed.
Learning Outcomes

By completing this project, I learned:

How embeddings represent text semantically
How vector databases store embeddings
How similarity search works
How document chunking affects retrieval quality
How Retrieval-Augmented Generation (RAG) systems work
How to build a document-based AI assistant
How to evaluate retrieval performance
Future Improvements
Multi-document RAG
Hybrid Search
Re-ranking
Web Page Ingestion
Chat History
Source Citation
User Access Control

## Author

Priyanka Behura
