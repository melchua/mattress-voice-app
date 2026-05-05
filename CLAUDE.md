# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A personal voice-first weekly todo app. Single user (the repo owner). Read `voice-todo-prd.md` for the full product spec — that document is the source of truth for what to build and, just as importantly, what _not_ to build.

## Prime directives

1. **Capture latency is the product.** Any change that makes the hold-mic-to-task-on-grid flow slower is a regression, even if it adds a feature.
2. **Resist scope creep.** The PRD's "Things explicitly deferred" section (§10) is binding. If a request seems to push into that territory, surface it and ask before implementing.
3. **Single user.** No auth flows, no user IDs in the schema, no "users" table. The app is gated by one env var. Don't generalize.
4. **Boring stack on purpose.** Don't introduce new libraries without asking. Tailwind, shadcn, Drizzle, Next.js App Router, plain `fetch`. That's it.

## Tech stack (locked for v1)

- Next.js 15 (App Router, RSC where possible)
- TypeScript, strict mode
- Postgres on Neon, Drizzle ORM
- Tailwind CSS + shadcn/ui primitives
- Groq SDK for Whisper STT
- Anthropic SDK for Claude Haiku parsing fallback
- Deployed on Vercel

## Project structure

```
/
├── app/
│   ├── page.tsx                  # the week grid, the only real screen
│   ├── layout.tsx
│   ├── globals.css
│   └── api/
│       ├── capture/route.ts      # POST: audio → task
│       ├── tasks/route.ts        # GET (list), POST (manual create)
│       └── tasks/[id]/route.ts   # PATCH, DELETE
├── components/
│   ├── week-grid.tsx
│   ├── day-column.tsx
│   ├── task-item.tsx
│   ├── mic-button.tsx
│   ├── floating-tray.tsx
│   └── ui/                       # shadcn-generated primitives
├── lib/
│   ├── db/
│   │   ├── schema.ts             # Drizzle schema, single tasks table
│   │   ├── client.ts             # Drizzle instance
│   │   └── queries.ts            # all DB reads/writes live here
│   ├── parser/
│   │   ├── regex.ts              # Stage 1 day-phrase parser
│   │   ├── llm.ts                # Stage 2 Claude Haiku fallback
│   │   └── index.ts              # orchestrates stage 1 → 2
│   ├── stt.ts                    # Groq Whisper wrapper
│   ├── auth.ts                   # OWNER_KEY check middleware helper
│   └── dates.ts                  # week math, Mon-start ISO weeks, TZ handling
├── public/
│   ├── manifest.json
│   └── icon-*.png
├── drizzle/                      # generated migrations
├── voice-todo-prd.md             # the spec
├── CLAUDE.md                     # this file
└── package.json
```

Don't add `src/`, don't add `features/`, don't add a `services/` layer. The structure above is intentionally flat.

## Conventions

### Code style

- Functional components, no classes
- Server Components by default; `"use client"` only where genuinely needed (mic button, drag interactions, optimistic updates)
- Named exports, no default exports except for Next.js page/route files where required
- No barrel files (`index.ts` re-exports). Import from the source.
- Inline JSX over component splitting until a piece is reused 2+ times

### Database

- All DB access goes through `lib/db/q`ueries.ts`. No raw Drizzle calls in route handlers or components.
- Migrations are checked in. Use `drizzle-kit generate` then commit the SQL.
- IDs are UUIDs generated client-side or in the query layer, not by Postgres defaults — this matters for optimistic UI.

### API routes

- Return plain JSON. No envelope (`{ data: ... }`), no status field. HTTP status codes do that work.
- Errors return `{ error: string }` with an appropriate status.
- Validate inputs with Zod schemas defined alongside the route.

### Dates & timezones

- Server stores `day` as a SQL `DATE` (no time, no zone).
- "Today" and "this week" are computed in **the user's local timezone, on the client**, then sent to the server. The server doesn't guess.
- Week starts Monday. Always. ISO 8601.
- All week math goes through `lib/dates.ts`. Don't reach for date-fns or dayjs unless the function you need is more than 5 lines to write.

### Styling

- Tailwind utility classes inline. No `@apply` except in `globals.css` for true global resets.
- Use shadcn primitives where they exist; don't build custom Buttons, Dialogs, etc.
- Respect `prefers-color-scheme`. No theme toggle.
- Mobile-first. Test viewport at 375px width.

### Client/server boundary

- The mic button, drag/swipe gestures, and optimistic task list are client.
- Everything else (initial week render, etc.) should be a Server Component fetching directly from `queries.ts`.
- Mutations go through route handlers. No Server Actions in v1 — too much magic, harder to debug latency.

## The capture pipeline (don't break this)

```
client: hold mic → MediaRecorder → audio blob (webm/opus)
client: release → POST /api/capture (multipart)
server: Groq Whisper → transcript
server: lib/parser → { text, day, project }
server: insert task → return JSON
client: useOptimistic ghost task replaced by real one
```

Total budget from release-to-grid: **under 2 seconds** on a decent connection. If a change pushes this past 2s, flag it.

## Environment variables

```
DATABASE_URL=postgres://...
GROQ_API_KEY=gsk_...
ANTHROPIC_API_KEY=sk-ant-...
OWNER_KEY=<a long random string>
```

Never log these. Never include them in error responses.

## Commands

```bash
pnpm install
pnpm dev                          # local dev on :3000
pnpm db:generate                  # drizzle-kit generate
pnpm db:migrate                   # apply migrations
pnpm db:studio                    # drizzle studio
pnpm typecheck                    # tsc --noEmit
pnpm lint                         # next lint
pnpm build                        # production build
```

Use pnpm. If you're about to run `npm install` or `yarn`, stop.

## Testing

No automated tests in v1. The app is small enough and the user is the developer; manual testing is the testing. If you find yourself wanting to add Jest/Vitest before v1 ships, push back on whether it's needed yet.

When adding a non-trivial parser change, add a small script in `scripts/` that runs example transcripts through the parser and prints results. That's the closest thing to a test suite this needs.

## Working with the owner

- The owner is an experienced full-stack engineer. Skip beginner explanations.
- He prefers terse, direct responses. Don't pad.
- When making a non-obvious choice (library, pattern, API design), state the choice and the alternative briefly so he can override.
- If a task seems to violate the PRD's deferred-features list or the prime directives above, surface that before implementing.

## Things to ask before doing

- Adding any new dependency
- Adding a database column or table
- Changing the capture pipeline structure
- Adding a route that isn't in §8 of the PRD
- Adding any kind of "smart" feature (suggestions, summaries, auto-categorization beyond what the parser already does)

## Things to just do

- Bug fixes
- Visual polish that matches the existing aesthetic
- Refactors within an existing file
- Adding loading/error states
- Improving the regex parser's day-phrase coverage
- Tightening types
