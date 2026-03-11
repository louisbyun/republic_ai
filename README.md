# Republic Austin™ — RepAus AI MLOps

**Repository:** [github.com/louisbyun/repausai](https://github.com/louisbyun/repausai)  
**Site:** [republicaus.com](https://republicaus.com) · **Dashboard:** [dashboard.republicaus.com](https://dashboard.republicaus.com)

---

## Overview

**AI Builds. You Profit.**

Republic Austin designs, builds, and operates an **AI Agent platform** and **crypto/stock trading infrastructure**. From agentic AI, MCP (Model Context Protocol), RAG, and automated trading SaaS to backend and cloud DevOps, we deliver enterprise-grade backend and agent platforms.

- **HQ:** Austin, TX, USA  
- **Focus:** AI Agent & Intelligent Automation · Crypto & Stock Trading Systems · Backend & API · Cloud & DevOps  

This repository (**RepAus AI**) is Republic Austin’s **lead/task automation** and **LMOps marketing** system.

- **Dashboard:** Inquiries, sent items, stats, RAG portfolio, **data collection (news)**, **social channels**, and **content distribution** flows. Apple-style UI.
- **AI workers & RAG:** Inquiry capture, proposal drafts, Telegram notifications.
- **Marketing (LMOps):** Crypto news RSS → DB → social channel registration → campaign/copy generation and scheduled publishing (extensible).

---

## System Architecture

High-level architecture: clients hit the public site, dashboard, or contact/email; Nginx terminates TLS and routes to the FastAPI backend, which uses PostgreSQL, ChromaDB (RAG), Telegram, and SMTP.

```
                                    ┌─────────────────────────────────────────────────────────────┐
                                    │                    Users / Clients                           │
                                    └─────────────────────────────────────────────────────────────┘
                                                              │
              ┌───────────────────────────────────────────────┼───────────────────────────────────────────────┐
              │                                               │                                               │
              ▼                                               ▼                                               ▼
    ┌─────────────────────┐                       ┌─────────────────────┐                       ┌─────────────────────┐
    │  republicaus.com     │                       │  dashboard.          │                       │  Contact / Email     │
    │  (Landing · Astro)   │                       │  republicaus.com     │                       │  (Inbound inquiries) │
    │  Solutions, About,    │                       │  (Dashboard · Login) │                       │  → API / Inbox       │
    │  Pricing, Contact    │                       │  Stats, Inquiries,   │                       │  → Telegram alerts   │
    │  → static /dist      │                       │  Sent, RAG, LMOps   │                       │                      │
    └──────────┬──────────┘                       └──────────┬──────────┘                       └──────────┬──────────┘
               │                                              │                                              │
               │              Nginx (80/443, SSL)             │                                              │
               └──────────────────────────────────────────────┼──────────────────────────────────────────────┘
                                                              ▼
                                    ┌─────────────────────────────────────────────────────────────┐
                                    │           FastAPI Backend (Uvicorn :8000)                    │
                                    │  /api/auth · /api/stats · /api/inquiries · /api/sent         │
                                    │  /api/proposal (RAG) · /api/rag · /api/marketing (LMOps)     │
                                    │  /api/contact · /api/prospects                                │
                                    └─────────────────────────────────────────────────────────────┘
                                                              │
         ┌──────────────────┬────────────────────────────────┼────────────────────────────────┬──────────────────┐
         ▼                  ▼                                  ▼                                  ▼                  ▼
    ┌─────────┐      ┌─────────────┐                  ┌─────────────┐                  ┌─────────────┐      ┌─────────────┐
    │PostgreSQL│      │    RAG      │                  │   LMOps     │                  │  Telegram   │      │    SMTP     │
    │ reaus_db │      │  ChromaDB   │                  │ News sources│                  │   Alerts    │      │   (Email)   │
    │ Inquiries│      │ Vector search│                  │ News fetch  │                  │             │      │             │
    │ Sent     │      │ Resume/     │                  │ Channels ·  │                  └─────────────┘      └─────────────┘
    │ Marketing│      │ Portfolio   │                  │ Campaigns   │
    │ Prospects│      │             │                  │ Copy gen    │
    └─────────┘      └─────────────┘                  └─────────────┘
```

### Component Summary

| Component | Description |
|-----------|-------------|
| **republicaus.com** | Astro static build (`frontend/dist`) served by Nginx. Landing pages: Solutions, About, Pricing, Contact. |
| **dashboard.republicaus.com** | FastAPI serves login + dashboard HTML and all `/api/*`. Nginx proxies to port 8000. Apple-style UI. |
| **Contact / Inquiries** | Contact form and email → FastAPI `/api/inquiries` and `/api/contact` → DB, Telegram alert. |
| **RAG** | Resume/portfolio in `data/resume_portfolio/` chunked and indexed in ChromaDB. Query → similar chunks → proposal draft. |
| **LMOps Marketing** | (1) Data: crypto news RSS → `news_items` in DB. (2) Social channels and accounts. (3) Campaigns, copy generation, scheduled publish (stub; extend with social APIs). |

---

## AI Workers

| Worker | Role | Status |
|--------|------|--------|
| **Proposal / response** | Inquiry + RAG (resume/portfolio) → tailored proposal/email draft | ✅ `/api/proposal/draft` |
| **RAG search** | Query/keyword → vector DB → relevant chunks | ✅ `/api/proposal/search` |
| **News aggregation** | Crypto RSS (CoinDesk, Cointelegraph, etc.) → `news_items` | ✅ Seed + `scripts/fetch_crypto_news.py` |
| Service / campaign mgmt | Services, scope, pricing packages | Extensible |
| Chat / follow-up | Lead Q&A, follow-up replies | Planned |
| Lead scoring | Lead scoring, priority list | Planned |
| Calendar | Calendar proposals, booking (e.g. Google Calendar) | Planned |
| Send / follow-up | Send proposals, reminder schedule | Planned |

Proposal drafts are built from **RAG search results + templates**; content not in resume/portfolio is omitted.

---

## RAG (Retrieval-Augmented Generation)

- **Role:** Retrieve resume/portfolio paragraphs relevant to an inquiry and feed them into proposal drafts.
- **Stack:**
  - **Vector DB:** ChromaDB (local `vector_db/`).
  - **Embeddings:** sentence-transformers `all-MiniLM-L6-v2`.
  - **Sources:** `.txt`, `.md` under `data/resume_portfolio/`.
- **Indexing:** `python -m app.ingest` → chunk → embed → store in ChromaDB.
- **API:** `POST /api/proposal/search` (query, top_k), `POST /api/proposal/draft` (inquiry_text, client_name).

Optional: add LangChain chains (input → RAG → prompt → LLM → output) for richer proposal/task generation.

---

## LMOps · Marketing (Data → Channels → Content)

Dashboard menus follow the flow: **data collection → social channels → content distribution**.

| Step | Menu | Description |
|------|------|-------------|
| **1. Data** | News · Trends · Content | RSS source registration, Fetch, list of fetched news. Crypto news seeds included. |
| **2. Social channels** | Crypto · stock channel registration | Promo services (e.g. ai-tradex), channel accounts (Twitter, LinkedIn, Email, etc.). |
| **3. Content** | Scheduled publishing | Campaigns, Korean copy generation (LLM stub), publish (stub → future social API). |

- **DB:** `news_sources`, `news_items` in PostgreSQL `reaus_db`.
- **Seed:** On startup, ai-tradex service + default channels (Email, Twitter, LinkedIn, Blog, Telegram) + **4 crypto news sources** (CoinDesk, Cointelegraph, etc.; see `app/services/marketing_seed.py`).
- **Fetch:** `python scripts/fetch_crypto_news.py` → fetch from ai-tradex RSS → INSERT into `news_items`.
- **Cron (recommended):** 4× daily (e.g. 07:00, 12:00, 18:00, 00:00 KST). Use `scripts/crontab.example`; logs under `logs/cron_fetch_news.log`.
- **API:** `GET/POST /api/marketing/services`, `/api/marketing/channels`, `/api/marketing/accounts`, `.../news-sources`, `POST .../news-sources/{id}/fetch`, `.../news-items`, campaigns, copy generation. See `/docs` for full routes.

---

## LangChain (Optional Extension)

- **Current:** RAG is ChromaDB + sentence-transformers; proposal draft = template + RAG results.
- **Extension:** Use LangChain for **inquiry → RAG → LLM (OpenAI/Ollama) → proposal/task list** pipeline; expose as `/api/worker/*` if desired.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Backend** | FastAPI, Uvicorn |
| **DB** | PostgreSQL (asyncpg, `reaus_db`) or SQLite (aiosqlite) |
| **ORM** | SQLAlchemy 2.x (async) |
| **RAG** | ChromaDB, sentence-transformers (all-MiniLM-L6-v2) |
| **News** | feedparser, httpx (RSS) |
| **Frontend (republicaus.com)** | Astro, Tailwind → `frontend/dist` |
| **Dashboard** | Single-page HTML + vanilla JS, Apple-style UI |
| **Other** | python-dotenv, pydantic-settings, httpx (Telegram), Nginx, Let’s Encrypt |

---

## Project Structure

```
repausai/
├── app/
│   ├── main.py              # FastAPI, CORS, / → dashboard, /static
│   ├── config.py            # .env (pydantic-settings)
│   ├── database.py          # AsyncSession, init_db, get_db
│   ├── ingest.py            # RAG indexing (python -m app.ingest)
│   ├── models/              # Inquiry, SentItem, Prospect, marketing (Service, Channel, NewsSource, NewsItem, Campaign, etc.)
│   ├── schemas/             # Pydantic
│   ├── routers/             # auth, contact, stats, inquiries, prospects, sent, proposal, rag, marketing
│   └── services/            # telegram, email, rag, rag_settings, marketing_seed, news_fetcher, marketing_llm, title_translate
├── frontend/                # republicaus.com (Astro) → dist/
├── dashboard/               # Dashboard index.html (Apple-style)
├── data/
│   ├── resume_portfolio/    # RAG source .txt/.md
│   └── .rag_settings/       # RAG / Google Drive settings
├── static/                  # logo, favicon
├── config/                  # nginx-repaus.conf, repaus-api.service (deploy)
├── scripts/
│   ├── run.sh               # Local uvicorn
│   ├── init_reaus_db.sh     # Create PostgreSQL reaus_db / reaus_user (one-time)
│   ├── fetch_crypto_news.py # Crypto RSS → news_items
│   ├── deploy-server.sh, setup-ssl.sh, check-server.sh
│   └── ...
├── docs/                    # DASHBOARD_STRUCTURE, ssl-nginx, troubleshooting
├── .env, .env.example
├── requirements.txt
└── README.md
```

---

## Environment Variables (.env)

| Variable | Purpose |
|----------|---------|
| `SITE_URL` | Dashboard base URL (e.g. https://dashboard.republicaus.com) |
| `CONTACT_EMAIL` | Inbound inquiry email |
| `MAIL_*` | SMTP (Gmail, etc.) |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | New inquiry → Telegram alert |
| `GH_PAT` | GitHub API / CI |
| `DATABASE_URL` | PostgreSQL: `postgresql+asyncpg://user:pass@host:5432/reaus_db` (encode `@` in password as `%40`). Empty → SQLite |
| `DASHBOARD_LOGIN_USER`, `DASHBOARD_LOGIN_PASSWORD` | Dashboard login |
| `AUTH_SECRET` | Session cookie signing (use a random string in production) |
| `OLLAMA_BASE_URL`, `OLLAMA_TRANSLATE_MODEL` | Optional: title translation (news → Korean) |

---

## API Summary

| Method | Path | Description |
|--------|------|-------------|
| GET | `/` | Login or dashboard (cookie-based) |
| GET | `/health` | Health check |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Current user |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/stats` | inquiries_total, inquiries_new, sent_total |
| GET / POST | `/api/inquiries` | List / create inquiries (create → Telegram) |
| GET / POST | `/api/sent` | List / create sent items |
| GET / POST | `/api/prospects` | Prospects (leads) |
| POST | `/api/contact` | Public contact form → inquiry + optional notify |
| POST | `/api/proposal/draft` | RAG-based proposal draft |
| POST | `/api/proposal/search` | RAG search |
| GET | `/api/rag/status`, `/api/rag/settings` | RAG index status, settings |
| GET / POST | `/api/marketing/services`, `.../channels`, `.../accounts` | LMOps services, channels, accounts |
| GET / POST | `/api/marketing/services/{id}/news-sources`, `POST .../news-sources/{id}/fetch` | News sources, fetch |
| GET | `/api/marketing/services/{id}/news-items` | Fetched news list |
| GET / POST | `/api/marketing/.../campaigns`, `POST /api/marketing/generate-copy` | Campaigns, copy generation |

Full schema: run the app and open http://localhost:8000/docs

---

## One-shot Deploy (republicaus.com)

Point DNS for **republicaus.com**, **www.republicaus.com**, **dashboard.republicaus.com** to the server IP, then:

```bash
cd /home/republicaus
export REPAUS_ROOT=/home/republicaus
export CERTBOT_EMAIL=your@email.com
sudo -E ./scripts/deploy-server.sh
```

The script: Nginx, Certbot, Node → open 80/443 → Python venv, deps, RAG ingest → frontend build → Nginx config → SSL → FastAPI systemd.  
**PostgreSQL:** Before or after deploy, run `sudo -u postgres bash scripts/init_reaus_db.sh` and set `DATABASE_URL` in `.env`.  
Then open https://republicaus.com and https://dashboard.republicaus.com. Use `./scripts/check-server.sh` if something fails.

---

## Local / Manual Setup

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env   # Edit DATABASE_URL etc.
# If using PostgreSQL (one-time):
sudo -u postgres bash scripts/init_reaus_db.sh
.venv/bin/python -m app.ingest   # RAG index (add .txt/.md under data/resume_portfolio/)
./scripts/run.sh
# Optional: .venv/bin/python scripts/fetch_crypto_news.py
```

- Dashboard: http://localhost:8000/  
- API docs: http://localhost:8000/docs  

**Landing:** `cd frontend && npm install && npm run build` → serve `frontend/dist` as republicaus.com (e.g. via Nginx).

---

## CI · SSL · Troubleshooting

- **CI:** `.github/workflows/ci.yml` (push/PR to `main`). Add `GH_PAT` to secrets if needed.
- **SSL:** [docs/ssl-nginx.md](docs/ssl-nginx.md) — Certbot for republicaus.com and dashboard, auto-renewal.
- **Issues:** [docs/troubleshooting.md](docs/troubleshooting.md). On server: `./scripts/check-server.sh`.

---

*Republic Austin · AI Builds. You Profit. · Powered by ai Swing X™*
