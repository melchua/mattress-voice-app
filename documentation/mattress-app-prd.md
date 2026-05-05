# Voice-First Weekly Todo — PRD

> A personal todo app for a single user. Voice capture is the primary input. Tasks land on a Tweek-style weekly grid. Built to beat paper on speed-of-capture.

## 1. Background & goals

The owner of this app has bounced off every todo app he's tried (Tweek included). The fallback that actually works is paper: write a thing, cross it out. Apps fail because capture has too much friction — opening, tapping +, picking a list, picking a date, typing, saving.

This app exists to make capture **faster than paper** by making voice the primary input, and to keep the visual model **as simple as paper** by mimicking Tweek's weekly grid.

**Success criterion:** the owner uses it daily for 30 consecutive days without falling back to paper or other apps.

**Non-goals:**

- Multi-user / accounts / auth (single hardcoded user)
- Project management features (subtasks, dependencies, deadlines, priorities)
- Notifications / reminders
- Native mobile apps
- Calendar sync
- Sharing / collaboration

## 2. User & context

- **Single user**, the developer himself. No login, no signup, no settings for "other users."
- Captures most often happens **on mobile** while moving between locations in Bangkok (between dance studios, in a tuk-tuk, walking).
- Review and edit happens at a **desk on desktop** in the evening.
- Network is usually available but not always; degraded-but-usable offline behavior is desirable, full offline is not required for v1.

## 3. Core user flows

### 3.1 Capture (primary flow)

1. User opens the PWA (already on home screen).
2. The current week's grid is visible.
3. User presses and holds the mic button at the bottom of the screen.
4. User speaks (e.g. "tomorrow call Jeff about the Tokyo meetup").
5. User releases the button.
6. Within ~2 seconds, the task appears on the inferred day's column with a subtle slide-in animation.
7. If the day couldn't be inferred, the task lands in the "Floating" tray at the bottom.

### 3.2 Mark done

- Tap a task → strikethrough applied, task dims. Tap again → undone.

### 3.3 Move a task

- Drag-and-drop on desktop. Swipe-left/swipe-right on mobile to move to adjacent day; long-press + drag to move further.

### 3.4 Delete a task

- Long-press a task → small confirm pill appears with "Delete." Tap it to remove.

### 3.5 Edit a task

- Double-tap (or just tap on desktop) → inline text edit. Enter to save, Esc to cancel.

### 3.6 Week navigation

- Swipe left/right on the grid background, or arrow buttons in the header, to move to past/future weeks.
- A "Today" button snaps back to the current week.

## 4. Data model

Single SQLite/Postgres database. One table for v1.

```sql
CREATE TABLE tasks (
  id            TEXT PRIMARY KEY,           -- uuid
  text          TEXT NOT NULL,
  day           DATE,                       -- null = floating
  done          BOOLEAN NOT NULL DEFAULT 0,
  project       TEXT,                       -- nullable, e.g. 'bananarchy'
  created_at    TIMESTAMP NOT NULL,
  updated_at    TIMESTAMP NOT NULL,
  source        TEXT NOT NULL,              -- 'voice' | 'text' | 'manual'
  raw_transcript TEXT                       -- original voice transcript, if any
);

CREATE INDEX idx_tasks_day ON tasks(day);
```

That's it. No projects table, no tags table, no users table. Project is just a string column; the parser fills it in.

## 5. The voice → task pipeline

This is the heart of the product. It must feel **instant**.

```
[hold mic] → [audio blob] → [STT] → [parser] → [task object] → [optimistic UI render]
```

### 5.1 Speech-to-text

- **Primary:** Groq Whisper API (`whisper-large-v3-turbo` or current equivalent). Reason: <500ms latency for short clips, cheap, high accuracy on accented English.
- **Fallback:** browser Web Speech API if Groq is unreachable. Lower quality but zero round-trip.
- Audio is captured as a `MediaRecorder` blob (webm/opus), sent as multipart form data.
- Max recording length: 30 seconds. Hard cut after that.

### 5.2 Parser

Two-stage to keep it fast:

**Stage 1 — Regex pass (synchronous, on-server).**
Handles ~70% of inputs without an LLM call. Looks for:

- Day names: `monday`, `mon`, `tue`, etc. → maps to next occurrence in the current week
- Relative: `today`, `tomorrow`, `tonight`, `next monday`, `in two days`
- Strips the day phrase from the task text

If a day is matched confidently, skip to task creation.

**Stage 2 — Claude Haiku fallback.**
For ambiguous inputs, call `claude-haiku-4-5` with this prompt:

```
You parse short voice transcripts into todo items. Today is {today_iso} ({today_weekday}).

Return JSON only, no preamble, with this schema:
{
  "text": string,           // the task itself, cleaned up but not paraphrased
  "day": string | null,     // ISO date (YYYY-MM-DD) within the next 14 days, or null
  "project": string | null  // one of: "bananarchy", "guardian", "katalist", "dance", "personal", or null
}

Rules:
- If no day is clearly stated or implied, return null for day. Don't guess.
- Keep the task text as close to the original as possible. Fix obvious transcription errors only.
- Project is inferred from keywords: kickstarter/cards/playmat/monkey → bananarchy; guardian/aws/finance → guardian; kizomba/popping/studio/dance → dance; etc. Default to null if unclear.

Transcript: "{transcript}"
```

Expected latency: ~600-900ms. Combined with STT, total capture-to-grid should be under 2 seconds.

### 5.3 Optimistic UI

The moment STT returns the transcript, render a "ghost" task immediately (greyed out, on a guessed day or in floating). When the parser returns, snap it to the correct day. If the user already moved it manually, don't override.

## 6. UI specification

### 6.1 Layout

**Mobile (primary):**

- Header: week range ("Nov 4 – Nov 10"), `<` `Today` `>` controls
- Body: horizontally scrolling 7-column grid. Today's column auto-centered and visually highlighted.
- Floating tray: collapsible drawer at the bottom showing tasks with `day = null`
- Mic button: large circular button, fixed-bottom-center, above the floating tray. Holds primary action.

**Desktop:**

- Same header
- Body: full 7-column grid, no scrolling, equal-width columns
- Floating tray: a sidebar on the right
- Mic button: bottom-center, smaller

### 6.2 Visual style

- Reference: Tweek's calm, off-white, sans-serif aesthetic. Don't reinvent it.
- One accent color for "today." One muted color for "done." Project dots are tiny colored circles next to the task text.
- No icons-as-decoration. Icons only where they replace text.
- System font stack. No webfonts.

### 6.3 The mic button

- Idle: solid circle, microphone icon
- Recording (held): pulsing ring, waveform amplitude visualization
- Processing: spinner
- Released and parsed: brief checkmark flash, then back to idle
- If permission denied: shows an inline message linking to browser permission help

### 6.4 Animations

- New task slides in from the bottom of its column
- Done tasks fade and apply strikethrough over ~200ms
- Week change is a horizontal slide
- Everything else: don't.

## 7. Tech stack

- **Framework:** Next.js 15 (App Router) deployed on Vercel
- **Database:** Postgres on Neon (free tier). Use Drizzle ORM.
- **Styling:** Tailwind CSS + shadcn/ui for primitives
- **State:** React Server Components where possible; `useOptimistic` for the optimistic capture flow; no global state library
- **Audio:** native `MediaRecorder` API
- **STT:** Groq API (`@groq/groq-sdk`)
- **LLM parsing:** Anthropic API, `claude-haiku-4-5`
- **Auth:** none. Single env var `OWNER_KEY` checked in middleware; client stores it in localStorage after first manual entry. This is "lock the front door" level security, not real auth.
- **PWA:** `next-pwa` or manual manifest + service worker. Must support Add to Home Screen on iOS Safari.

## 8. API surface

Internal Next.js route handlers, all under `/api`:

- `POST /api/capture` — multipart with audio blob → returns parsed task object, also persists it
- `POST /api/tasks` — manual create (text body)
- `PATCH /api/tasks/:id` — update fields (text, day, done, project)
- `DELETE /api/tasks/:id` — hard delete
- `GET /api/tasks?week=YYYY-MM-DD` — list tasks for a given week (Mon–Sun containing the date) plus all floating tasks

No GraphQL, no tRPC. Plain JSON.

## 9. Build phases

**Phase 1 — Skeleton (day 1):**

- Next.js project, Postgres + Drizzle set up, tasks table created
- Static week grid showing today highlighted
- Manual task creation via a hidden text input (for testing)
- `GET` and `POST /api/tasks` working

**Phase 2 — Voice capture (day 2):**

- MediaRecorder integration with hold-to-record button
- `/api/capture` endpoint with Groq Whisper
- Regex day parser
- Tasks land on the right day after capture

**Phase 3 — Parser fallback (day 2-3):**

- Claude Haiku fallback for ambiguous inputs
- Optimistic UI with ghost tasks
- Project inference

**Phase 4 — Polish (day 3-4):**

- Done/edit/delete/move interactions
- Week navigation
- Floating tray
- PWA manifest, home screen install
- Single-user gating via `OWNER_KEY`

**Phase 5 — Live with it.**
Don't add features. Use it for two weeks. Then revisit.

## 10. Things explicitly deferred

These are not in v1. List exists so the agent doesn't get clever and add them.

- Recurring tasks
- Reminders / notifications / push
- Multi-week planning views
- Search
- Export / import
- Themes / dark mode toggle (just respect `prefers-color-scheme`)
- Undo history
- Conflict resolution / multi-device sync logic (server is source of truth, clients refetch on focus)
- Calendar integration
- Anything AI-generated beyond the parser (no "suggest tasks," no "weekly summary," no "review my week")

## 11. Open questions for the developer to decide before building

1. Domain: is this on a subdomain of an existing personal site or a fresh one?
2. How much should the floating tray hold before it gets visually unwieldy? (Suggest: cap at 20, oldest auto-archived.)
3. Confirm Anthropic + Groq API keys are available and you're comfortable with the spend (~$1-2/month at expected volume).

---

**One reminder for the agent building this:** the temptation will be to add structure — categories, statuses, priority levels, "smart" suggestions. Resist. The whole reason this app might succeed where others failed is that it has almost nothing in it. Capture is fast, the grid is calm, and that's the product.
