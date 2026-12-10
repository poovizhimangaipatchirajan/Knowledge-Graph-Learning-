# 🌾 Iyarkural — Farmer Intelligence Portal (Knowledge Graph RAG)

A bilingual (**Tamil + English**) assistant that helps farmers find Tamil Nadu agricultural government schemes. Instead of plain vector search, it uses a **knowledge graph** of schemes, beneficiaries and benefit types, stored in **Neo4j**, with a **NetworkX** fallback, and generates grounded answers with OpenAI.

Ask *"What subsidy is available for maize farmers?"* or the same question in Tamil, and get the scheme name, benefits, eligibility, funding pattern and source, in the language you asked in.

---

## ✨ Features

- **Knowledge-graph retrieval (Graph RAG):** schemes are linked to who they help and what they offer, so answers come from structured relationships.
- **Neo4j with automatic fallback:** queries Neo4j (e.g. Neo4j Aura) when credentials are set, otherwise searches a local NetworkX graph.
- **Tamil & English:** detects the question's language; Tamil questions are translated to English for retrieval, and the answer is returned in Tamil.
- **Grounded, structured answers:** the model is told to use only retrieved scheme data and to always include *Scheme Name, Benefits, Eligibility, Funding Pattern, Source*.
- **Interactive graph view:** shows the retrieved schemes and their links as an interactive graph (PyVis).
- **Export & share:** download an answer or the whole conversation as a PDF, or email the conversation PDF.

## 🧠 How it works

```
TamilNadu_30_Schemes.pdf
   └─► create_scheme_json.py  ─► data/schemes.json (32 schemes)
          ├─► graph_builder.py  ─► data/knowledge_graph.pkl   (NetworkX, local fallback)
          └─► load_to_neo4j.py  ─► Neo4j graph

Graph model:
   (Scheme) -[:FOR]->    (Beneficiary)
   (Scheme) -[:OFFERS]-> (BenefitType)

Question ─► detect language ─► (Tamil? translate to English)
         ─► search graph (Neo4j Cypher, or NetworkX keyword scoring)
         ─► gpt-4o-mini (temperature 0.2, "use only retrieved data")
         ─► structured answer in the user's language + graph visualization
```

## 🛠️ Tech stack

| Layer | Tool |
|---|---|
| UI | Streamlit |
| Knowledge graph | Neo4j (Cypher) · NetworkX fallback |
| LLM | OpenAI `gpt-4o-mini` |
| Language detection | langdetect |
| PDF parsing | PyMuPDF, pypdf |
| Graph visualization | PyVis |
| PDF export | ReportLab |
| Email | Gmail SMTP |

## 🚀 Getting started

**1. Install dependencies** (Python 3.10+)

```bash
pip install -r requirements.txt
```

**2. Create a `.env` file** in the project root:

```
OPENAI_API_KEY=your_openai_api_key

# Optional: Neo4j (without these, the local NetworkX graph is used)
NEO4J_URI=neo4j+s://<your-instance>.databases.neo4j.io
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your_password

# Optional: to email conversation PDFs (use a Gmail App Password)
EMAIL_ADDRESS=you@gmail.com
EMAIL_APP_PASSWORD=your_app_password
```

**3. Build the knowledge graph** (run from the project root)

```bash
python backend/ingest/graph_builder.py      # creates data/knowledge_graph.pkl
python backend/ingest/load_to_neo4j.py      # optional: loads schemes into Neo4j
```

`data/schemes.json` is already included. To regenerate it from the PDF, run `python backend/ingest/create_scheme_json.py`.

**4. Run the app**

```bash
streamlit run frontend/app.py
```

## 💬 Example questions

- "What subsidy is available for maize farmers?"
- "Which schemes offer grants for training farmers?"
- A question in Tamil, for example about subsidies for paddy farmers

## 📁 Project structure

```
├── frontend/
│   ├── app.py                  # Streamlit UI (chat, graph view, export, email)
│   ├── helpers.py, styles.py   # UI helpers and styling
│   └── assets/                 # Images and animation
├── backend/
│   ├── ingest/                 # PDF → JSON → graph (NetworkX / Neo4j)
│   ├── rag/                    # graph retrieval, translation, answer generation
│   ├── graph/                  # interactive graph visualization
│   └── utils/                  # PDF export and email
├── data/
│   ├── TamilNadu_30_Schemes.pdf
│   └── schemes.json
└── requirements.txt
```

## ⚠️ Note

Scheme details come from the included PDF and may change. Always confirm eligibility and amounts with the official Tamil Nadu Agriculture Department sources.
