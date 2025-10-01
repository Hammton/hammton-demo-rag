# Hammton Demo RAG

A powerful Retrieval-Augmented Generation (RAG) system powered by Azure OpenAI and Supabase PostgreSQL, built with LightRAG.

## 🚀 Features

- **🤖 Azure OpenAI Integration**: GPT-4-32k for chat and text-embedding-3-large for embeddings
- **📊 Supabase PostgreSQL**: Scalable database backend with vector search capabilities
- **🕸️ Knowledge Graph**: Advanced entity and relationship extraction
- **🔐 Authentication**: JWT-based auth with API key protection
- **🌐 Web Interface**: Beautiful UI for document management and querying
- **📡 REST API**: Full API access with Swagger documentation

## 🛠️ Tech Stack

- **Backend**: LightRAG, FastAPI, Python 3.11+
- **Database**: Supabase PostgreSQL with pgvector
- **AI**: Azure OpenAI (GPT-4-32k, text-embedding-3-large)
- **Frontend**: React-based web interface
- **Deployment**: Render, Docker

## 🚀 Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/hammton-demo-rag.git
   cd hammton-demo-rag
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env with your Azure OpenAI and Supabase credentials
   ```

4. **Start the server**
   ```bash
   lightrag-server --port 9626
   ```

5. **Access the application**
   - Web UI: http://localhost:9626
   - API Docs: http://localhost:9626/docs
   - Login: `admin` / `admin123`

### Deploy to Render

1. **Fork this repository** to your GitHub account

2. **Connect to Render**
   - Go to [Render Dashboard](https://dashboard.render.com)
   - Click "New" → "Web Service"
   - Connect your GitHub repository

3. **Configure Environment Variables** in Render:
   ```
   AZURE_OPENAI_API_KEY=your_key
   AZURE_OPENAI_ENDPOINT=your_endpoint
   POSTGRES_HOST=your_supabase_host
   POSTGRES_PASSWORD=your_password
   # ... (see .env.example for all variables)
   ```

4. **Deploy**
   - Render will automatically build and deploy your application
   - Access your live app at the provided Render URL

## 🔧 Configuration

### Azure OpenAI Setup

1. Create an Azure OpenAI resource
2. Deploy GPT-4-32k and text-embedding-3-large models
3. Get your API key and endpoint
4. Update `.env` with your credentials

### Supabase Setup

1. Create a Supabase project
2. Enable the `vector` extension in SQL Editor:
   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   ```
3. Get your database credentials from Settings → Database
4. Update `.env` with your Supabase details

## 📚 Usage

### Web Interface

1. **Login** with your credentials
2. **Upload Documents** via the Documents tab
3. **Explore Knowledge Graph** in the Knowledge Graph tab
4. **Query Your Data** in the Retrieval tab
5. **API Access** via the API tab

### API Usage

```python
import requests

# Query the RAG system
response = requests.post(
    "https://your-app.onrender.com/query",
    headers={"X-API-Key": "your-api-key"},
    json={"query": "What are the main themes?", "mode": "hybrid"}
)
```

## 🔐 Security

- JWT-based authentication
- API key protection
- Environment variable configuration
- Secure database connections

## 📊 Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Web UI        │    │   LightRAG       │    │   Supabase      │
│   (React)       │◄──►│   Server         │◄──►│   PostgreSQL    │
│                 │    │   (FastAPI)      │    │   + pgvector    │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌──────────────────┐
                       │   Azure OpenAI   │
                       │   GPT-4 + Embed  │
                       └──────────────────┘
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🆘 Support

- Check the [Issues](https://github.com/yourusername/hammton-demo-rag/issues) page
- Review the [LightRAG Documentation](https://github.com/HKUDS/LightRAG)
- Azure OpenAI [Documentation](https://docs.microsoft.com/en-us/azure/cognitive-services/openai/)

---

Built with ❤️ using LightRAG, Azure OpenAI, and Supabase