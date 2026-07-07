# Multi-Stage Agentic Chatbot Engine

A progressive, production-ready implementation tracking the evolution of an AI Agent from a basic stateless chat sequence into an enterprise-grade agentic chatbot ecosystem. Built using **LangGraph**, **LangChain**, and **Streamlit**.

---

## 🚀 Evolution Stages & Project Architecture

This repository is structured sequentially to illustrate how to handle increasing complexity in agent workflows, state handling, tool execution, and human guardrails:
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│  1. app_simple  ├─────►│  2. app_thread  ├─────►│   3. app_db     │
│ Stateless Graph │      │ Multi-Threading │      │ SQLite Persistent│
└─────────────────┘      └─────────────────┘      └─────────────────┘
│
┌─────────────────┐      ┌─────────────────┐               │
│  6. app_hitl    │◄─────┤   5. app_rag    │◄──────────────┘
│ Human In Loop   │      │ Dynamic RAG DB  │      │  4. agentic_tools│
└─────────────────┘      └─────────────────┘      │ Multi-Tool Loop  │
└──────────────────┘


### Feature Grid Matrix

| Stage | UI Entrypoint | Backend Script | Memory Persistence | Tool Integration | Core Capabilities |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `app_simple.py` | `agentic_chatbot_backend.py` | Volatile (`MemorySaver`) | None (LLM Only) | Hardcoded thread, basic graph compilation |
| **2** | `app_thread.py` | `agentic_chatbot_backend.py` | Volatile (`MemorySaver`) | None (LLM Only) | Multi-session generation via `uuid4` context separation |
| **3** | `app_db.py` | `agentic_chatbot_db_backend.py` | Persistent (`SqliteSaver`) | None (LLM Only) | SQL session list tracking, reloading cold states from disk |
| **4** | *(Terminal Loop)*| `agentic_chatbot_tool_backend.py`| Persistent (`SqliteSaver`) | Web Search, Weather, Stocks, Math | Cyclical workflow execution via conditional graph routing |
| **5** | `app_rag.py` | `agentic_chatbot_rag_backend.py` | Persistent (`SqliteSaver`) | Vector DB Retries + All Above | Dynamic PDF chunking, FAISS index vectors, grounding checks |
| **6** | `app_hitl.py` | `agentic_chatbot_hitl_backend.py`| Persistent (`SqliteSaver`) | Guardrailed Transactional Tools | Graph `interrupt()` loops, state halting, human decision hooks |

---

## 🛠️ Deep Dive: Core Features

### 1. Cyclical Graph Routing (`agentic_chatbot_tool_backend.py`)
Replaces linear execution lines with dynamic loops. The node parses tool requirements, branches out to execute independent code snippets asynchronously, and loops back into the core processor to evaluate the answers before returning to the user interface.

### 2. Live File-Ingestion & Vector Retrieval (`app_rag.py`)
Allows real-time document search during active chat sessions:
* **Ingestion:** Parses custom PDF uploads into `PyPDFLoader`, fragments blocks via `RecursiveCharacterTextSplitter` (1000 token chunk size, 200 token overlap).
* **Storage:** Vectorizes chunks via `GoogleGenerativeAIEmbeddings` (`gemini-embedding-001`) and registers them to local `FAISS` indices.

### 3. Human-In-The-Loop Execution Gating (`app_hitl.py`)
Protects critical operations (e.g., executing stock purchases like `purchase_stock`) from unsupervised runs:
* The graph encounters an state block and triggers `interrupt()`.
* State parameters are locked down into the SQLite database backend.
* The Streamlit UI detects the wait flag, freezes user input, and surfaces real-time action triggers (**Approve** / **Reject**).
* Clicking a button sends a `Command(resume=...)` object back to unblock the agent runtime.

---

## 📦 Project Directory Tree

```text
agentic-chatbot/
├── src/
│   ├── agentic_chatbot_backend.py       # Basic LLM LangGraph structure
│   ├── agentic_chatbot_db_backend.py    # Memory migration into SqliteSaver
│   ├── agentic_chatbot_tool_backend.py  # Multi-tool integration and edge conditions
│   ├── agentic_chatbot_rag_backend.py   # PDF text embeddings and retrieval pipeline
│   └── agentic_chatbot_hitl_backend.py  # Human approval state routing & triggers
├── apps/
│   ├── app_simple.py                    # Hardcoded thread evaluation UI
│   ├── app_thread.py                    # Multi-user dynamic context mapping
│   ├── app_db.py                        # Historical thread selector UI
│   ├── app_rag.py                       # Document ingestion portal
│   └── app_hitl.py                      # Interruption dashboard & command hub
├── chatbot.db                           # Local persistent SQL database (Auto-generated)
├── faiss_db/                            # Vector index storage structure (Auto-generated)
├── .env                                 # Shared Environment Credentials file
└── requirements.txt                     # Application dependency configuration