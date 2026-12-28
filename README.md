# Hi, I'm David del Vado 👋

**AI Engineer** based in Madrid, Spain — building production-grade LLM systems, stateful multi-step agents, and hybrid retrieval architectures.

### What I focus on
- **Production Agentic Systems:** Designing deterministic-first LangGraph workflows with bounded tool calling, dual Human-in-the-Loop checkpoints (`PostgresSaver`), and two-tier memory (short-term sliding window + long-term episodic `pgvector`).
- **Retrieval & Evaluation:** Building Hybrid RAG pipelines (semantic `pgvector` + lexical `tsvector` with Reciprocal Rank Fusion) backed by quantitative retrieval benchmarks (`Recall@K`, `MRR`), golden-dataset evals, and LLM-as-a-Judge audits.
- **Reliability, Cost & Observability:** Decoupled hexagonal `AIClient` layers with versioned YAML prompts, heterogeneous model tiering, visual & text prompt-injection guardrails, and full trace/cost observability in Langfuse.

---

### Featured Project

#### [NovaPay Dispute & Fraud Triage Agent](https://github.com/DelVad0/dispute-triage-agent)
End-to-end fintech dispute and fraud triage backend + dual web UIs deployed on **Google Cloud Run (Madrid)** and **Neon PostgreSQL**.

- **Architecture:** FastAPI (SSE streaming + sliding-window rate limiter) → Multimodal Vision/PDF analysis → LangGraph StateGraph (deterministic Python risk guardrails + bounded Vertex AI tool calling + Dual HITL for back-office analysts and customer card-freeze confirmation).
- **Measured Results:** `95.0%` decision accuracy · `0.0%` false approvals · `100.0%` adversarial prompt-injection block rate · `95.0%` Hybrid RAG Recall@1 (`+10 pp` over vector-only) · `-18%` mean latency via `gemini-3.5-flash-lite` + `gemini-3.8-flash` model tiering.
- **Live Demo:** [Customer Chat (`/chat`)](https://dispute-triage-agent-ffjas6uzyq-no.a.run.app/chat) · [Analyst Console (`/`)](https://dispute-triage-agent-ffjas6uzyq-no.a.run.app/)

---

### Core Stack

| Area | Technologies |
| :--- | :--- |
| **AI & Agents** | LangGraph, Google Vertex AI (Gemini), Structured Outputs, Multimodal Vision/PDF, Prompt Engineering |
| **Data & Retrieval** | PostgreSQL 16, `pgvector` (HNSW), `tsvector` (GIN), Hybrid RRF, PyMuPDF |
| **Backend & Cloud** | Python 3.12, FastAPI, Pydantic v2, SSE, Docker, Google Cloud Run, Artifact Registry, GitHub Actions CI/CD |
| **Observability & Quality** | Langfuse (traces, sessions, token costs), `pytest`, Golden-Dataset Evals, LLM-as-a-Judge |