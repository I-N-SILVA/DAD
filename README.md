<div align="center">

# DAD: X Content RAG Studio

**Local-first X (Twitter) content engine powered by ChromaDB voice retrieval, Playwright research agents, FastAPI, and Next.js.**

<p>
  <a href="#quickstart">Quickstart</a> ·
  <a href="#why-local-rag">Why Local RAG?</a> ·
  <a href="#workflows">Workflows</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="NEW_FEATURES.md">Advanced Features</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/FastAPI-0.104-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=next.js" alt="Next.js 14">
  <img src="https://img.shields.io/badge/Vector%20DB-ChromaDB-ff6f00?style=flat-square" alt="ChromaDB">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License"></a>
</p>

</div>

---

## Why Local RAG?

Generic AI tweet generators sound like generic AI because they prompt a model cold without your real writing archive or live research. **DAD** indexes your actual X archive and research notes into a local **ChromaDB** vector store, dispatches **Playwright** browser agents to read live sources, scores drafts against historical engagement patterns, and queues everything in a **Next.js 14** approval studio before a single post touches your account.

| | DAD (Local RAG Studio) | Cloud "AI Tweet Writer" SaaS |
| :--- | :--- | :--- |
| **Voice fidelity** | Retrieves your real past posts & notes via ChromaDB embeddings | Generic few-shot prompt templates |
| **Live research** | Headless Playwright agents read & index target URLs locally | Hallucinates or relies on stale training data |
| **Data ownership** | 100% local SQLite + ChromaDB (`data/`), BYO Claude/X keys | $49+/mo subscription locking your archive |
| **Outbound safety** | Approval queue + pre-post engagement scoring (0-100) | Blind auto-posting |

## Quickstart

### 1. Backend & RAG Engine (FastAPI + ChromaDB + Playwright)

```bash
git clone https://github.com/I-N-SILVA/DAD.git
cd DAD

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install chromium

cp config/config.example.yaml config/config.yaml
# Add your ANTHROPIC_API_KEY (and optional X API credentials) to config/config.yaml

python scripts/init_system.py
python -m backend.main
```

The REST API and Swagger docs start at `http://localhost:8000/docs`.

### 2. Web Studio (Next.js 14 + Tailwind + Recharts)

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:3000` for the full approval queue, analytics charts, competitor gap radar, and visual card generator. *(Prefer a lightweight Python ops panel? Run `streamlit run dashboard/app.py` on `:8501`.)*

### 3. Optional: Seed Your Real Voice from Your X Archive

```bash
python scripts/import_twitter_archive.py --archive-path /path/to/twitter-archive.zip
```

## What Is Inside

- **Voice-matched RAG (`rag/`):** `sentence-transformers` + `ChromaDB` semantic retrieval pulls your sharpest historical hooks and domain notes into every Claude generation pass.
- **Autonomous browser research (`automation/`):** Playwright workflows scrape target URLs, RSS feeds, and competitor timelines into structured research briefs.
- **Pre-post scoring & ML timing (`content/`):** Scores drafts `0-100` against your historical engagement curve and schedules slots via `APScheduler`.
- **Competitor content-gap analysis:** Tracks target accounts in SQLite and highlights high-performing topics you have not covered yet.
- **Approval-first web studio (`frontend/`):** Next.js 14 + Radix UI + Recharts interface for reviewing, editing, generating quote/stat cards, and scheduling threads.
- **macOS background daemon (`scripts/install_service.py`):** Optional `launchd` service for morning 8:00 AM content briefings and 2-hour trend sweeps.

## Workflows

Run any automation job on demand from the CLI:

```bash
# Morning trend + news briefing -> draft queue
python -m automation.workflows.morning_briefing

# Deep-read specific URLs with Playwright and index insights into ChromaDB
python -m automation.workflows.research_agent --urls "https://example.com/post-1,https://example.com/post-2"

# Scan competitor timelines for content gaps
python -m automation.workflows.competitor_intel

# Generate voice-matched drafts on a specific topic
python scripts/generate_tweets.py --topic "local-first AI agents"
```

## Architecture

```text
DAD/
├── frontend/        Next.js 14 + TypeScript + Tailwind + Radix UI + Recharts studio (:3000)
├── backend/         FastAPI REST server, SQLAlchemy models, Pydantic schemas (:8000)
├── rag/             Sentence-Transformers embeddings, document chunker, ChromaDB retriever
├── automation/      Playwright research agents, APScheduler cron jobs, workflow runners
├── content/         Claude generation pipeline, style matcher, 0-100 engagement scorer
├── integrations/    Tweepy X API client, Anthropic client, RSS/web scrapers
├── dashboard/       Optional Streamlit quick-ops dashboard (:8501)
├── scripts/         System init, X archive importer, launchd service installer
└── config/          config.example.yaml (real keys stay gitignored in config.yaml)
```

Deep-dive docs: [QUICKSTART.md](QUICKSTART.md) · [NEW_FEATURES.md](NEW_FEATURES.md) · [DEVELOPMENT.md](DEVELOPMENT.md)

## License

MIT. See [LICENSE](LICENSE). Bookmarking for your own content pipeline? Drop a star at the top right so you can find it later.
