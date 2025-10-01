# 🐳 Docker Deployment Guide for Render

## 🚀 Quick Start: Using Existing Image

### **Option 1: Use Pre-built Image (Fastest)**

1. **Go to Render Dashboard**
   - Visit [render.com](https://render.com)
   - Click **"New"** → **"Web Service"**
   - Select **"Existing Image"**

2. **Configure Image**
   ```
   Image URL: lightrag/lightrag:latest
   ```
   
3. **Set Environment Variables** (see full list below)

### **Option 2: Build Your Custom Image**

1. **Build the image locally**
   ```bash
   python deploy-docker.py build
   ```

2. **Push to Docker Hub**
   ```bash
   python deploy-docker.py push
   ```

3. **Use your image in Render**
   ```
   Image URL: docker.io/yourusername/hammton-demo-rag:latest
   ```

## 🔧 Render Configuration

### **Service Settings:**
- **Name**: `hammton-demo-rag`
- **Region**: Choose closest to your users
- **Instance Type**: Starter (can upgrade later)
- **Port**: `8000` (auto-detected)

### **Environment Variables:**

Copy and paste these into Render's environment variables section:

```bash
# Server Configuration
PORT=8000
HOST=0.0.0.0
WEBUI_TITLE=Hammton Demo RAG
WEBUI_DESCRIPTION=Hammton's Azure OpenAI powered Knowledge Graph RAG System
LOG_LEVEL=INFO

# Authentication
AUTH_ACCOUNTS=admin:admin123,demo:demo123
TOKEN_SECRET=hammton-secure-secret-key-2024
LIGHTRAG_API_KEY=hammton-demo-api-key-2024

# Azure OpenAI Configuration
LLM_BINDING=azure_openai
LLM_MODEL=gpt-4-32k
LLM_BINDING_HOST=https://your-resource.openai.azure.com
LLM_BINDING_API_KEY=your_azure_openai_api_key
AZURE_OPENAI_API_VERSION=2024-02-15-preview
AZURE_OPENAI_DEPLOYMENT=gpt-4-32k

# Azure Embedding Configuration
EMBEDDING_BINDING=azure_openai
EMBEDDING_MODEL=text-embedding-3-large
EMBEDDING_DIM=3072
EMBEDDING_BINDING_HOST=https://your-embedding-resource.openai.azure.com
EMBEDDING_BINDING_API_KEY=your_azure_embedding_api_key
AZURE_EMBEDDING_API_VERSION=2023-05-15
AZURE_EMBEDDING_DEPLOYMENT=text-embedding-3-large

# Supabase PostgreSQL Configuration
LIGHTRAG_KV_STORAGE=PGKVStorage
LIGHTRAG_DOC_STATUS_STORAGE=PGDocStatusStorage
LIGHTRAG_GRAPH_STORAGE=PGGraphStorage
LIGHTRAG_VECTOR_STORAGE=PGVectorStorage
POSTGRES_HOST=your-supabase-host.supabase.com
POSTGRES_PORT=6543
POSTGRES_USER=postgres.your-project-ref
POSTGRES_PASSWORD=your_supabase_password
POSTGRES_DATABASE=postgres
POSTGRES_SSL_MODE=disable
POSTGRES_STATEMENT_CACHE_SIZE=0
POSTGRES_MAX_CONNECTIONS=12
POSTGRES_WORKSPACE=hammton_demo_rag

# Performance Configuration
MAX_ASYNC=1
MAX_PARALLEL_INSERT=1
SUMMARY_CONTEXT_SIZE=3000
CHUNK_SIZE=800
POSTGRES_VECTOR_INDEX_TYPE=HNSW
```

## 🎯 Deployment Steps

### **Step 1: Create Service**
1. Go to Render → New → Web Service
2. Choose "Existing Image"
3. Enter image URL: `lightrag/lightrag:latest`

### **Step 2: Configure Service**
- Name: `hammton-demo-rag`
- Instance Type: Starter
- Auto-Deploy: Yes

### **Step 3: Add Environment Variables**
- Copy all variables from above
- Paste into Render's environment section
- Click "Create Web Service"

### **Step 4: Deploy & Test**
- Wait for deployment (5-10 minutes)
- Access your app at the provided URL
- Login with `admin` / `admin123`

## 🌐 Access Your Deployed App

Once deployed, your app will be available at:
```
https://hammton-demo-rag-[random].onrender.com
```

### **Endpoints:**
- **Web UI**: `https://your-app.onrender.com`
- **API Docs**: `https://your-app.onrender.com/docs`
- **Health Check**: `https://your-app.onrender.com/health`

### **Login:**
- **Username**: `admin`
- **Password**: `admin123`

### **API Access:**
```bash
curl -X POST "https://your-app.onrender.com/query" \
  -H "X-API-Key: hammton-demo-api-key-2024" \
  -H "Content-Type: application/json" \
  -d '{"query": "What are the main themes?", "mode": "hybrid"}'
```

## 🔧 Troubleshooting

### **Common Issues:**

1. **Deployment Fails**
   - Check environment variables are set correctly
   - Verify Azure OpenAI credentials
   - Check Supabase connection

2. **Database Connection Issues**
   - Ensure `POSTGRES_SSL_MODE=disable`
   - Verify Supabase credentials
   - Check if Supabase allows connections

3. **Azure OpenAI Issues**
   - Verify API keys are correct
   - Check deployment names match
   - Ensure sufficient quota

### **Monitoring:**
- Check Render logs for errors
- Monitor resource usage in dashboard
- Set up alerts for downtime

## 🎉 Success!

Your Hammton Demo RAG is now live on the internet! 

**What you can do:**
- Upload documents via web interface
- Build knowledge graphs
- Query with natural language
- Access via REST API
- Share with others

**Next Steps:**
- Add custom domain
- Scale up instance if needed
- Monitor usage and costs
- Add more documents to your knowledge base

---

**Live Example**: `https://hammton-demo-rag.onrender.com`