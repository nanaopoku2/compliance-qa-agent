# ⚖️ Compliance Document Q&A Agent

> **Upload any regulatory PDF → ask questions in plain English → get cited answers.**  
> Built for compliance, legal, and operations teams at regulated financial institutions who need fast, accurate answers from dense regulatory documents — without reading 200 pages.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)
![Claude](https://img.shields.io/badge/Claude-Sonnet%204-orange?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20Store-purple?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-1.35%2B-red?style=flat-square&logo=streamlit)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## The Problem

Compliance teams at regulated firms (DFSA, FCA, SEC, MAS, etc.) work with hundreds of pages of regulatory rulebooks, internal AML policies, KYC procedures, and product prospectuses.

When a question arises — *"How long must we retain KYC records?"* or *"What triggers Enhanced Due Diligence?"* — the answer requires manually searching through dense legal documents. This takes time, introduces risk, and doesn't scale across a team.

## The Solution

This agent lets you **upload any regulatory PDF** and **ask questions in plain English**. It returns precise, cited answers — telling you exactly which page the information came from.

Built on a **RAG (Retrieval-Augmented Generation)** architecture:
- **ChromaDB** handles semantic search over document chunks
- **Claude AI** reads the relevant excerpts and generates professional, cited answers
- **Multi-turn conversation** allows follow-up questions without re-uploading

---

## Demo

```
Question: "What are the penalties for AML non-compliance?"

Answer:
According to the document, the DFSA may impose the following penalties
for failure to comply with AML/CTF requirements:

**Financial Penalties:** Up to USD 10 million per breach (Page 7)

**Regulatory Actions:**
- Formal warning
- Suspension or withdrawal of the firm's authorisation
- Public censure
- Referral to criminal authorities

**Individual Liability:** Officers and employees responsible for compliance
failures may face personal prohibition from DIFC functions, personal
financial penalties, and criminal referral. (Page 7)

The DFSA considers severity, duration, degree of responsibility, and
financial benefit gained when determining penalties. (Page 7)

📌 Cited Sources: Pages 7
```

---

## Architecture

```
                    ┌─────────────────────────────┐
                    │      PDF Upload              │
                    └────────────┬────────────────-┘
                                 │
                    ┌────────────▼────────────────-┐
                    │  PyMuPDF Extractor            │
                    │  Page-by-page text extraction │
                    └────────────┬─────────────────┘
                                 │
                    ┌────────────▼─────────────────┐
                    │  Text Chunker                 │
                    │  600 chars · 120 overlap      │
                    └────────────┬─────────────────┘
                                 │
                    ┌────────────▼─────────────────┐
                    │  ChromaDB Vector Store        │
                    │  all-MiniLM-L6-v2 embeddings  │
                    │  Persistent local storage      │
                    └────────────┬─────────────────┘
                                 │
            ┌────────────────────┼──────────────────────┐
            │                    │                      │
   Question arrives     Semantic search          Retrieved
            │            top-K chunks            with relevance
            └────────────────────┼──────────────────────┘
                                 │
                    ┌────────────▼─────────────────┐
                    │  Claude claude-sonnet-4       │
                    │  Compliance-tuned prompt      │
                    │  Reads raw + parsed context   │
                    └────────────┬─────────────────┘
                                 │
                    ┌────────────▼─────────────────┐
                    │  Structured Answer            │
                    │  ├── Cited answer             │
                    │  ├── Source pages             │
                    │  └── Compliance flags         │
                    └─────────────────────────────-┘
```

---

## Quickstart

### 1. Clone and install

```bash
git clone https://github.com/nanaopoku2/compliance-qa-agent
cd compliance-qa-agent
pip install -r requirements.txt
```

### 2. Set environment variable

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

### 3a. Generate the sample document

```bash
python generate_sample_doc.py
# Creates: sample_docs/DFSA_AML_Compliance_Guide_Sample.pdf
```

### 3b. Run CLI test (no UI needed)

```bash
python test_qa.py
# Ingests sample PDF and runs 5 test questions
```

### 3c. Launch the Streamlit web app

```bash
streamlit run app.py
# Opens http://localhost:8501
```

Upload any PDF from the sidebar, then ask questions in the chat interface.

---

## Supported Document Types

| Document Type | Examples |
|---------------|----------|
| Regulatory rulebooks | DFSA AML Module, FCA SYSC, SEC Regulations |
| Internal compliance policies | AML Policy, KYC Procedure Manual |
| Product documents | Prospectus, IM, Fund documentation |
| Legal agreements | ISDA, CSA, Custodian agreements |
| Audit reports | Compliance review findings |
| Onboarding packs | Client terms, regulatory disclosures |

---

## Key Features

- **Multi-document support** — index and query multiple PDFs, switch between them in one click
- **Source-cited answers** — every answer references the exact page it came from
- **Multi-turn conversation** — ask follow-ups; Claude remembers prior answers in the session
- **Relevance scoring** — see which document chunks were most relevant to each question
- **Persistent vector store** — ChromaDB saves to disk; documents survive app restarts
- **Source filtering** — focus search on one document or search across all indexed docs
- **Sample document included** — DFSA-style AML compliance guide for out-of-the-box testing

---

## File Structure

```
compliance-qa-agent/
├── rag_engine.py            # Core: PDF ingestion, chunking, ChromaDB, Claude Q&A
├── app.py                   # Streamlit web app
├── generate_sample_doc.py   # Generates a realistic DFSA AML sample PDF
├── test_qa.py               # CLI test: ingest + 5 questions
├── requirements.txt         # Dependencies
├── sample_docs/             # Put PDFs here for testing
│   └── DFSA_AML_Compliance_Guide_Sample.pdf  (generated)
├── chroma_db/               # Auto-created: persistent vector store
└── README.md
```

---

## Design Decisions

**Why ChromaDB with local embeddings?**  
ChromaDB's default `all-MiniLM-L6-v2` embedding model runs locally — no OpenAI or external embedding API needed. This reduces cost and latency for document search, while keeping sensitive compliance documents off external servers.

**Why pass both raw text AND parsed chunks to Claude?**  
The regex parser provides structured field extraction for speed. But Claude also sees the full surrounding context of each chunk — so it catches meaning the structure alone misses (e.g. linking a deadline on page 3 to a definition on page 1).

**Why 600-char chunks with 120-char overlap?**  
Regulatory documents have dense paragraphs with many cross-references. Smaller chunks improve retrieval precision; overlap prevents answers from being split across chunk boundaries. This ratio was tuned for compliance document density.

**Why persistent ChromaDB?**  
Ingesting a large PDF can take 5-10 seconds. Persisting the vector store means the user only ingests once — subsequent queries are instant.

---

## Skills Demonstrated

| Skill | Where |
|-------|-------|
| RAG architecture design | `rag_engine.py` — full pipeline |
| Vector database (ChromaDB) | `ingest_pdf()`, `retrieve_chunks()` |
| PDF extraction (PyMuPDF) | `extract_text_from_pdf()` |
| LLM prompt engineering | `SYSTEM_PROMPT` — compliance-domain tuning |
| Multi-turn conversation | `conversation_history` in `ask()` |
| Streamlit app with state | `app.py` — session state, chat UI |
| Domain knowledge (DFSA/AML) | Sample doc, suggested questions, system prompt |
| End-to-end AI project (ASDLC) | Ingestion → retrieval → generation → UI |

---

## Extending This Project

- **API mode**: Wrap `rag_engine.py` in a FastAPI service for integration with internal portals
- **Multi-language**: Add Arabic/French support — Claude handles multilingual Q&A natively
- **Email ingestion**: Pipe regulatory update emails directly into the document store
- **Slack bot**: Expose the Q&A engine as a Slack slash command for compliance teams
- **Audit logging**: Log all Q&A interactions to a database for compliance audit trail
- **Access control**: Add document-level permissions (e.g. only MLRO can query STR docs)

---

## About

Built by **Bright Opoku** as part of an AI portfolio targeting financial services automation.

Demonstrates practical RAG implementation tailored to a DFSA-regulated brokerage environment — the exact use case for the AI Business Analyst role at Market Securities.

- GitHub: [github.com/nanaopoku2](https://github.com/nanaopoku2)
- LinkedIn: [linkedin.com/in/bright-opoku](https://www.linkedin.com/in/bright-opoku-a1523a94/)
- Email: nanaopoku396@gmail.com

---

*Built with Python · Claude AI (Anthropic) · ChromaDB · PyMuPDF · Streamlit*
#   c o m p l i a n c e - q a - a g e n t  
 