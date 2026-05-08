<div align="center">

# DynamicAtlas

### RAG + SQL routing in one chat interface

</div>

**DynamicAtlas** is a **local-first** app for natural-language questions over **SQL tables** and **vector search** in one place. **Ollama** runs the LLM and embedding models on your machine, **LlamaIndex** exposes a Text-to-SQL engine and RAG indexes together, **SQLAlchemy** keeps CSV-backed data in **in-memory SQLite**, and **Streamlit** provides the sidebar, chat, and live table previews.

Ask aggregations (“which row has the max value?”) or semantic queries (“tell me about…”); the assistant can route with the LLM (**SQL** vs **RAG** tools) or try **SQL first** and fall back to RAG when the SQL answer does not look reliable (`is_sql_result_satisfactory` in `database.py`).

<p align="center">
  <video controls muted playsinline width="85%" preload="metadata" src="https://raw.githubusercontent.com/yogitaranwa/DynamicAtlas/main/demo.mp4">
    <a href="https://github.com/yogitaranwa/DynamicAtlas/blob/main/demo.mp4">Open demo video</a>
  </video>
</p>

<p align="center">
  <img src="./Diagrams/rag-sql-router.svg" alt="RAG + SQL router overview" width="720" />
</p>

---

## Problem

Structured answers (filters, joins, counts) and semantic answers (similar text, paraphrases) usually mean **different tools**. Switching between a SQL client, notebooks and a chat UI breaks focus.

## Solution

**DynamicAtlas** wires **Text-to-SQL** and **vector RAG** as LlamaIndex tools over the same session: one Streamlit app, one Ollama endpoint, shared schema and document index.

| Layer | Stack |
|-------|--------|
| **UI** | Streamlit |
| **Orchestration** | LlamaIndex (`NLSQLTableQueryEngine`, `VectorStoreIndex`, `QueryEngineTool`) |
| **Models** | Ollama (LLM + embeddings) |
| **Data** | SQLite in-memory · SQLAlchemy `StaticPool` |

---

## Overview

- **CSV → tables + vectors** — upload CSVs to create typed tables and optional row text in the index.
- **Sample text** — built-in city blurbs for RAG demos without files.
- **Routing** — “Let LLM decide” between `sql_tool` and `rag_tool`, or **SQL first** then RAG.
- **Example DB** — one-click `city_stats` seed for quick SQL demos.

---

## Architecture

```mermaid
flowchart LR
  subgraph ui [Streamlit]
    Chat[Chat + router]
    Side[Sidebar]
    DBView[Table preview]
  end
  subgraph local [Local]
    Oll[Ollama]
    Mem[(SQLite)]
  end
  Side --> Oll
  Chat --> Oll
  Chat --> Mem
  DBView --> Mem
  Chat -->|sql_tool| Mem
  Chat -->|rag_tool| V[VectorStoreIndex]
  V --> Oll
```

1. Configure Ollama URL and **Load Models** (sets `Settings.llm` / `Settings.embed_model`).
2. Load sample text, CSVs, or **Setup Example SQL Database**.
3. Ask in the chat; results append to conversation history.

---

## Project structure

```
.
├── ui.py                   # Streamlit app
├── database.py             # SQLite helpers, CSV import, SQL quality check
├── embeddings.py           # Vector index (sample docs + CSV rows)
├── ollama_integration.py   # Ollama health, model lists, model load
├── requirements.txt
├── demo.mp4                # Walkthrough 
└── Diagrams/
    ├── rag-sql-router.svg
    └── pipeline.webm         # architecture pipeline (gif)
```

---

## Getting started

**Prerequisites:** Python 3.11+, Ollama

```bash
git clone https://github.com/yogitaranwa/DynamicAtlas.git
cd DynamicAtlas
pip install -r requirements.txt
```

Start Ollama, pull models (examples):

```bash
ollama serve
ollama pull qwen2.5-coder:7b
ollama pull all-minilm
```

Run the app:

```bash
streamlit run ui.py
```

Open the URL Streamlit prints (often `http://localhost:8501`).

---

## Usage

1. Sidebar: confirm Ollama is up → **Load Models**.
2. Add data: **sample city information**, **upload CSV** → **Process CSV Files**, or **Setup Example SQL Database**.
3. Pick **Let LLM decide** or **SQL first, then RAG**.
4. Example questions: *“Which city has the highest population?”* (SQL) · *“Tell me about Los Angeles.”* (RAG).

**Troubleshooting:** If Ollama fails to connect, check `ollama serve` and port `11434`. If routing fails, ensure models are loaded and tables exist. CSV columns are normalized to lowercase snake_case.

---

## Contributing

Issues, ideas and pull requests are welcome. Please open a [GitHub Issue](https://github.com/yogitaranwa/DynamicAtlas/issues) for bugs or feature requests.

---

## Author

<div align="center">

**[Yogita Kumari](https://github.com/yogitaranwa)** · B.Tech. CSE, IIIT Manipur (2023–2027)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/yogita-kumari7)
[![Portfolio](https://img.shields.io/badge/Portfolio-yogitakumari.vercel.app-4285F4?style=flat-square&logo=google-chrome&logoColor=white)](https://yogitakumari.vercel.app)
[![Instagram](https://img.shields.io/badge/Instagram-Art_Gallery-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/my_graphites_grit)

</div>

---

## License

This project is **open source** and released under the **MIT License**. You are free to use, modify and distribute it with attribution.

---

<p align="center">
  <i>Made with integrity🤍 built for questions over both structured rows & unstructured text.</i><br />
  <sub><a href="https://github.com/yogitaranwa">Yogita Kumari</a></sub>
</p>
