# HalluGuard: Hallucination Detection Middleware

HalluGuard is a real-time, proxy-based middleware for detecting, flagging, and blocking LLM hallucinations before they reach the end user. It acts as a drop-in replacement for Anthropic (or OpenAI/Ollama compatible) API endpoints, intercepting outputs and verifying claims against an authoritative Knowledge Base.

## Project Structure

This repository contains both the Backend proxy services and the Frontend visualization applications.

### Backend

The backend is built with FastAPI and runs a proxy server that seamlessly integrates with existing AI applications.

#### Key Features
- **Real-Time Proxy**: Intercepts LLM responses on-the-fly via a drop-in API proxy (`run_proxy.py`).
- **Claim Extraction & Verification**: Identifies factual claims in LLM outputs and verifies them against the knowledge base.
- **Hybrid RAG**: Uses ChromaDB (Vector Search), BM25, and Cross-Encoder Re-ranking to fetch the most relevant context.
- **Web Search Integration**: Includes Tavily and DuckDuckGo integration for live fact-checking.
- **Flexible LLM Support**: Supports local models via Ollama (Free) or cloud models via Anthropic.
- **Knowledge Ingestion**: Scripts to ingest data from Text (`ingest_docs.py`), PDFs (`ingest_pdfs.py`), and Wikipedia (`ingest_wikipedia.py`).

#### Setup & Running the Backend

1. Install backend dependencies:
```bash
pip install -r requirements.txt
```

2. (Optional) Configure environment variables in `.env` (e.g., `LLM_PROVIDER`, `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`).

3. Start the proxy server:
```bash
python run_proxy.py
```
*The proxy runs by default on `http://localhost:8080`.*

4. To run a standalone demo of the detection pipeline:
```bash
python demo.py
```

### Frontend

The project provides two distinct frontend interfaces to monitor and interact with the Hallucination Detection system.

#### 1. Streamlit Live Monitoring Dashboard

A Python-based dashboard to track the performance and logs of the proxy in real-time.
- **Features**: Overview KPIs, Confidence trends, Claims Analysis, Knowledge Base status, and Live Request Feed.
- **Running the Dashboard**:
```bash
streamlit run dashboard.py
```

#### 2. React Web Interface

A modern, dynamic web UI built with React, Vite, Recharts, and Three.js located in the `frontend/` directory.

- **Setup & Running**:
```bash
cd frontend
npm install
npm run dev
```
*The React app typically runs on `http://localhost:5173`.*

---

## Example Proxy Usage (Python)

Point your Anthropic client to the HalluGuard proxy instead of the official API:

```python
import anthropic

client = anthropic.Anthropic(
    api_key='any-string', # The proxy injects the real key from .env
    base_url='http://localhost:8080',
)

# Use the client normally
response = client.messages.create(
    model="claude-3-haiku-20240307",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Tell me about the speed of light."}]
)
```
