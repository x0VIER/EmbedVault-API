_# EmbedVault-API

High-performance embedding API with caching, batching, and multi-model support for production use.

![EmbedVault-API Cover](images/cover.png)

## 🚀 Features

- **High-Performance**: Built with FastAPI for high-throughput and low-latency.
- **Caching**: Redis is used to cache embeddings, reducing redundant API calls to embedding providers.
- **Batching**: Process multiple embedding requests in a single batch for improved efficiency.
- **Multi-Model Support**: Easily switch between different embedding models like OpenAI and Sentence Transformers.

## 🛠️ Tech Stack

- **Python**: Core programming language.
- **FastAPI**: For the high-performance API.
- **Redis**: For caching embeddings.
- **OpenAI API**: For generating embeddings with OpenAI models.
- **Sentence Transformers**: For generating embeddings with open-source models.
- **Docker**: For containerizing the API for deployment.

## 📦 Installation

```bash
pip install -r requirements.txt
uvicorn api.main:app --reload
```

## Usage

1.  **Set API Keys**: Add your OpenAI API key to a `.env` file.
2.  **Run the API**: Use uvicorn to start the FastAPI server.
3.  **Get Embeddings**: Use the `/embed` endpoint to get embeddings for your text.
_
