# Advanced RAG Chatbot

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?logo=docker&logoColor=white)](https://www.docker.com/)

A production-ready Retrieval-Augmented Generation (RAG) chatbot system. This project implements a complete pipeline for document ingestion, vector storage, and intelligent retrieval to provide accurate, context-aware responses using LLMs.

## 🚀 Motivation

Standard LLMs are limited by their training data cutoff. RAG enables LLMs to access and utilize private or up-to-date information by retrieving relevant documents before generating a response. This project provides a robust, scalable implementation of this pattern.

## 🏗️ Architecture

The system consists of three main components:

1.  **Ingestion Pipeline**: Processes various document formats (PDF, TXT, MD), generates embeddings, and stores them in a vector database.
2.  **Vector Database**: Efficiently stores and searches through document embeddings (using ChromaDB/Qdrant).
3.  **RAG Engine**: Handles user queries, retrieves relevant context, and orchestrates the LLM response generation.

## ✨ Key Features

- **Multi-format Support**: Ingest PDF, Markdown, and Text files.
- **Hybrid Search**: Combines semantic search with keyword matching for better results.
- **Vector Storage**: Integration with ChromaDB (local) and Qdrant (production).
- **Streaming Responses**: Real-time response generation for better UX.
- **Observability**: Tracing of retrieval steps and LLM calls.
- **Scalable Ingestion**: Asynchronous document processing.

## 🛠️ Technologies

- [LangChain](https://www.langchain.com/)
- [FastAPI](https://fastapi.tiangolo.com/)
- [ChromaDB](https://www.trychroma.com/)
- [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings)
- [Pydantic](https://docs.pydantic.dev/)

## 📦 Installation

```bash
git clone https://github.com/your-username/rag-chatbot.git
cd rag-chatbot
pip install -r requirements.txt
```

## ⚙️ Configuration

Set up your environment variables in `.env`:

```env
OPENAI_API_KEY=your_key_here
VECTOR_DB_TYPE=chroma
LOG_LEVEL=INFO
```

## 🐳 Docker

```bash
docker-compose up --build
```

## 📖 Documentation

- [Architecture Details](docs/architecture.md)
- [Ingestion Guide](docs/ingestion.md)
- [API Reference](docs/api.md)

## 📄 License

MIT License.
