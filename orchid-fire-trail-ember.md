# Flyps Stage 2 Interview Briefing

A browser-based preparation guide for a 90-minute Senior Applied AI Engineer
interview at Flyps. It combines role-specific talking points and project
evidence with timed rehearsal plans and interactive practice. The content is
maintained in the repository; the app does not generate interview answers with
an AI service.

## What’s included

- **Three preparation modes:** the complete 90-minute plan, a 25-minute
  quick-prep plan, and cue cards for use during the interview.
- **Interactive preparation clock:** check off agenda items as you rehearse;
  the selected mode and checklist are saved in the current browser.
- **Interview material:** English and Polish introductions, evidence matched to
  role requirements, project stories, technical question drills, system-design
  exercises, suggested questions, and reminders about claims to avoid.
- **RAG refusal drill:** practice distinguishing when retrieval is warranted
  from when a system should refuse to answer.
- **Rehearsal and copy controls:** hide answer outlines for self-testing and
  copy prepared scripts.
- **Downloadable companion guide:** `public/flyps-stage2-full-guide.md`.

The briefing content lives in `src/content/briefing.ts`. The interface and
practice interactions are implemented in `src/components/`, with the home route
in `src/routes/index.tsx`.

## Run locally

Requirements: Node.js 22 and npm.

```sh
npm install
npm run dev
```

The development server is configured to listen on port 8080.

## Checks

```sh
npm test
npm run typecheck
npm run lint
```

Create a production build with:

```sh
npm run build
```

## Technology Stack

- **Language:** TypeScript
- **Framework:** TanStack Start (React 19, TanStack Router/Query/Table), Vite 8, Nitro server
- **UI:** Tailwind CSS 4, Radix UI + shadcn-style components, react-hook-form + Zod 4, Recharts, Zustand
- **Database:** PostgreSQL via pg/Kysely + PGlite (embedded), migrations, better-auth + jose for auth
- **Tooling:** ESLint 9 + Prettier, node:test unit tests, Playwright, Vercel deploy (vercel.json)
