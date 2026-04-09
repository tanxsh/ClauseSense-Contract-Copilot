# ClauseSense — Vendor Risk & Contract Copilot

**An AI-powered contract review assistant that analyzes vendor contracts like a Legal Ops professional**

Course: Generative AI for the Enterprise | Santa Clara University  
Team: Madhav Mundada, Sara Malik, Tanish Jagadheshan

> **Disclaimer:** This is a student project and not legal advice.

---

## Overview

ClauseSense is a fully local, multi-agent Streamlit application that helps SMBs review vendor contracts without expensive legal counsel. Upload a contract PDF and get an explainable risk report with clause evidence, a plain-English summary, auto-drafted negotiation language, and a searchable clause library — all running on your machine with zero API costs and no data leaving your system.

---

## Features

- **Risk Analysis** — Scored risk report with flagged clauses, severity levels (LOW / MED / HIGH / CRITICAL), direct evidence quotes from the contract, and suggested fallback language
- **Plain-English Summary** — Key terms (renewal, termination, liability, indemnity, data/privacy, payment, SLA) summarized for non-lawyers
- **Negotiation Email Draft** — Auto-generated vendor negotiation email with requested changes and fallback clause suggestions based on flagged risks
- **Chat with Contract** — Conversational Q&A grounded strictly in the uploaded contract (no hallucination outside contract context)
- **Clause Library Search** — Semantic search across all indexed contracts; filter by vendor, highlight matching terms
- **Risk Playbooks** — Three configurable review personas with different risk thresholds:
  - **Standard SMB** — Balanced practical review
  - **Strict / Enterprise** — Conservative, flags any deviation from enterprise-standard terms
  - **Light / Consultant** — Critical deal-breakers only

---

## Architecture

```
Upload PDF
    │
    ▼
[Ingest + OCR]  ──► pdfplumber (text PDFs) / pytesseract (scanned PDFs)
    │
    ▼
[Chunker]  ──► Section-aware splitting (regex headers + sentence boundaries, max 1800 chars/chunk)
    │
    ▼
[Embedder]  ──► SentenceTransformers (all-MiniLM-L6-v2, local)
    │
    ▼
[ChromaDB]  ──► Persistent local vector store (per contract + vendor metadata)
    │
    ▼
[Retrieval]  ──► 8 risk-themed semantic queries → top-k chunks per query → deduplicated evidence
    │
    ▼
[LLM Agents via Ollama]
    ├── Risk Review Agent  ──► JSON risk report (score + red flags with evidence)
    ├── Summary Agent      ──► Plain-English bullet summary
    ├── Negotiation Agent  ──► Professional negotiation email
    └── Chat Agent         ──► Grounded contract Q&A with conversation history
    │
    ▼
[SQLite]  ──► Persistent storage of contracts, risk outputs, summaries, negotiation drafts
```

---

## Key Technical Decisions

**Section-aware chunking** — The chunker detects legal section headers (e.g. `1.1 Fees`, `LIMITATION OF LIABILITY`) using regex and splits at sentence boundaries rather than fixed character counts, preventing mid-clause cuts that corrupt meaning.

**Risk-targeted retrieval** — Instead of sending the entire contract to the LLM, 8 risk-themed semantic queries (termination, liability, indemnity, data privacy, payments, SLA, confidentiality, insurance) retrieve only the most relevant chunks. This keeps the prompt under the Ollama context limit (~14k chars) while ensuring coverage of all major risk categories.

**JSON retry logic** — `run_risk_review` uses `tenacity` to retry up to 3 times with exponential backoff if the LLM output fails JSON parsing. Tries `format: json` (Ollama JSON mode) first, falls back to free-text extraction with multi-strategy regex parsing.

**Playbook system** — Risk rules are externalized into a `playbooks.py` config rather than hardcoded prompts, making it easy to swap reviewer personas (SMB vs. Enterprise vs. Consultant) without touching agent logic.

**Persistent state** — Analysis results are saved to SQLite so re-uploading the same contract restores prior outputs without re-running the LLM.

---

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | Streamlit |
| LLM | Ollama (Llama 3.1:8b / Mistral / Phi3 — local) |
| Embeddings | SentenceTransformers (all-MiniLM-L6-v2 — local) |
| Vector Database | ChromaDB (persistent local) |
| PDF Parsing | pdfplumber (text PDFs) + pytesseract / pdf2image (scanned PDFs) |
| Persistence | SQLite |
| Retry Logic | tenacity |

---

## Repository Structure

```
├── app.py                        # Streamlit UI — 4 tabs: Review, Chat, Negotiation, Clause Library
├── requirements.txt
├── core/
│   ├── agents.py                 # LLM agents: risk review, summary, negotiation, chat
│   ├── chunking.py               # Section-aware contract chunker
│   ├── config.py                 # Paths and environment config
│   ├── embeddings.py             # SentenceTransformers wrapper
│   ├── ingest.py                 # PDF extraction with OCR fallback
│   ├── playbooks.py              # Risk review personas and rule sets
│   ├── retrieval.py              # Risk-targeted semantic retrieval
│   ├── storage.py                # SQLite persistence layer
│   └── vectorstore.py            # ChromaDB client and search
└── README.md
```

---

## Setup & Running

### Prerequisites
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Install & Start Ollama
```bash
brew install ollama
ollama serve
```
In a new terminal:
```bash
ollama pull llama3.1:8b
# alternatives: ollama pull mistral  or  ollama pull phi3:latest
```

### Run
```bash
python -m streamlit run app.py
```

### Optional: OCR for Scanned PDFs
```bash
brew install poppler tesseract
pip install pdf2image pytesseract
```

---

## Demo Flow

1. Upload a contract PDF in the **Review** tab
2. Click **Index Contract** — builds the clause library in ChromaDB
3. Click **Analyze Risks** — runs retrieval + LLM risk review + summary
4. Switch to **Chat with Contract** — ask questions grounded in the contract
5. Go to **Clause Library** — search for `auto renewal`, `termination`, `liability cap`
6. Go to **Negotiation Draft** — generate and copy the vendor negotiation email
