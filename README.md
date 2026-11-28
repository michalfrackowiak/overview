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

### VoiceLoop — human-in-the-loop improvement for voice agents

[Repository](https://github.com/michalfrackowiak/voiceloop)

An architecture concept for improving voice agents through reviewed call examples: capture turns outside the live call path, triage likely failures, route them to human review, build versioned datasets, retrain speech and parsing models, and gate releases with held-out evaluations and staged rollout. The design also addresses consent, PII handling, lineage, and rollback.

**Status:** design phase; implementation has not started.

## Engineering themes

- AI product design with explicit provider boundaries and deterministic test paths
- Evaluation harnesses that compare model-generated code against shared functional requirements
- Cloud-aware architecture, operational visibility, and controlled rollout
- Reliable software practices: isolated test data, automated browser checks, auditability, and clear limitations

---

For source details, implementation status, and evidence, follow the project links above.
