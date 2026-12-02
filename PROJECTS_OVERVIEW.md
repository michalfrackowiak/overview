# Projects Overview — Repository Collection

*A structured overview of the collected projects. Each project entry links directly to its GitHub repository. Updated after the pull of 2026-11-29.*

---

## 🔬 Latest Research: Cross-Model Code Generation Comparison (2026-11)

> Project repository: [`ai-chatbot`](https://github.com/michalfrackowiak/ai-chatbot) · Research results: [PR #8](https://github.com/michalfrackowiak/ai-chatbot/pull/8)

Six AI models implemented the identical income/expense feature on the same Next.js chat application. A purpose-built comparison harness (PowerShell orchestration → detached worktrees → isolated PostgreSQL databases per branch → identical unit + Playwright browser suites, with a **mocked model provider** so failures measure code quality, not model API behavior) recorded **75 checks: 62 passed, 9 failed, 4 skipped**, supported by **43 screenshots**.

| PR | Model | Result |
| ---: | --- | --- |
| [PR #4](https://github.com/michalfrackowiak/ai-chatbot/pull/4) | **GPT 6.2 Sol** | **PASS — best (13/13 checks, most defensive money model)** |
| [PR #3](https://github.com/michalfrackowiak/ai-chatbot/pull/3) | GPT 6.2 Astra | PASS (12/12) |
| [PR #1](https://github.com/michalfrackowiak/ai-chatbot/pull/1) | Copilot Fusion GPT 6 Luna | PASS (12/12; richest admin cost governance — 4/4) |
| [PR #5](https://github.com/michalfrackowiak/ai-chatbot/pull/5) | Tencent Hy4 | FAIL (1) — flaky server-action admin sign-in |
| [PR #2](https://github.com/michalfrackowiak/ai-chatbot/pull/2) | Open Code Big Pickle | FAIL (1) — missing `pdfkit` dependency breaks report route |
| [PR #6](https://github.com/michalfrackowiak/ai-chatbot/pull/6) | Nemotron 3.5 Lightning | FAIL (7) — NL parser returns `null`; missing `"use client"` breaks routes |

**Key takeaways**
- Data-entry, form and API flows are broadly sound across models; the chat composer worked on all six branches.
- **Report generation is the least consistent surface** (external dependency handling is a recurring failure point).
- **AI cost governance (admin AI-spend + usage limits)** is the strongest differentiator of higher-order planning ability: only Luna implemented admin-cap precedence with a unit test; three models shipped full spend/limit panels; Nemotron shipped neither.
- Natural-language transaction parsing is the most discriminating unit check — a passing browser demo can mask a broken domain function.
- **Ranking:** GPT 6.2 Sol ≥ GPT 6.2 Astra ≈ Copilot GPT 6 Luna > Tencent Hy4 ≈ Open Code Big Pickle > Nemotron 3.5 Lightning.

---

## 🏨 AI Hotel Receptionist Systems

### [hotel-ai](https://github.com/michalfrackowiak/hotel-ai) — flagship bilingual reception platform
AI hotel receptionist for room reservations in **English and Polish**: Django booking engine + staff admin, browser chat and voice pages with editable recognition results, handover to human staff. Optional integrations: OpenAI-compatible models or Ollama, **Piper TTS + Vosk ASR**, Google Calendar sync, email/SMS confirmations, inbound phone booking, Google guest sign-in.
**Stack:** Python, **Django 5.2** (apps: `reception`, `bookings`, `guest_accounts`, `telephony`, `model_providers`, `speech_controller`), SQLite, Gunicorn + Whitenoise, Twilio, Google API, Docker Compose with per-service overlays (`compose.*.yaml`), PyJWT.

### [hotel-ai-alpha](https://github.com/michalfrackowiak/hotel-ai-alpha)
AI receptionist for voice and chat reservations (EN/PL) — the "alpha" iteration with Google Calendar OAuth integration.
**Stack:** Python 3.12, **Django 5.2 + Django REST Framework**, Gunicorn, Whitenoise, httpx, google-api-python-client + OAuth, pytest + ruff, Docker Compose.

### [hotel-ai-claude](https://github.com/michalfrackowiak/hotel-ai-claude)
Hotel AI variant built with Claude-assisted development; dual-LLM backend and telephony.
**Stack:** Python, **Django 4.2 + DRF** (CORS, filters, allauth, local `django-openline` package), **OpenAI + Anthropic SDKs**, Google API client, **Twilio**, nginx + Gunicorn + Whitenoise, Docker Compose (prod variant), pytest.

### [hotel-ai-agent](https://github.com/michalfrackowiak/hotel-ai-agent)
Agent-oriented hotel assistant with a browser-automation test layer.
**Stack:** JavaScript ES modules on **Node.js ≥ 24** (`node --test`), **Playwright** (E2E + Playwright MCP for headless browser automation), Django backend (`django_server/`) served via Docker.

### [hotel-voice-agent](https://github.com/michalfrackowiak/hotel-voice-agent) & [openline](https://github.com/michalfrackowiak/openline) (sibling projects)
Self-hosted voice platform: an Android phone's SIM becomes a programmable phone line; Android speech client streams voice to a server API.
**Stack (server):** **Node.js ≥ 22 + TypeScript**, Express 5, WebSockets (`ws`), Zod, tsx/tsc, Vitest, **@google/genai (Gemini)**. **Stack (client):** Kotlin/Android, **Vosk offline ASR**, WebSocket streaming. Docs site + desktop simulator.

### [Django_HMS](https://github.com/michalfrackowiak/Django_HMS) — classic hotel management system
Server-rendered hotel booking/management: room & category admin, availability, bookings with payment status, REST API for rooms, Stripe Checkout, SendGrid booking emails.
**Stack:** Python, **Django 3.x + Django REST Framework**, django-allauth, PostgreSQL (psycopg2), Stripe, SendGrid, Gunicorn + Whitenoise, django-heroku, PyLint/autopep8.

### [Neptunoff2023](https://github.com/michalfrackowiak/Neptunoff2023) — Google Workspace hotel operations + Booking.com automation
Reservation management driven from Google Sheets/Calendar/Tasks with HTML dialogs & sidebars, POS sheet interface, plus a **Node.js companion API** that scrapes/automates Booking.com (OAuth flow, cookie persistence, room import queue) and polls Gmail.
**Stack:** **Google Apps Script (V8)** with advanced services (Sheets v4, Calendar v3, Docs, Drive, Admin Directory, Tasks) and the `RangeListApp` library; bundled Bootstrap/jQuery/Moment/daterangepicker. **Companion:** Node ~21, Express 4 + HTTPS (self-signed certs), **Puppeteer 21 + stealth/adblocker plugins**, googleapis/google-auth-library/google-spreadsheet, `child_process.fork` job queue driven by shell loops + xdotool.

---

## 🔍 RAG & AI Retrieval

### [hotelrag](https://github.com/michalfrackowiak/hotelrag) — production-shaped hotel RAG pipeline
Hotel-domain retrieval-augmented generation with pinned, reproducible dependencies, migrations, evals and ADR documentation.
**Stack:** Python 3.11, **FastAPI + Uvicorn**, SQLAlchemy 2.0 + Alembic, PostgreSQL (psycopg2), Pydantic v2, **LangChain 1.5 + Ollama**, **FAISS** vector search, Pandas/Matplotlib/Seaborn/Plotly, Streamlit UI, Docker Compose, pytest + evals.

### [hotel-rag](https://github.com/michalfrackowiak/hotel-rag) — earlier prototype of the same concept
**Stack:** Python, FastAPI + SQLAlchemy, LangChain (community + Ollama), FAISS, Streamlit, Pandas/Matplotlib/Seaborn (unpinned requirements).

---

## 💬 Web Applications

### [ai-chatbot](https://github.com/michalfrackowiak/ai-chatbot) — AI chat app + the comparison research base
Next.js chat application with artifacts, streaming assistant responses and admin usage panels — the shared baseline for the cross-model research above.
**Stack:** **TypeScript, Next.js 15 (App Router, Turbopack), React 19**, **Vercel AI SDK v4 + xAI (Grok)**, PostgreSQL via Vercel Postgres + **Drizzle ORM**, Tailwind + Radix/shadcn + CodeMirror 6, Vercel Blob/Analytics/OpenTelemetry, Playwright, Biome/ESLint.

### [orchid-fire-trail-ember](https://github.com/michalfrackowiak/orchid-fire-trail-ember)
Full-stack app-builder workspace with embedded database and auth.
**Stack:** **TypeScript, TanStack Start (React 19, Router/Query/Table), Vite 8, Nitro**, Tailwind CSS 4 + Radix/shadcn, react-hook-form + **Zod 4**, Recharts, Zustand, PostgreSQL via pg/Kysely + **PGlite**, **better-auth** + jose, ESLint 9/Prettier, node:test, Playwright, Vercel deploy.

### [developing-a-fullstack-app-with-the-gemini-api-4022609](https://github.com/michalfrackowiak/developing-a-fullstack-app-with-the-gemini-api-4022609) — "Travel Companion"
Destination suggestions from a location or an uploaded landmark image, with a Gemini function-calling weather description endpoint.
**Stack:** Python **FastAPI + Uvicorn** backend calling **Gemini API (gemini-2.5-flash)**; vanilla JS/HTML/CSS frontend with Bootstrap CDN; `GEMINI_API_KEY` env.

---

## 🛠 Developer & Security Tooling

### [artex-global](https://github.com/michalfrackowiak/artex-global) — ARTEX Global Edition
Autonomous penetration-testing system driven by LLM multi-agents: agent orchestration, detection modules, MITM proxy, DNS tooling, database layer.
**Stack:** **Go 1.26** (pgx/v5, modernc.org/sqlite, gorilla/websocket, golang-jwt, miekg/dns + dnsx, **go-mitmproxy**, klauspost/compress) + Next.js frontend; Docker & docker-compose incl. benchmark profile.

### [github-tool](https://github.com/michalfrackowiak/github-tool)
Discovers GitHub repositories ranked by popularity **and recent star growth** (stars-gained-in-window is not natively reported); link-out MVP through resumable crawler, trend engine, web UI, README extraction, saved searches.
**Stack:** **Python 3.11+**, FastAPI + Uvicorn, Jinja2, httpx (GitHub API), setuptools packaging + console scripts, PyInstaller exe builds, Dockerfile/Makefile, pytest + ruff.

### [voiceloop](https://github.com/michalfrackowiak/voiceloop) — human-in-the-loop improvement for voice agents
Reference implementation of a reviewed improvement loop: capture turn events → identify failures → prepare review/training data → evaluate candidates → gated release. Working components with synthetic rehearsals; **not production-ready** (real training/serving and live traffic remain open).
**Stack:** **Python 3.11+**, FastAPI + Uvicorn services, Pydantic v2 + pydantic-settings, jsonschema, structlog, httpx; hatchling packaging + uv lock, shared `voiceloop_common` + SDK; pytest (+hypothesis), ruff, mypy, pre-commit, Docker Compose.

### [voice-agent-mobile](https://github.com/michalfrackowiak/voice-agent-mobile)
On-device Android voice agent with offline speech pipeline.
**Stack:** **Kotlin/Android** (Gradle Kotlin DSL, KSP), **Vosk** offline ASR, Room persistence, libadb-android (wireless-ADB audio bootstrap), BouncyCastle/Conscrypt/HiddenApiBypass.

### [chrome-app-samples](https://github.com/michalfrackowiak/chrome-app-samples)
Google Chrome API samples (extensions/apps demos) with a shared `libraries/` folder.
**Stack:** JavaScript/HTML/CSS; no build tooling required.

---

## 🎓 Learning, Collection & Portfolio

### [awesome-llm-apps](https://github.com/michalfrackowiak/awesome-llm-apps)
Curated collection of AI agent/LLM app examples: RAG tutorials, voice agents, MCP agents, agentic UI, starter agents.
**Stack:** Python; per-example manifests (OpenAI/Anthropic/Gemini APIs, LangChain/LlamaIndex, Streamlit, vector stores, Whisper/LiveKit, MCP).

### [gemini-api-tool-and-function-calling-2031422](https://github.com/michalfrackowiak/gemini-api-tool-and-function-calling-2031422)
LinkedIn Learning course repository: Gemini function calling, tool use, Google Search grounding — numbered runnable Python examples.

### [stable-diffusion](https://github.com/michalfrackowiak/stable-diffusion) — CompVis Stable Diffusion v1
The original latent-diffusion text-to-image model codebase with training/sampling scripts and the official model card.
**Stack:** Python 3.8, **PyTorch 1.11 + CUDA 11.3**, PyTorch Lightning, Hugging Face diffusers/transformers, taming-transformers + OpenAI CLIP, OmegaConf/einops/kornia, Conda env (`environment.yaml`).

### [overview](https://github.com/michalfrackowiak/overview)
Portfolio README (AI engineering & cloud architecture) indexing the hotel and AI projects — no application code.

### [rollboxgame](https://github.com/michalfrackowiak/rollboxgame)
Beginner tutorial for building a Roblox obby and keeping its files on GitHub.
**Stack:** Roblox Studio / Lua (documentation only).

### [my-new-mario2](https://github.com/michalfrackowiak/my-new-mario2) — MARIO-2
Browser 2D platformer with all visuals and music synthesized at runtime.
**Stack:** **Vanilla JavaScript, HTML5 Canvas, Web Audio API** — zero dependencies, no build step.

---

## 📁 Placeholders & Workspaces

| Project | Status |
| --- | --- |
| [neptunjg](https://github.com/michalfrackowiak/neptunjg) | README-only placeholder (`system2034`) — no code yet |
| [hotel-agentic-rag](https://github.com/michalfrackowiak/hotel-agentic-rag) | README-only placeholder for a hotel agentic-RAG project |
| copilot-worktrees | Workspace folder holding local copies/worktrees of sibling repositories — not an independent codebase |

---

*27 GitHub repositories are indexed here; `copilot-worktrees` is a local workspace note, not an independent repository.*
