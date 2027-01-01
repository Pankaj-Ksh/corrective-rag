**ARCHITECTURE & IMPLEMENTATION GUIDE**

# Corrective-RAG (Corrective Retrieval-Augmented Generation)

| Metadata | Details |
| :--- | :--- |
| **Paper Reference** | *Corrective Retrieval Augmented Generation* ([arXiv:2310.11511](https://arxiv.org/pdf/2401.15884)) |
| **Code Reference** | `01_traditional_rag.ipynb` → `05_corrective_rag.ipynb ` |
| **Core Stack** | `LangGraph` · `LangChain` · `OpenAI GPT-4o` · `text-embedding-3-small` · `FAISS` · `Pydantic` |
| **Knowledge Base** | System Design Solutions PDFs (`SystemDesign.pdf`, `) |
---

## 📁 Folder Structure & How to Use This Repo

Here is how the folder is organized and how to run it:

### 🗂️ Folder Overview
```text
Corrective_RAG/
├── document/
│   └── SystemDesign.pdf        # Knowledge base book used across all 5 notebooks
├── 01_traditional_rag.ipynb    # Step 1: Basic retrieve -> generate
├── 02_refinement_rag.ipynb     # Step 2: Adds sentence-level Decompose -> Filter -> Recompose
├── 03_evaluator_rag.ipynb      # Step 3: Adds chunk evaluator + CORRECT/INCORRECT/AMBIGUOUS routing
├── 04_web_search_rag.ipynb     # Step 4: Adds Tavily web search on INCORRECT path
├── 05_corrective_rag.ipynb     # Step 5: Complete CRAG (query rewrite + AMBIGUOUS fusion)
├── notes.md                    # Study & architecture notes
└── .env                        # API keys & model environment variables (not committed to git)
```

### ▶️ Steps to Run Locally
1. 📦 **Clone the repository** and enter the project folder.
2. 🐍 **Create and activate a Python virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   ```
3. 📥 **Install required packages:**
   ```bash
   pip install langchain-openai langchain-community langchain-core langchain-text-splitters langgraph pydantic python-dotenv pypdf faiss-cpu tavily-python ipykernel
   ```
4. 🔑 **Create a `.env` file** in the root folder with your keys:
   ```env
   OPENAI_API_KEY = ""
   OPENAI_BASE_URL = ""
   LLM_MODEL_NAME = ""
   EMBEDDING_MODEL = ""
   TAVILY_API_KEY = ""
   ```
   *(If using a custom OpenAI-compatible gateway, also set `OPENAI_BASE_URL`, `LLM_MODEL_NAME`, and `EMBEDDING_MODEL` as needed.)*
5. 📓 **Run the notebooks in order (`01` $\rightarrow$ `05`)** in Jupyter or VS Code to see each RAG improvement step by step on `document/SystemDesign.pdf`.