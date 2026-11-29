# Repository Overview — Projects Collection

*A curated index of all projects in this collection, with the latest research summary on top. Each project has its full README in this repository as `<project-name>.md`; the complete structured overview lives in [`PROJECTS_OVERVIEW.md`](PROJECTS_OVERVIEW.md) and the full research document in [`ai-chatbot-research.md`](ai-chatbot-research.md).*

---

## 🔬 Latest Research: Cross-Model Code Generation Comparison (2026-11)

> Full report: [`ai-chatbot-research.md`](ai-chatbot-research.md) · Raw data: [`ai-chatbot.md`](ai-chatbot.md)

Six AI models implemented the identical income/expense feature on the same Next.js chat application. A purpose-built comparison harness (PowerShell orchestration → detached worktrees → isolated PostgreSQL database per branch → identical unit + Playwright browser suites, with a **mocked model provider** so failures measure code quality, not model API behavior) recorded **75 checks: 62 passed, 9 failed, 4 skipped**, supported by **43 screenshots**.

| PR | Model | Result |
| ---: | --- | --- |
| #4 | **GPT 6.2 Sol** | **PASS — best (13/13 checks, most defensive money model)** |
| #3 | GPT 6.2 Astra | PASS (12/12) |
| #1 | Copilot Fusion GPT 6 Luna | PASS (12/12; richest admin cost governance) |
| #5 | Tencent Hy4 | FAIL (1) — flaky server-action admin sign-in |
| #2 | Open Code Big Pickle | FAIL (1) — missing `pdfkit` dependency breaks report route |
| #6 | Nemotron 3.5 Lightning | FAIL (7) — NL parser returns `null`; missing `"use client"` breaks routes |

**Key takeaways**
- Data-entry, form and API flows are broadly sound across models; the chat composer worked on all six branches.
- **Report generation is the least consistent surface** (external dependency handling is a recurring failure point).
- **AI cost governance** (admin AI-spend panel + usage limits) is the strongest differentiator of higher-order planning ability; natural-language transaction parsing is the most discriminating unit check.
- **Ranking:** GPT 6.2 Sol ≥ GPT 6.2 Astra ≈ Copilot GPT 6 Luna > Tencent Hy4 ≈ Open Code Big Pickle > Nemotron 3.5 Lightning.

**Test-harness stack:** TypeScript/Next.js 15 + React 19 + Drizzle ORM/PostgreSQL (application); PowerShell orchestration, `node:test` via tsx, Playwright 1.65.1 + Chromium, per-branch JSON result recorder and generated reports (harness).

---

## 🏨 AI Hotel Receptionist Systems

| Project | Summary | Stack |
| --- | --- | --- |
| [hotel-ai](hotel-ai.md) | Flagship bilingual (EN/PL) reception platform: booking engine, chat + voice pages, staff workflows, handover, integrations | Python, Django 5.2, SQLite, Piper TTS + Vosk ASR, Twilio, Google API, Docker Compose overlays |
| [hotel-ai-alpha](hotel-ai-alpha.md) | Alpha iteration of the receptionist with Google Calendar OAuth | Python 3.12, Django 5.2 + DRF, Gunicorn, pytest + ruff, Docker |
| [hotel-ai-claude](hotel-ai-claude.md) | Variant with dual-LLM backend (OpenAI + Anthropic) and telephony | Django 4.2 + DRF, OpenAI/Anthropic SDKs, Twilio, nginx, pytest |
| [hotel-ai-agent](hotel-ai-agent.md) | Agent-oriented assistant with browser-automation test layer | Node.js ≥ 24, Playwright (E2E + MCP), Django backend, Docker |
| [hotel-voice-agent](hotel-voice-agent.md) / [openline](openline.md) | Self-hosted voice API: Android SIM as programmable phone line | Node.js ≥ 22 + TypeScript, Express 5, WebSockets, Gemini; Kotlin/Android + Vosk |
| [Django_HMS](Django_HMS.md) | Classic hotel management: rooms, bookings, REST API, payments, email | Python, Django 3.x + DRF, PostgreSQL, Stripe, SendGrid |
| [Neptunoff2023](Neptunoff2023.md) | Google Workspace hotel operations + Booking.com automation | Google Apps Script (V8); Node companion: Express + Puppeteer 21, googleapis |

## 🔍 RAG & AI Retrieval

| Project | Summary | Stack |
| --- | --- | --- |
| [hotelrag](hotelrag.md) | Production-shaped hotel RAG pipeline with migrations, evals and ADRs | Python 3.11, FastAPI, SQLAlchemy + Alembic, PostgreSQL, LangChain + Ollama, FAISS, Streamlit |
| [hotel-rag](hotel-rag.md) | Earlier prototype of the same concept | Python, FastAPI, LangChain, FAISS, Streamlit |

## 💬 Web Applications

| Project | Summary | Stack |
| --- | --- | --- |
| [ai-chatbot](ai-chatbot.md) | Next.js chat app with artifacts and usage panels; the research baseline | TypeScript, Next.js 15, React 19, Vercel AI SDK v4 + xAI, Drizzle + Postgres |
| [orchid-fire-trail-ember](orchid-fire-trail-ember.md) | Full-stack app-builder workspace with embedded DB and auth | TanStack Start (React 19), Vite 8, Nitro, PGlite, better-auth, Zod 4 |
| [developing-a-fullstack-app…](developing-a-fullstack-app-with-the-gemini-api-4022609.md) | "Travel Companion": Gemini-powered destination + weather suggestions | FastAPI + Gemini 2.5 Flash; vanilla JS/Bootstrap frontend |

## 🛠 Developer & Security Tooling

| Project | Summary | Stack |
| --- | --- | --- |
| [artex-global](artex-global.md) | Autonomous penetration-testing system driven by LLM multi-agents | Go 1.26 (pgx, DNS/dnsx, go-mitmproxy, websocket) + Next.js frontend |
| [github-tool](github-tool.md) | GitHub repository discovery ranked by popularity and recent star growth | Python 3.11+, FastAPI, httpx, PyInstaller, pytest + ruff |
| [voiceloop](voiceloop.md) | Human-in-the-loop continuous improvement loop for voice agents (reference impl.) | Python 3.11+, FastAPI, Pydantic v2, structlog, hatchling, mypy/ruff |
| [voice-agent-mobile](voice-agent-mobile.md) | On-device Android voice agent with offline speech pipeline | Kotlin, Vosk ASR, Room, Gradle KSP |
| [chrome-app-samples](chrome-app-samples.md) | Google Chrome API samples | JavaScript/HTML/CSS, no tooling |

## 🎓 Learning, Collection & Portfolio

| Project | Summary | Stack |
| --- | --- | --- |
| [awesome-llm-apps](awesome-llm-apps.md) | Curated AI agent/LLM app examples collection | Python, per-example manifests (LangChain, Streamlit, vector stores, MCP) |
| [gemini-api-tool-and-function-calling…](gemini-api-tool-and-function-calling-2031422.md) | LinkedIn Learning course: Gemini function calling & tool use | Python examples |
| [stable-diffusion](stable-diffusion.md) | CompVis Stable Diffusion v1 — original latent-diffusion codebase | Python 3.8, PyTorch 1.11 + CUDA, Lightning, diffusers/CLIP |
| [overview](overview.md) | Portfolio README indexing hotel and AI projects | — |
| [rollboxgame](rollboxgame.md) | Beginner Roblox obby tutorial with GitHub version control | Roblox Studio / Lua |
| [my-new-mario2](my-new-mario2.md) | MARIO-2: browser 2D platformer, runtime-synthesized graphics & music | Vanilla JS, HTML5 Canvas, Web Audio API |

## 📁 Placeholders & Workspaces

| Project | Status |
| --- | --- |
| [neptunjg](neptunjg.md) | README-only placeholder (`system2034`) |
| [hotel-agentic-rag](hotel-agentic-rag.md) | README-only placeholder for agentic RAG |
| [copilot-worktrees](copilot-worktrees.md) | Workspace folder with local copies/worktrees of sibling repositories |

---

*Collection snapshot: 28 project READMEs + this summary + [`PROJECTS_OVERVIEW.md`](PROJECTS_OVERVIEW.md) + [`ai-chatbot-research.md`](ai-chatbot-research.md).*
