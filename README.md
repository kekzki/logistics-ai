# ❄️ Cold-Chain AI Dispatch Console (Supply Chain Orchestrator)

An end-to-end **agentic AI dispatch copilot** that modernizes legacy SQL Server cold-chain telemetry into a natural-language operations console. Built with **LangGraph**, **Gemini 3.5 Flash-Lite**, **Pinecone RAG**, **Open-Meteo**, and **Streamlit**, deployed on **AWS EC2** with an immutable SQL audit log and **GitHub Actions CI/CD**.

---

## ✨ Key Features

* **Agentic Orchestration:** Routes natural-language dispatch queries using LangGraph and Gemini 3.5 Flash-Lite.
* **Legacy SQL Integration:** Queries containerized MS SQL Server (`legacy-mssql`) telemetry via ODBC Driver 18.
* **SOP RAG Search:** Retrieves Standard Operating Procedures using `BAAI/bge-m3` embeddings and Pinecone.
* **Live Weather Checks:** Pulls real-time route conditions from Open-Meteo to assess spoilage risk.
* **Audit Logging:** Logs every agent step to SQL Server, viewable in a password-protected Admin tab.
* **Cloud & CI/CD:** Deployed on AWS EC2, Security Group restrictions, and GitHub Actions.

---

## 🏗️ Architecture

```text
User (Browser)
   │
   ▼
Streamlit UI  ◄───────  systemd service (EC2 App Server :8501)
   │
   ▼
LangGraph Orchestrator 
   ├── Reasoning LLM: Gemini 3.5 Flash-Lite 
   ├── Tool 1: SQL Telemetry Query  ──► MS SQL Server 
   ├── Tool 2: SOP Knowledge Search ──► Local BAAI/bge-m3 + Pinecone Vector DB
   └── Tool 3: Live Weather Check   ──► Open-Meteo API
   │
   ▼
Immutable Audit Log Table (MS SQL Server)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend / UI** | Streamlit |
| **Agent Orchestration** | LangGraph |
| **LLM & Embeddings** | Gemini 3.5 Flash-Lite, `BAAI/bge-m3` |
| **Vector Database** | Pinecone |
| **Relational Database** | Microsoft SQL Server|
| **External API** | Open-Meteo |
| **Cloud & Infrastructure** | AWS EC2 (Ubuntu 24.04 LTS), AWS Security Groups |
| **CI/CD** | GitHub Actions  |

---

## 📁 Project Structure

```text
logistics-ai/
├── .github/workflows/    # GitHub Actions CI/CD deploy workflow
├── data/                 # Raw datasets, SOP docs, and ingestion cache
├── docs/                 # Technical design, business deck, and EC2 guide
├── scripts/              # SQL Server & Pinecone ingestion/setup scripts
├── src/                  # Streamlit UI, LangGraph orchestrator, and tools
├── .gitignore
├── README.md
└── requirements.txt
```