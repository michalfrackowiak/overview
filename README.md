# Repository Overview — Projects Collection

*A curated index of projects in this collection, with the latest research summary on top. Each project links directly to its GitHub repository; the complete structured overview lives in [`PROJECTS_OVERVIEW.md`](PROJECTS_OVERVIEW.md).*

---

## 🔬 Latest Research: Cross-Model Code Generation Comparison (2026-11)

> Project repository: [`ai-chatbot`](https://github.com/michalfrackowiak/ai-chatbot)

Six AI models implemented the identical income/expense feature on the same Next.js chat application. A purpose-built comparison harness (PowerShell orchestration → detached worktrees → isolated PostgreSQL database per branch → identical unit + Playwright browser suites, with a **mocked model provider** so failures measure code quality, not model API behavior) recorded **75 checks: 62 passed, 9 failed, 4 skipped**, supported by **43 screenshots**.

| PR | Model | Result |
| ---: | --- | --- |
| [PR #4](https://github.com/michalfrackowiak/ai-chatbot/pull/4) | **GPT 6.2 Sol** | **PASS — best (13/13 checks, most defensive money model)** |
| [PR #3](https://github.com/michalfrackowiak/ai-chatbot/pull/3) | GPT 6.2 Astra | PASS (12/12) |
| [PR #1](https://github.com/michalfrackowiak/ai-chatbot/pull/1) | Copilot Fusion GPT 6 Luna | PASS (12/12; richest admin cost governance) |
| [PR #5](https://github.com/michalfrackowiak/ai-chatbot/pull/5) | Tencent Hy4 | FAIL (1) — flaky server-action admin sign-in |
| [PR #2](https://github.com/michalfrackowiak/ai-chatbot/pull/2) | Open Code Big Pickle | FAIL (1) — missing `pdfkit` dependency breaks report route |
| [PR #6](https://github.com/michalfrackowiak/ai-chatbot/pull/6) | Nemotron 3.5 Lightning | FAIL (7) — NL parser returns `null`; missing `"use client"` breaks routes |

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
| [hotel-ai](https://github.com/michalfrackowiak/hotel-ai) | Flagship bilingual (EN/PL) reception platform: booking engine, chat + voice pages, staff workflows, handover, integrations | Python, Django 5.2, SQLite, Piper TTS + Vosk ASR, Twilio, Google API, Docker Compose overlays |
| [hotel-ai-alpha](https://github.com/michalfrackowiak/hotel-ai-alpha) | Alpha iteration of the receptionist with Google Calendar OAuth | Python 3.12, Django 5.2 + DRF, Gunicorn, pytest + ruff, Docker |
| [hotel-ai-claude](https://github.com/michalfrackowiak/hotel-ai-claude) | Variant with dual-LLM backend (OpenAI + Anthropic) and telephony | Django 4.2 + DRF, OpenAI/Anthropic SDKs, Twilio, nginx, pytest |
| [hotel-ai-agent](https://github.com/michalfrackowiak/hotel-ai-agent) | Agent-oriented assistant with browser-automation test layer | Node.js ≥ 24, Playwright (E2E + MCP), Django backend, Docker |
| [hotel-voice-agent](https://github.com/michalfrackowiak/hotel-voice-agent) / [openline](https://github.com/michalfrackowiak/openline) | Self-hosted voice API: Android SIM as programmable phone line | Node.js ≥ 22 + TypeScript, Express 5, WebSockets, Gemini; Kotlin/Android + Vosk |
| [Django_HMS](https://github.com/michalfrackowiak/Django_HMS) | Classic hotel management: rooms, bookings, REST API, payments, email | Python, Django 3.x + DRF, PostgreSQL, Stripe, SendGrid |
| [Neptunoff2023](https://github.com/michalfrackowiak/Neptunoff2023) | Google Workspace hotel operations + Booking.com automation | Google Apps Script (V8); Node companion: Express + Puppeteer 21, googleapis |

## 🔍 RAG & AI Retrieval

| Project | Summary | Stack |
| --- | --- | --- |
| [hotelrag](https://github.com/michalfrackowiak/hotelrag) | Production-shaped hotel RAG pipeline with migrations, evals and ADRs | Python 3.11, FastAPI, SQLAlchemy + Alembic, PostgreSQL, LangChain + Ollama, FAISS, Streamlit |
| [hotel-rag](https://github.com/michalfrackowiak/hotel-rag) | Earlier prototype of the same concept | Python, FastAPI, LangChain, FAISS, Streamlit |

## 💬 Web Applications

| Project | Summary | Stack |
| --- | --- | --- |
| [ai-chatbot](https://github.com/michalfrackowiak/ai-chatbot) | Next.js chat app with artifacts and usage panels; the research baseline | TypeScript, Next.js 15, React 19, Vercel AI SDK v4 + xAI, Drizzle + Postgres |
| [orchid-fire-trail-ember](https://github.com/michalfrackowiak/orchid-fire-trail-ember) | Full-stack app-builder workspace with embedded DB and auth | TanStack Start (React 19), Vite 8, Nitro, PGlite, better-auth, Zod 4 |
| [developing-a-fullstack-app…](https://github.com/michalfrackowiak/developing-a-fullstack-app-with-the-gemini-api-4022609) | "Travel Companion": Gemini-powered destination + weather suggestions | FastAPI + Gemini 2.5 Flash; vanilla JS/Bootstrap frontend |

## 🛠 Developer & Security Tooling

| Project | Summary | Stack |
| --- | --- | --- |
| [artex-global](https://github.com/michalfrackowiak/artex-global) | Autonomous penetration-testing system driven by LLM multi-agents | Go 1.26 (pgx, DNS/dnsx, go-mitmproxy, websocket) + Next.js frontend |
| [github-tool](https://github.com/michalfrackowiak/github-tool) | GitHub repository discovery ranked by popularity and recent star growth | Python 3.11+, FastAPI, httpx, PyInstaller, pytest + ruff |
| [voiceloop](https://github.com/michalfrackowiak/voiceloop) | Human-in-the-loop continuous improvement loop for voice agents (reference impl.) | Python 3.11+, FastAPI, Pydantic v2, structlog, hatchling, mypy/ruff |
| [voice-agent-mobile](https://github.com/michalfrackowiak/voice-agent-mobile) | On-device Android voice agent with offline speech pipeline | Kotlin, Vosk ASR, Room, Gradle KSP |
| [chrome-app-samples](https://github.com/michalfrackowiak/chrome-app-samples) | Google Chrome API samples | JavaScript/HTML/CSS, no tooling |

## 🎓 Learning, Collection & Portfolio

| Project | Summary | Stack |
| --- | --- | --- |
| [awesome-llm-apps](https://github.com/michalfrackowiak/awesome-llm-apps) | Curated AI agent/LLM app examples collection | Python, per-example manifests (LangChain, Streamlit, vector stores, MCP) |
| [gemini-api-tool-and-function-calling…](https://github.com/michalfrackowiak/gemini-api-tool-and-function-calling-2031422) | LinkedIn Learning course: Gemini function calling & tool use | Python examples |
| [stable-diffusion](https://github.com/michalfrackowiak/stable-diffusion) | CompVis Stable Diffusion v1 — original latent-diffusion codebase | Python 3.8, PyTorch 1.11 + CUDA, Lightning, diffusers/CLIP |
| [overview](https://github.com/michalfrackowiak/overview) | Portfolio README indexing hotel and AI projects | — |
| [rollboxgame](https://github.com/michalfrackowiak/rollboxgame) | Beginner Roblox obby tutorial with GitHub version control | Roblox Studio / Lua |
| [my-new-mario2](https://github.com/michalfrackowiak/my-new-mario2) | MARIO-2: browser 2D platformer, runtime-synthesized graphics & music | Vanilla JS, HTML5 Canvas, Web Audio API |

*Project references link directly to GitHub repositories; the detailed index is [`PROJECTS_OVERVIEW.md`](PROJECTS_OVERVIEW.md).*
