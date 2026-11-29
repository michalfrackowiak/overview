# Michał Frąckowiak

## AI Engineering & Cloud Architecture

Portfolio of recent work for **Principal AI Engineer** and **Cloud Architect** roles. These projects explore practical AI product engineering, cloud-ready system design, and rigorous validation—from working application prototypes to architecture concepts and controlled model comparisons.

## Selected projects

### Hotel Aurora — AI Reception Alpha

[Repository](https://github.com/michalfrackowiak/hotel-ai-alpha)

A bilingual Polish/English hotel-reception prototype supporting chat, voice, and direct web bookings. It combines real availability and pricing with a booking lifecycle, guest self-service, email/SMS confirmations, calendar integrations, and an operations dashboard. The provider-agnostic AI layer supports OpenAI, Anthropic, Ollama, and an offline demo policy; the project also includes a Docker-based deployment path and append-only booking audit history.

**Status:** working alpha/demo, not a production property-management system.

### AI chatbot — cross-model software engineering research

[Forked repository](https://github.com/michalfrackowiak/ai-chatbot) · [Feature and test PRs](https://github.com/michalfrackowiak/ai-chatbot/pulls) · [Initial comparison attempt (PR #7)](https://github.com/michalfrackowiak/ai-chatbot/pull/7) · [Completed multi-test run (PR #8)](https://github.com/michalfrackowiak/ai-chatbot/pull/8) · [Testing report](https://github.com/michalfrackowiak/ai-chatbot/blob/test-results-v2-hy4/TESTING_REPORT.md)

A controlled research project covering eight numbered pull requests: six feature branches implement the same income-and-expense requirement with different AI models, while PR #7 and PR #8 represent separate test/comparison attempts. GitHub records PR #7 as the earlier comparison-harness attempt (`test-results`); PR #8 is the successful cross-branch test run (`test-results-v2-hy4`) that recorded complete evidence and screenshots.

The final testing report ran the same unit and browser suites across isolated PostgreSQL databases and all six candidate implementations. It records **75 checks: 62 passed, 9 failed, and 4 skipped**, with 43 screenshots. GPT 6.2 Sol, GPT 6.2 Astra, and Copilot Fusion GPT 6 Luna passed every applicable check; the report also identifies weaker parser, build, authentication, and report-export behavior without presenting the result as a production benchmark.

### GitHub-Tool

[Repository](https://github.com/michalfrackowiak/github-tool)

A Python tool for discovering GitHub repositories and analyzing popularity trends. It combines GitHub API search, resumable crawling, a local SQLite/FTS index, star-growth analysis, README-based extraction, and a FastAPI web interface with CSV/Markdown exports. The design includes API backoff and caching, offline operation, and explicit handling of data-quality limitations.

### Gemini API — function-calling and multimodal app examples

[Function-calling examples](https://github.com/michalfrackowiak/gemini-api-tool-and-function-calling-2031422) · [Travel Companion full-stack sample](https://github.com/michalfrackowiak/developing-a-fullstack-app-with-the-gemini-api-4022609)

Two course-based repositories exploring practical Gemini API integration. The Python examples cover function declaration and execution, single- and multi-turn tool calls, parallel/compositional calls, code execution, Google Search grounding, and URL context. The separate Travel Companion sample pairs a static web frontend with a FastAPI backend for Gemini text and image-based destination suggestions, plus a function-calling weather-description endpoint.

These are learning implementations rather than claims of original production products: Travel Companion uses generated demonstration weather data and does not include an automated test suite.

### Awesome LLM Apps — multi-application AI patterns

[Forked repository](https://github.com/michalfrackowiak/awesome-llm-apps)

A curated fork of a large open-source collection of AI agents, agent skills, and retrieval-augmented generation applications. Its catalog spans starter and advanced apps, single- and multi-agent teams, always-on agents, voice interfaces, MCP integrations, and generative UI. It is useful for exploring how different application patterns and model ecosystems fit different tasks; the fork preserves the upstream project’s examples rather than claiming authorship of every app.

Examples in the catalog include agent teams for research and analysis, MCP-connected GitHub and Notion agents, voice and document-grounded assistants, and interactive generative interfaces. The upstream README lists compatibility examples across Claude, Gemini, GPT, DeepSeek, Llama, and Qwen model families.

### OpenLine — programmable voice infrastructure

[Forked repository](https://github.com/michalfrackowiak/openline) · [Project documentation](https://manohar-k-reddy.github.io/openline/)

A fork-based exploration of self-hosted voice infrastructure that connects an Android phone and SIM to software and AI voice agents. The project exposes call-control operations through a REST API, streams two-way call audio over WebSockets, and delivers signed event webhooks; its documented architecture pairs a Node.js/TypeScript server with an Android client and SQLite. This showcases the integration boundary between carrier telephony and an agent application, rather than a cloud-only voice simulation.

### Voice Agent Mobile — offline-first Android receptionist

[Repository](https://github.com/michalfrackowiak/voice-agent-mobile)

A Kotlin Android prototype that answers calls on-device and runs a deterministic Polish/English hotel-booking dialogue without a cloud LLM or required backend. It combines local Vosk speech recognition, call-audio routing, explicit spoken booking confirmation, Room persistence, a staff dashboard, CSV export, encrypted backups, and recovery diagnostics. The repository README reports 382/382 JVM tests passing and zero lint errors; real-device call audio, speech accuracy, and recovery remain manual verification items, and no release APK has been published.

### VoiceLoop — human-in-the-loop improvement for voice agents

[Repository](https://github.com/michalfrackowiak/voiceloop)

An architecture concept for improving voice agents through reviewed call examples: capture turns outside the live call path, triage likely failures, route them to human review, build versioned datasets, retrain speech and parsing models, and gate releases with held-out evaluations and staged rollout. The design also addresses consent, PII handling, lineage, and rollback.

**Status:** design phase; implementation has not started.

## Tools and technologies

Evidence across these projects includes **Python**, **Django**, **FastAPI**, **Node.js**, **Next.js**, **TypeScript**, **Kotlin**, and **Android**; **PostgreSQL**, **SQLite/FTS**, and Android **Room** persistence; and **Docker** for containerized local deployment. AI and application integrations include **OpenAI**, **Anthropic**, **Gemini**, **Ollama**, and **Vosk**, plus REST APIs, WebSockets, webhooks, GitHub REST/GraphQL APIs, browser automation with **Playwright**, and calendar, email, and SMS provider integrations. Tool choices are project-specific, not a claim that every technology is used in every application.

## Working across AI applications

The portfolio spans different product shapes rather than a single chatbot: transactional hotel booking, local/offline Android voice automation, a SIM-backed programmable telephony API, Gemini function-calling and multimodal web examples, a multi-application AI catalog, GitHub discovery and analytics, an AI coding comparison harness, and a proposed human-reviewed voice-agent improvement loop. Together they explore cloud-hosted and edge execution, model-backed and deterministic workflows, external tools and data integrations, application-specific evaluation, operational recovery, and explicit trust, privacy, and lifecycle boundaries.

## Engineering themes

- AI product design with explicit provider boundaries and deterministic test paths
- Multi-agent, MCP, voice, RAG, and generative-UI application patterns
- Cross-application integrations spanning APIs, databases, and external services
- Evaluation harnesses that compare model-generated code against shared functional requirements
- Cloud-aware architecture, operational visibility, and controlled rollout
- Reliable software practices: isolated test data, automated browser checks, auditability, and clear limitations

---

For source details, implementation status, and evidence, follow the project links above.

## Technology Stack

- **Status:** portfolio README only (AI engineering / cloud architecture projects index) — no application source code
- **Referenced stacks:** links out to project repositories (Django/Python hotel systems, AI agents, cloud designs)
