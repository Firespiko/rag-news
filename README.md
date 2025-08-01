# RAG News Assistant

A Retrieval-Augmented Generation (RAG) news assistant that fetches real-time news, processes articles, and answers user questions about current events using LangChain and various LLMs.

## Features

- **Real-time News Fetching**: Integration with NewsAPI and NewsData.io
- **Document Processing**: Text cleaning, chunking, and deduplication
- **Vector Storage**: Support for Pinecone, ChromaDB, and FAISS
- **RAG Pipeline**: LangChain-based retrieval and answer generation
- **Multiple LLM Support**: OpenAI, Llama, Mistral
- **Web Interface**: Streamlit/Gradio frontend for user interaction
- **Source References**: Answers include references to original news sources

## Project Structure

```
rag-news-assistant/
│
├── app/                     # Frontend application
│   ├── main.py             # Streamlit/Gradio interface
│   ├── endpoints.py        # API routes
│   └── config.py           # Configuration management
│
├── ingestion/              # Data ingestion pipeline
│   ├── fetch_news.py       # News API integrations
│   ├── process_docs.py     # Text processing
│   └── embeddings.py       # Embedding generation
│
├── rag/                    # RAG implementation
│   ├── chain.py            # Core RAG logic
│   ├── retriever.py        # Retrieval configuration
│   └── prompts.py          # LLM prompt templates
│
├── vectorstore/            # Vector database
│   ├── db.py              # Database interface
│   └── utils.py           # Helper functions
│
├── evaluation/             # Model evaluation
│   └── evaluate.py        # RAG metrics and monitoring
│
└── tests/                 # Test suite
    └── test_chain.py      # Unit/integration tests
```

## Setup

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Set up environment variables in `.env` file
4. Run the application: `streamlit run app/main.py`

## Environment Variables

Create a `.env` file with the following variables:

```
# News API Keys
NEWSAPI_KEY=your_newsapi_key
NEWSDATA_KEY=your_newsdata_key

# LLM API Keys
OPENAI_API_KEY=your_openai_key

# Vector Database
PINECONE_API_KEY=your_pinecone_key
PINECONE_ENVIRONMENT=your_pinecone_env

# Other configurations
CHUNK_SIZE=1000
CHUNK_OVERLAP=200
TOP_K_RESULTS=5
```

## Usage

1. Start the application
2. Ask questions about current news events
3. Get AI-generated answers with source references
4. Explore recent news articles through the interface

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

MIT License
