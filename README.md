# Frontend AI Capstone

A **Frontend AI Engineering** capstone: a production-quality Next.js interface for an AI-assisted product experience. The emphasis is on accessible UI, strict TypeScript, modular components, and a clean client/server boundary for model calls—not on training models.

This README is the source of truth for scope, architecture, and how to run the project.

---

## Overview

**Problem.** AI features are easy to demo and hard to ship: untyped API calls, blocked UIs while tokens stream, missing loading/error states, and secrets leaking into the browser.

**What this capstone ships.** A Next.js App Router frontend with:

- A focused, one-product surface (landing + primary AI workspace)
- Streaming responses from a server route so API keys never leave the server
- Reusable UI for chat/generation: empty, loading, error, and success states
- Strict TypeScript, ESLint, Tailwind, and Conventional Commits

**Who it is for.** Students and intern-track engineers demonstrating frontend AI engineering: component architecture, UX for generative UI, and AI-assisted development in Cursor without sacrificing code quality.

**Current status.** The repo is initialized (license, git, editor rules). The Next.js app is **not scaffolded yet**. Follow [Setup](#setup) from step 1.

---

## Goals

| Goal | How we measure it |
| --- | --- |
| Production-quality frontend | Semantic HTML, keyboard access, responsive layout, no `any` |
| Clear architecture | UI in `components/`, types/helpers in `lib/`, AI I/O in `app/api/` |
| Safe AI integration | Keys in `.env.local` only; streaming via a Route Handler |
| Professional workflow | Conventional Commits, ESLint clean, documented scripts |

---

## Architecture

```
Browser (React Client Components)
        │  user input, render streamed tokens
        ▼
Next.js App Router
  ├── app/                 pages, layouts, metadata
  ├── app/api/ai/route.ts  Route Handler (server-only)
  ├── components/          presentational + feature UI
  └── lib/                 types, validators, fetch helpers
        │
        ▼
LLM provider (OpenAI-compatible or similar)
```

**Why this split**

- **Server Route Handler** holds the provider SDK and secret key. The client never sees `OPENAI_API_KEY` (or equivalent).
- **Client components** own interactivity: form state, abort controllers, and incremental UI updates as the stream arrives.
- **Server Components** own static/marketing content and layout so the first paint stays lean.
- **`lib/`** owns shared types (`Message`, `AiRequest`) so the route and the UI cannot drift.

Until scaffolding is done, treat the tree below as the **target** layout (App Router, no `src/` unless you opt in during `create-next-app`).

```
frontend-ai-capstone/
├── app/
│   ├── layout.tsx
│   ├── page.tsx                 # landing / product overview
│   ├── workspace/page.tsx       # primary AI UI
│   └── api/ai/route.ts          # streaming generation
├── components/
│   ├── ui/                      # buttons, inputs, badges
│   └── ai/                      # prompt form, message list, stream status
├── lib/
│   ├── types.ts
│   └── ai.ts                    # request helpers, env checks
├── public/
├── .env.example
├── .env.local                   # gitignored
├── CLAUDE.md                    # stack + conventions for AI tools
├── .cursorrules
└── README.md
```

---

## Tech stack

| Layer | Choice | Role |
| --- | --- | --- |
| Framework | React + Next.js (App Router) | Routing, RSC, Route Handlers |
| Language | TypeScript (strict, no `any`) | Shared contracts for UI and API |
| Styling | Tailwind CSS | Utility-first, responsive UI |
| Lint | ESLint (Next.js config) | Catch unused vars and React issues |
| Git | Conventional Commits | `feat:`, `fix:`, `docs:`, `chore:` |
| AI in product | Server-side LLM API + streaming | Chat or generation in the workspace |
| AI in workflow | Cursor + project rules | Faster edits without skipping types |

Optional later (not required for the first milestone): shadcn/ui, Vercel AI SDK (`ai` / `@ai-sdk/react`), Zod for request validation.

---

## Key features

1. **Product landing** — Short explanation of the tool, stack badges, and a clear path into the workspace.
2. **AI workspace** — Prompt input, submit/cancel, and a transcript or result pane.
3. **Streaming output** — Tokens render as they arrive; the UI stays usable during generation.
4. **Resilient states** — Empty (first visit), pending, provider/network error, and completed result.
5. **Accessible UI** — Labels on inputs, focus order, sufficient contrast, semantic landmarks.
6. **Secret-safe config** — `.env.example` documents keys; `.env.local` is gitignored.
7. **Typed contracts** — Request/response shapes live in `lib/types.ts` and are used on both sides.

---

## Setup

### Prerequisites

- **Node.js 20+** (LTS) and npm 10+
- **Git**
- A provider API key (for example OpenAI or any OpenAI-compatible endpoint) when you wire the `/api/ai` route
- Cursor (recommended) so `.cursorrules` / `CLAUDE.md` apply

### 1. Clone the repository

```bash
git clone <your-repo-url> frontend-ai-capstone
cd frontend-ai-capstone
```

If you already have this folder locally, skip clone and `cd` into it.

### 2. Scaffold the Next.js app (first-time only)

The repo currently has no `package.json`. Create the App Router app **in place** so files land at the repo root (not a nested folder):

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir=false --import-alias "@/*"
```

Accept remaining defaults. If the CLI refuses a non-empty directory, create the app in a temp folder and move `app/`, `public/`, `package.json`, and config files into this repo, keeping `README.md`, `LICENSE`, `.gitignore`, `CLAUDE.md`, and `.cursorrules`.

### 3. Install dependencies

```bash
npm install
```

When you add streaming, install the SDK you actually use, for example:

```bash
npm install ai
```

### 4. Environment variables

Create an example file (commit this) and a local file (do not commit):

```bash
cat > .env.example << 'EOF'
# Server-only. Never prefix with NEXT_PUBLIC_ unless the value is safe to expose.
OPENAI_API_KEY=
# Optional: OPENAI_BASE_URL=https://api.openai.com/v1
EOF

cp .env.example .env.local
```

Edit `.env.local` and paste your key. Restart `npm run dev` after any env change.

### 5. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). After you add `app/workspace/page.tsx`, that route is the AI UI.

### 6. Production build (sanity check)

```bash
npm run lint
npm run build
```

Fix lint and type errors before you consider a milestone done.

### 7. Deploy (optional)

Push to GitHub and import the repo in [Vercel](https://vercel.com). Add the same env vars in the Vercel project settings (Production + Preview). Do not put secrets in client code or README.

---

## Scripts

These exist **after** `create-next-app`. Until then, the commands will fail.

| Command | Description |
| --- | --- |
| `npm run dev` | Dev server with hot reload |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | ESLint |

---

## Conventions

Documented in `CLAUDE.md` and `.cursorrules`:

- Strict TypeScript; never use `any`
- Functional, modular components (one primary responsibility per file)
- Conventional Commits on every commit (`feat: add streaming message list`)

---

## License

MIT. See [LICENSE](./LICENSE).
