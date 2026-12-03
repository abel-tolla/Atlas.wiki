# Endgame

**Deliverable 05, the final sprint.**

**Team:** Abel Tolla, Athar Ahmad, David Worku, Nader Abouelregal, Kero Shafik
**Repository:** <https://github.com/abel-tolla/Atlas>
**Sprint:** 2026-11-13 (Deliverable 04 demo) to 2026-12-03 (final presentation)

This page holds every section Deliverable 05 asks for: Change log, Technology
used, Contributions and Design Decisions, Software Reuse, Agreement minutes
with the GTA, Takeaways, and What is next. Every fact comes from the code in
`web/` and from the git history.

---

## Contents

1. [The Endgame feature](#the-endgame-feature)
2. [Architecture](#architecture)
3. [Change log](#change-log)
4. [Technology used](#technology-used)
5. [Contributions and design decisions](#contributions-and-design-decisions)
6. [Design diagrams](#design-diagrams)
7. [Software reuse](#software-reuse)
8. [Agreement minutes with the GTA](#agreement-minutes-with-the-gta)
9. [Takeaways from UX design, software design and implementation](#takeaways-from-ux-design-software-design-and-implementation)
10. [What is next for Atlas](#what-is-next-for-atlas)
11. [Demo plan](#demo-plan)

---

## The Endgame feature

The final feature is the **AI assistant with proposals and approval**. It is
three epics from the repository's issues, built as three parallel slices and
merged into one assistant:

| Epic | Epic issue | Feature id | User stories built |
| --- | --- | --- | --- |
| AI Chat | [#24](https://github.com/abel-tolla/Atlas/issues/24) | F-24 | [#140](https://github.com/abel-tolla/Atlas/issues/140) to [#146](https://github.com/abel-tolla/Atlas/issues/146) |
| AI Tools | [#25](https://github.com/abel-tolla/Atlas/issues/25) | F-25 | [#153](https://github.com/abel-tolla/Atlas/issues/153) to [#158](https://github.com/abel-tolla/Atlas/issues/158) |
| Proposals and Approval | [#26](https://github.com/abel-tolla/Atlas/issues/26) | F-28 | [#147](https://github.com/abel-tolla/Atlas/issues/147) to [#152](https://github.com/abel-tolla/Atlas/issues/152) |

Note that a feature id (F-24) and an issue number (#24) are different things
and do not line up. The epic issue is the one to quote.

### What the user does

1. The user presses the assistant bubble, or types in the Today composer.
2. The user asks a question in plain English, such as "When can I study for
   my midterm this week?"
3. The assistant reads the user's calendar, tasks and free time with its
   **read tools**. It never writes to the calendar.
4. The assistant answers in text. If the answer is a plan, it also writes one
   row to the `proposals` table and a **proposal card** appears.
5. The card lists the work blocks it would create, with their times. The user
   presses **Approve**, **Modify** or **Dismiss**.
6. Only **Approve** creates real events and work blocks. If a proposed time
   is busy, the existing conflict dialog asks the user first. Atlas never
   picks a side.

### The three questions the assistant answers

These come straight from the user stories, as the deliverable asks:

| # | User story | Question the user types | What answers it |
| --- | --- | --- | --- |
| 1 | **US-23 (F-24)** Chat with Atlas | *What should I work on right now?* | `get_schedule`, `get_tasks` |
| 2 | **US-24 (F-25)** Ask about my schedule | *When am I free for two hours before Friday?* | `find_free_slots` |
| 3 | **US-27 (F-28)** Approve what the AI suggests | *Plan study blocks for my CS 321 midterm.* | `get_tasks`, `find_free_slots`, then `propose_work_blocks`, which raises a proposal card |

Each request carries the context of the screen it came from. The prompt
builder puts the signed-in user's name, time zone and today's date into the
system prompt, and the read tools fetch the calendar rows for the dates the
model asks about. Nothing else is sent.

### The two UX categories

The deliverable asks the feature to fall within at least two UX categories.

**1. Progressive disclosure.** Planning study time needs many inputs: which
task, how long, which days, which hours, and what to do about a clash. Asking
for all of that in one form would be a wall of fields. Atlas breaks it into
steps, and each step shows only what the user needs to decide at that moment:

| Step | What is on screen | What is still hidden |
| --- | --- | --- |
| 1. Bubble | One button on every screen | The whole assistant |
| 2. Panel and thread | A text box and the reply | Any schedule change |
| 3. Proposal card heading | "3 tasks and 4 work blocks" | The individual times |
| 4. Card body | Each block with its title and time | The edit fields |
| 5. **Modify** | Inline fields for the times | The conflict question |
| 6. Conflict dialog | Only the blocks that clash, and only if any do | — |

Steps 5 and 6 appear only when they are needed. A user whose first suggestion
is correct presses **Approve** and never sees them.

**2. Complementary view.** The calendar day, week and month grids are the
complex view. The assistant panel and the Today inbox are an alternative
perspective on the **same** elements, plus the new ones this sprint
introduced: proposals, tasks and work blocks.

| The same thing | In the calendar view | In the complementary view |
| --- | --- | --- |
| A free gap on Thursday | Read it off the week grid by eye | `find_free_slots` names it in a sentence |
| Four study blocks | Four cards drawn in the grid | One proposal card with four lines |
| A clash | Two overlapping cards with a "!" badge | The conflict dialog, naming both items |
| A task with a deadline | A mark at the top of the day | A line in Tasks due, with its estimate |

This follows the flexibility and efficiency heuristic. A new user drags
blocks in the week grid. An experienced user types one sentence and presses
Approve. Both routes end in the same `events` and `work_blocks` rows, so
neither route is a second-class way to use Atlas.

### Rule 5 of the deliverable: no hard-coded data

Every screen now reads the database. The client-side mock store that
Deliverable 04 listed as a known gap is gone from the calendar path.

| Data | Table | The client updates it by |
| --- | --- | --- |
| Events | `events` | Creating, dragging, editing and deleting an Atlas event |
| Tasks | `tasks` | The Tasks page: add, complete, delete |
| Work blocks | `work_blocks`, `work_block_tasks` | Approving a proposal |
| Proposals | `proposals` | Approve, Modify, Dismiss |
| Connections | `connected_accounts`, `source_calendars` | Connecting a calendar link in Settings |

---

## Architecture

The three layers from Deliverable 04 did not change. The sprint filled in the
two places that were still missing, and added one new module group.

| Layer | What this sprint added | Where it lives |
| --- | --- | --- |
| **User interface** | Assistant bubble, panel and thread; the proposal card; the Tasks page; the calendar on real data | `web/src/components/assistant/*`, `web/src/components/tasks/*`, `web/src/components/calendar/*` |
| **Application (business logic)** | The assistant turn runner, the prompt builder, four read tools, two propose tools, the approval step, the task and block services, the shared iCal reader | `web/src/server/ai/**`, `web/src/server/tasks.ts`, `web/src/server/blocks.ts`, `web/src/server/ical/**`, routes under `web/src/app/api/**` |
| **Persistence** | `tasks`, `work_blocks`, `work_block_tasks`, `proposals`, and the iCal auth type | `web/src/db/schema/planning.ts`, `schedule.ts`, `proposals.ts`; `web/drizzle/0003` to `0006` |

```mermaid
flowchart TD
  subgraph UI["User interface layer (React)"]
    BUB[AssistantBubble / AssistantPanel]
    THR[AssistantThread]
    CARD[ProposalCard]
    CAL[CalendarPage / CalendarView]
    TSK[TasksPanel]
  end
  subgraph APP["Application layer (Next.js)"]
    RT["Route: POST /api/assistant (SSE)"]
    PR["Route: /api/proposals and /api/proposals/:id"]
    CR["Routes: /api/calendar/*, /api/tasks/*"]
    TURN["turn.ts: runAssistantTurn, the only model caller"]
    PB["prompt.ts: buildSystemPrompt"]
    RTOOL["Read tools: get_schedule, find_free_slots, get_tasks, get_planning_stats"]
    PTOOL["Propose tools: propose_work_blocks, propose_plan"]
    APPROVE["proposals.ts: approveProposal, the only gate"]
    SVC["calendar.ts / tasks.ts / blocks.ts"]
  end
  subgraph DATA["Persistence layer"]
    DRZ["Drizzle ORM"]
    PG[("Neon PostgreSQL")]
  end
  MODEL["Local model (Ollama)"]

  BUB --> THR --> RT
  THR --> CARD --> PR
  CAL --> CR
  TSK --> CR
  RT --> PB
  RT --> TURN
  TURN <--> MODEL
  TURN --> RTOOL
  TURN --> PTOOL
  RTOOL --> SVC
  PTOOL -->|writes one row| DRZ
  PR --> APPROVE --> SVC
  CR --> SVC
  SVC --> DRZ --> PG
```

The one arrow that matters is the one that is **not** there: no arrow goes
from the model or from a propose tool to `events`. The only path from an AI
suggestion to the calendar runs through `approveProposal`, and that function
runs only when the user presses Approve.

---

## Change log

| # | Change | Type | Identified | How the team accommodated it |
| --- | --- | --- | --- | --- |
| 1 | **The calendar reads the database.** Deliverable 04 listed the client-side mock store in `calendarApi.ts` as a known gap. The calendar, Tasks and the inbox now read real rows. | Architecture | 2026-11-19, when we planned the sprint. Rule 5 of Deliverable 05 forbids hard-coded data for a feature we have sprinted on. | Commit `a4bd59b`. `calendarApi.ts` had been built as a facade for exactly this, so only the bodies of its functions changed. The views were untouched. The rules that were on the client (merging overrides, flagging conflicts) moved to `server/calendar.ts`, which is where Deliverable 04 said they belonged. |
| 2 | **Calendar connection moved from provider REST APIs to published iCal links** for Google, Microsoft and Canvas. | Requirements and design | 2026-12-02, while building the Google adapter. Google and Microsoft both need a verified OAuth app and a review process we cannot complete before the deadline, and many Canvas instances need admin approval for a developer key. | Commits `d167d10`, `7931969`, `4e69a06`, `097f05c`, `5746dbf`. We wrote the [iCal Contract](https://github.com/abel-tolla/Atlas/blob/main/docs/iCal%20Contract.md) first, then one shared parser in `server/ical/parse.ts` and one adapter in `server/ical/adapter.ts` that all three providers use. The `ProviderAdapter` interface from Deliverable 04 absorbed the change: the sync engine did not change at all. A new `auth_type` column (`0005_ical_auth_type.sql`) records whether a connection uses a token or a link. |
| 3 | **The assistant runs on a local model (Ollama)** instead of a hosted API. | Architecture | 2026-12-03, in the last week. A hosted key is a cost and a secret to manage for a student project, and the PRD already asked for the model host to be one setting. | The uncommitted change to `server/ai/model.ts` and `.env.example` replaces the hosted key with `AI_BASE_URL`, `AI_MODEL` and `AI_API_KEY`. Ollama serves a subset of the Anthropic Messages API at `/v1/messages`, so the SDK stayed as the HTTP client and `turn.ts` did not change. The timeouts grew (180 s a request, 300 s a turn), because a local 7B model loads its weights from disk on the first call after a restart. |
| 4 | **The AI work was split into three slices against a frozen contract**, instead of one sequential build. | Process and design | 2026-12-03, when we saw the three epics touch the same files. | Commit `5d6fd81` froze `contract.ts`, `model.ts`, `turn.ts`, `proposal.ts` and the `proposals` table before any slice started. Each slice got a worktree, a branch and a written plan ([docs/plans](https://github.com/abel-tolla/Atlas/tree/main/docs/plans)), with a file-ownership table so merges did not conflict. `globals.css` was append-only. The three branches merged in `9f17e32`, `c6e8f2f` and `f9294cc`, and `dc424e4` wired the real tools into the real route. |
| 5 | **Proposals got their own table** rather than a `status` column on `events`. | Design | While writing the Proposals plan. A suggestion that lives in `events` is one forgotten `WHERE` clause away from appearing on the calendar. | `0006_proposals.sql`. The AI's propose tools can write to `proposals` and to nothing else, so "the AI cannot change your calendar" is enforced by the schema instead of by a convention. |
| 6 | **Modify came into scope for the proposal card.** The epic brief did not have it; issue #152 does. | Requirements | While reading #152 against the epic. | We took it at its smallest: an inline edit of a pending proposal's payload, re-checked against `ProposalPayload` before it is stored. The full review screen with editable estimates stays in #162, a later epic. |
| 7 | **Approval became one database transaction.** The first design created tasks, then blocks, then events, each on its own. | Design | While writing `approveProposal`. A plan creates several tasks and several blocks, so a failure partway would leave orphans on the user's calendar. | `approveProposal` flips the row to `approved` and creates everything inside `db.transaction`. Any refusal or error rolls the flip back as well, so the proposal stays pending and the calendar is untouched. The flip is the lock, so a double click approves once. |
| 8 | **The week starts on Sunday, and a deadline is drawn at its own hour.** | Design | 2026-12-03, from our own use of the calendar. | Commits `bc48e04` and `aa2cfa5`. A US calendar prints Sunday first, and a deadline buried in the all-day strip was missed by every one of us who tried it. |
| 9 | **Test workers are capped.** The suite started failing in ways that had nothing to do with the code. | Implementation | 2026-12-03. Every test file starts its own in-memory PGlite database, and one worker per core starved the others. | Commit `9dc36ed` bounds the worker count in the Vitest config. |

**Nothing else changed.** The layered architecture, the `ProviderAdapter`
interface, the controller and service split, and the MoSCoW feature list are
all as Deliverable 04 described them.

---

## Technology used

### Tools and platform

| Technology | Use in Atlas |
| --- | --- |
| **TypeScript** | The only language, client and server. `npx tsc --noEmit` checks it. |
| **Next.js 16 (App Router)** | Server Components render pages, server actions take form posts, route handlers serve `/api/*`, and `proxy.ts` is the first auth check. |
| **React 19** | The UI. `useActionState` for forms, `useSyncExternalStore` for the calendar store, `useSyncExternalStore` again for the assistant. |
| **Auth.js (next-auth v5)** | Email and password sign-in, with a JWT cookie naming a row in `auth_sessions`. |
| **Drizzle ORM + drizzle-kit** | Table definitions, typed queries and the SQL migrations in `web/drizzle/`. |
| **Neon (serverless PostgreSQL)** | The database, one branch per developer. |
| **PGlite** | PostgreSQL in memory, so every test runs against real SQL with no network. |
| **Vitest** | The test suite (`npx vitest run`). |
| **Ollama** | Serves the local model the assistant talks to. It exposes a subset of the Anthropic Messages API at `/v1/messages`. |
| **`@anthropic-ai/sdk`** | Used purely as a typed HTTP client and tool runner against that endpoint. `betaZodTool` turns a Zod schema into a strict tool schema. |
| **Zod** | The strict check on model output, and on every tool input. |
| **Server-Sent Events** | The one-way stream that carries the assistant's reply to the browser as it is produced. |
| **Resend** | Verification and password-reset email. |
| **Vercel** | Hosting, environment variables and Vercel Cron for the daily sync. |
| **date-fns**, **lucide-react**, **@fontsource/alata** | Date maths, icons, the display font. |
| **Git, GitHub, GitHub Wiki, git worktrees** | Version control, issues, this wiki, and the three parallel AI branches. |
| **graphify** | A knowledge graph of the codebase, used to find code without reading whole files. |

### Design patterns

Ten patterns, the five from Deliverable 04 plus five this sprint added.

1. **Layered architecture.** UI, application, persistence. Dependencies point down only. The UI never imports `db/`.
2. **Controller / service split.** A route handler reads the request, checks the user and chooses a status code. The service holds the rule. `POST /api/proposals/[id]` is twenty lines; `approveProposal` holds the whole gate.
3. **Dependency injection.** `Deps { db, send, now }` for auth, `SyncDeps { adapters, now, retry, encryptionKey }` for sync, `ConnectDeps { sync, get }` for iCal, and a `doFetch` argument on `createAssistant`. Tests pass PGlite, a fake clock, a fake mailer, a fake HTTP getter and a fake fetch.
4. **Adapter.** `ProviderAdapter` is the contract between the sync engine and a calendar. `createIcalAdapter()` implements it once for Google, Microsoft and Canvas links.
5. **Facade.** `calendarApi.ts` is the single entry point for calendar data. Its bodies changed from mock to `fetch` this sprint and no view changed.
6. **Observer.** `calendarApi.subscribe()` with `useSyncExternalStore`, and the same shape in `createAssistant`, so the thread and the panel see one state.
7. **Strategy.** `FeedProviderRules` is the per-provider piece of the iCal connect flow: what a valid link looks like and what Settings calls it. Google, Microsoft and Canvas each supply one; `connectFeed` is written once.
8. **Command with an approval gate.** A proposal is a stored command. `approveProposal` is the only executor, and it is the only code that turns AI output into rows in `events`.
9. **Builder.** `defineAiTool` builds a runnable tool from a kind, a name, a description, a Zod schema and a `run` function. It is the only way a tool is made, so no tool can be built without a strict schema. The factory closes over the signed-in user, so no tool takes a user as input.
10. **Generator pipeline.** `runAssistantTurn` is an async generator of `ChatStreamEvent`. `sseResponse` turns that generator into an HTTP stream. Cancelling the stream returns the generator, which stops the model call.

---

## Contributions and design decisions

### Work distribution

The team works in shared sessions and pushes from one machine, so the git
author is not the author of the code. The **Committed by** column is what
`git log` shows. The **Written by** column is who wrote each piece, with the
percentage when more than one person worked on it.

> **TODO for the team before the presentation:** check every percentage in
> this table against your own memory of the sprint and correct it. The
> rubric awards 10 points for this table being right.

| # | Piece | Committed by | Written by (%) | Design document | Source code | Reviewed and approved by |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Calendar on real data: events API, conflicts API, the facade rewrite, week start, deadline marks | Abel Tolla (`a4bd59b`, `bc48e04`, `aa2cfa5`) | David Worku 70%, Abel Tolla 30% | [Calendar Implementation Plan](https://github.com/abel-tolla/Atlas/blob/main/docs/Calendar%20Implementation%20Plan.md), Part E | `web/src/server/calendar.ts`, `web/src/app/api/calendar/**`, `web/src/app/api/events/`, `web/src/calendarApi.ts`, `web/src/components/calendar/*` | Nader Abouelregal |
| 2 | Shared iCal core and the three feed connections: parser, HTTP getter with the address guard, adapter, connect flow, Google, Outlook and Canvas forms | Abel Tolla (`7931969`, `4e69a06`, `097f05c`, `5746dbf`, `7711b8f`) | Nader Abouelregal 70%, Kero Shafik 30% | [iCal Contract](https://github.com/abel-tolla/Atlas/blob/main/docs/iCal%20Contract.md) | `web/src/server/ical/*`, `web/src/server/google/*`, `web/src/server/microsoft/*`, `web/src/server/canvas/*`, `web/src/app/api/connect/**`, `web/src/components/settings/FeedConnectForm.tsx` | Athar Ahmad |
| 3 | Tasks and work blocks: tables, migrations `0003` to `0005`, services and the Tasks page | Abel Tolla (`a4bd59b`, `c61bf84`) | Kero Shafik 60%, Nader Abouelregal 40% | [Atlas Planning Pack](https://github.com/abel-tolla/Atlas/blob/main/docs/Atlas%20Planning%20Pack.md) | `web/src/db/schema/planning.ts`, `web/src/db/schema/schedule.ts`, `web/src/server/tasks.ts`, `web/src/server/blocks.ts`, `web/src/app/api/tasks/**`, `web/src/components/tasks/TasksPanel.tsx` | David Worku |
| 4 | The frozen AI contract: tool definition, stream events, error kinds, the model client, the turn runner, the strict payload check, the `proposals` table | Abel Tolla (`5d6fd81`) | Abel Tolla 100% | [AI shared rules](https://github.com/abel-tolla/Atlas/blob/main/docs/plans/ai-shared-rules.md) | `web/src/server/ai/contract.ts`, `model.ts`, `turn.ts`, `proposal.ts`, `web/src/db/schema/proposals.ts`, `web/drizzle/0006_proposals.sql` | Athar Ahmad |
| 5 | AI read tools: `get_schedule`, `find_free_slots`, `get_tasks`, `get_planning_stats`, the time-zone arithmetic, the free-slot gaps and the prompt builder | Abel Tolla (`30a75b6`, `20185d9`) | Abel Tolla 60%, Athar Ahmad 40% | [AI Tools plan](https://github.com/abel-tolla/Atlas/blob/main/docs/plans/ai-tools.md) | `web/src/server/ai/tools/*`, `web/src/server/ai/zone.ts`, `free-slots.ts`, `prompt.ts` | Kero Shafik |
| 6 | AI chat: the SSE route, the stream parser, the bubble, the panel, the thread and the Today composer | Abel Tolla (`b475eca`, `d491f58`) | Athar Ahmad 80%, David Worku 20% | [AI Chat plan](https://github.com/abel-tolla/Atlas/blob/main/docs/plans/ai-chat.md) | `web/src/app/api/assistant/route.ts`, `web/src/server/ai/chat.ts`, `web/src/components/assistant/AssistantBubble.tsx`, `AssistantPanel.tsx`, `AssistantThread.tsx`, `useAssistant.ts` | Abel Tolla |
| 7 | Proposals and approval: the propose tools, the approval transaction, the clash check, the proposals API and the proposal card | Abel Tolla (`ee6c0bf`, `9d5de6e`, `3b36c83`, `38f028b`) | Abel Tolla 70%, Kero Shafik 30% | [AI Proposals plan](https://github.com/abel-tolla/Atlas/blob/main/docs/plans/ai-proposals.md) | `web/src/server/ai/proposals.ts`, `web/src/server/ai/tools/propose.ts`, `web/src/app/api/proposals/**`, `web/src/components/assistant/ProposalCard.tsx` | David Worku |

### Design decisions, and why

**1. The AI gets no write access, by schema and not by promise.**
A propose tool can insert one row into `proposals`. It cannot touch `events`,
`tasks` or `work_blocks`. `approveProposal` is the only function in the
codebase that reads a proposal and writes anywhere else, and it is reachable
only from `POST /api/proposals/:id` with the user's own session. A test
proves that approving is the only path from AI output to an event. If we had
put a `status: 'proposed'` column on `events` instead, one missing `WHERE`
clause anywhere in the calendar code would have put a suggestion on a user's
screen as a real commitment.

**2. The model never sees a user id.**
`defineAiTool` takes a `z.strictObject` schema, and none of the six schemas
has a user field. The factories (`readTools(db, user)` and
`proposeTools(db, userId)`) close over the signed-in user at the route, after
`requireUser()`. The model therefore cannot name a user, so it cannot reach
another user's rows even if it tries to.

**3. Bad model output is dropped, never stored and never shown.**
Every proposal payload goes through `ProposalPayload`, a Zod discriminated
union of strict objects, and then through `payloadProblem()` for the two
cross-field rules a schema cannot state. `contract.test.ts` runs seventeen
kinds of bad output at it. A payload that fails is dropped; the user sees
*"The assistant gave an answer Atlas could not read. Try rephrasing."*

**4. Error text is one table, and no code reaches the screen.**
`AI_ERROR_MESSAGE` maps four failure kinds to four plain sentences. Those are
the only strings that ship. Stack traces and provider errors stop at
`console.error` on the server. Retry and failure therefore read the same in
the panel, in the composer and on the card.

**5. Atlas works with the model switched off.**
If nothing is serving on `AI_BASE_URL`, the first request fails, the stream
yields `unavailable`, the panel says *"Assistant unavailable."*, and every
other screen behaves exactly as before. This is a reliability requirement in
the PRD, and it is also what we demo on a laptop with no model loaded.

**6. Approval is one transaction, and the status flip is the lock.**
`approveProposal` flips `pending` to `approved` in the same transaction that
creates the tasks, blocks and events. A second click finds no pending row and
is told so. An error anywhere inside rolls the flip back, so the proposal
stays pending and the calendar is untouched. There is no half-created plan.

**7. The conflict check runs before anything is created, and the AI never
picks a side.** `findClashes` checks every proposed block against the user's
real calendar. If any clash, nothing is created and the clashes come back to
the browser, which opens the **existing** conflict dialog from the calendar.
`acceptOverlaps` is set only from the user's answer there, never from model
output.

**8. One parser for three calendars.**
Google, Microsoft and Canvas all publish an iCalendar feed. We wrote the
contract first and then one parser, one HTTP getter and one adapter.
Per-provider code is a `FeedProviderRules` value: what a valid link looks
like and what Settings calls it. The sync engine did not change, because it
only knows `ProviderAdapter`.

**9. The HTTP getter refuses private addresses.**
A user pastes a URL and the server fetches it. Without a check that is a
server-side request forgery hole straight into our own network. `checkAddress`
and `isPublicAddress` reject loopback, link-local and private ranges before
the request is made, and again on redirect.

**10. Misplaced logic we found and moved.**
Deliverable 04 named the client-side rules in `calendarApi.ts` as misplaced.
They are now in `server/calendar.ts`: merging the local layer, flagging new
conflicts and resolving a conflict. The client keeps only the store and the
subscription.

---

## Design diagrams

The rubric asks each member for at least four design diagrams of the code
they wrote, verified and approved by another member. Each set below has one
**conceptual** class diagram at the problem level, one **detailed** class
diagram at the solution level across the three layers, and two **sequence**
diagrams.

| Set | Member | Subject | Verified and approved by |
| --- | --- | --- | --- |
| AT1 to AT4 | Abel Tolla | The assistant turn and the approval gate | Athar Ahmad |
| AA1 to AA4 | Athar Ahmad | The chat transport and the assistant UI | Abel Tolla |
| DW1 to DW4 | David Worku | The calendar on real data, and tasks | Nader Abouelregal |
| NA1 to NA4 | Nader Abouelregal | The shared iCal reader and the three connections | Kero Shafik |
| KS1 to KS4 | Kero Shafik | The planning tables and their services | David Worku |

---

### Abel Tolla: the assistant turn and the approval gate

Sources: US-23, US-24 and US-27 in the [User Stories](https://github.com/abel-tolla/Atlas/blob/main/docs/User%20Stories.md); issues #148 to #152; the five rules in [AI shared rules](https://github.com/abel-tolla/Atlas/blob/main/docs/plans/ai-shared-rules.md).

#### AT1. Conceptual class diagram (problem level)

```mermaid
classDiagram
  class User
  class Question {
    text
    askedAt
  }
  class Assistant
  class Answer {
    text
  }
  class ReadTool {
    name
    purpose
  }
  class Suggestion {
    kind
    status
  }
  class WorkBlock {
    title
    start
    end
  }
  class Task {
    title
    estimate
    deadline
  }
  class Clash
  User "1" --> "0..*" Question : asks
  Question "1" --> "1" Assistant : goes to
  Assistant "1" --> "1" Answer : gives
  Assistant "1" ..> "0..*" ReadTool : looks things up with
  Assistant "1" --> "0..*" Suggestion : offers
  User "1" --> "0..*" Suggestion : approves, modifies or dismisses
  Suggestion "1" --> "0..*" WorkBlock : would create
  Suggestion "1" --> "0..*" Task : would create
  Suggestion "1" ..> "0..*" Clash : may run into
  User "1" --> "0..*" Clash : decides
```

The two relationships that carry the whole design: a Suggestion **would**
create blocks and tasks, and only a User can approve one. The Assistant has
no line to WorkBlock or Task at all.

#### AT2. Detailed class diagram (solution level, three layers)

```mermaid
classDiagram
  direction TB
  class ProposalCard {
    <<UI>>
    -busy: boolean
    -clashes: Clash[]
    -draft: ProposalPayload
    +approve(acceptOverlaps)
    +modify(payload)
    +dismiss()
  }
  class ProposalRoute {
    <<controller proposals id route>>
    +POST(request, params) Response
  }
  class AssistantRoute {
    <<controller api/assistant>>
    +maxDuration: 60
    +POST(request) Response
  }
  class TurnRunner {
    <<service turn.ts>>
    +MALFORMED_RETRIES: 1
    +runAssistantTurn(turn) AsyncGenerator~ChatStreamEvent~
  }
  class AssistantTurn {
    +system: string
    +messages: BetaMessageParam[]
    +tools: AiToolFactory[]
    +signal: AbortSignal
  }
  class ModelClient {
    <<model.ts>>
    +AI_MODEL: string
    +AI_MAX_TOKENS: 4096
    +AI_REQUEST_TIMEOUT_MS: 180000
    +AI_TURN_TIMEOUT_MS: 300000
    +aiClient() Anthropic
    +resetAiClient()
  }
  class Contract {
    <<contract.ts>>
    +defineAiTool(spec) AiToolFactory
    +AI_ERROR_MESSAGE: Record
  }
  class AiTool {
    <<interface>>
    +kind: AiToolKind
    +name: string
    +runnable: BetaRunnableTool
  }
  class AiError {
    +kind: AiErrorKind
    +event: ChatStreamEvent
  }
  class ProposalPayloadCheck {
    <<proposal.ts>>
    +ProposalPayload: ZodUnion
    +payloadProblem(payload) string
  }
  class ProposalService {
    <<service proposals.ts>>
    +createProposal(db, userId, payload) CreateOutcome
    +listPending(db, userId) ProposalView[]
    +approveProposal(db, userId, id, opts) ApproveOutcome
    +modifyProposal(db, userId, id, payload) ModifyOutcome
    +dismissProposal(db, userId, id) DismissOutcome
    -findClashes(db, userId, blocks) Clash[]
    -problemWith(payload) string
  }
  class ProposeTools {
    <<tools/propose.ts>>
    +propose_work_blocks
    +propose_plan
  }
  class BlockService {
    <<blocks.ts>>
    +createBlock(tx, userId, spec)
  }
  class TaskService {
    <<tasks.ts>>
    +createTask(tx, userId, input)
  }
  class CalendarService {
    <<calendar.ts>>
    +overlapsWith(db, userId, span) Hit[]
  }
  class proposals {
    <<Table>>
    +id: uuid
    +userId: text
    +kind: proposal_kind
    +status: proposal_status
    +payload: jsonb
  }
  ProposalCard ..> ProposalRoute : POST approve/modify/dismiss
  AssistantRoute ..> TurnRunner
  AssistantRoute ..> ProposeTools : builds with userId
  TurnRunner --> AssistantTurn
  TurnRunner ..> ModelClient
  TurnRunner ..> AiTool : calls by name
  TurnRunner ..> AiError : yields
  Contract ..> AiTool : builds
  ProposeTools ..|> AiTool
  ProposeTools ..> ProposalPayloadCheck : validates first
  ProposeTools ..> ProposalService : createProposal
  ProposalRoute ..> ProposalService
  ProposalService ..> ProposalPayloadCheck : re-checks on approve
  ProposalService ..> CalendarService : findClashes
  ProposalService ..> TaskService
  ProposalService ..> BlockService
  ProposalService ..> proposals
```

`ProposalService` is the only class with an arrow to both `proposals` and the
services that write real rows. That is the gate, and it is one file.

#### AT3. Sequence diagram: approve a proposal that runs into a busy slot

```mermaid
sequenceDiagram
  actor U as User
  participant C as ProposalCard (UI)
  participant R as POST /api/proposals/:id
  participant S as approveProposal
  participant TX as db.transaction
  participant OV as calendar.overlapsWith
  participant B as blocks.createBlock
  participant D as ConflictDialog (UI)

  U->>C: press Approve
  C->>R: POST {action: "approve"}
  R->>R: requireUser()
  R->>S: approveProposal(db, userId, id)
  S->>TX: begin
  TX->>TX: flip pending to approved, returning payload
  alt no pending row
    S-->>R: {status: "not_found"} or {status: "not_pending"}
    R-->>C: 404 / 409
  else flipped
    S->>S: ProposalPayload.safeParse + problemWith
    alt payload no longer valid
      S->>TX: rollback
      S-->>R: {status: "stale", message}
      R-->>C: 409 with a plain sentence
    else valid
      S->>OV: for each block, overlapsWith(start, end)
      OV-->>S: hits
      alt a block clashes
        S->>TX: rollback (the proposal is pending again)
        S-->>R: {status: "clash", clashes}
        R-->>C: 409 {clashes}
        C->>D: open the existing conflict dialog
        D-->>U: "Study block overlaps Shift. Keep which?"
        U->>D: "Both are fine"
        D->>C: accept
        C->>R: POST {action: "approve", acceptOverlaps: true}
        Note over S: the same path, with the clash check skipped
      else nothing clashes
        S->>B: createBlock for each spec
        B-->>S: {blockId, eventId}
        S->>TX: commit
        S-->>R: {status: "approved", blocks}
        R-->>C: 200
        C-->>U: the card leaves the thread, the blocks are on the calendar
      end
    end
  end
```

Rule 4 is in this picture: Atlas stops and hands the clash back. The second
request carries `acceptOverlaps: true`, and that flag is set only by the
user's answer in the dialog.

#### AT4. Sequence diagram: a turn whose tool input cannot be read

```mermaid
sequenceDiagram
  participant R as POST /api/assistant
  participant T as runAssistantTurn
  participant M as Ollama (local model)
  participant PT as propose_work_blocks
  participant V as ProposalPayload (Zod)
  participant DB as proposals table
  participant U as The user's screen

  R->>T: {system, messages, tools, signal}
  T->>T: build tools, open the emit queue
  T->>M: messages + 6 tool schemas (strict)
  M-->>T: tool_use propose_work_blocks {...}
  T->>PT: run(input)
  PT->>V: ProposalPayload.safeParse(input)
  alt the payload fails the strict check
    V-->>PT: error
    PT-->>T: throw
    Note over T: nothing is written. #149
    T->>M: re-send the turn once (MALFORMED_RETRIES = 1)
    M-->>T: unreadable again
    T-->>U: error {kind: "malformed_output"}<br/>"The assistant gave an answer Atlas could not read. Try rephrasing."
    T-->>U: done
  else the payload passes
    PT->>DB: insert one row, status pending
    PT->>T: emit {type: "proposal", proposal}
    PT-->>M: "I suggested 4 work blocks."
    M-->>T: final text
    T-->>U: text, then proposal, then done
  end
```

Every path ends in `done`, so the browser closes the stream on one event
whatever happened. No partial row is ever written.

---

### Athar Ahmad: the chat transport and the assistant UI

Sources: US-23 in the [User Stories](https://github.com/abel-tolla/Atlas/blob/main/docs/User%20Stories.md); issues #141 to #146; storyboard 5.3 in [Deliverable 02](Deliverable-02-Storyboarding).

#### AA1. Conceptual class diagram (problem level)

```mermaid
classDiagram
  class User
  class Screen {
    name
  }
  class EntryPoint {
    shape
  }
  class Conversation
  class Message {
    who
    text
  }
  class ReplyInProgress {
    partialText
  }
  class Progress {
    label
  }
  class Failure {
    friendlyMessage
  }
  User "1" --> "0..*" Screen : is on
  Screen "1" --> "1" EntryPoint : offers
  EntryPoint "1" --> "1" Conversation : opens
  Conversation "1" --> "0..*" Message : holds
  Conversation "1" --> "0..1" ReplyInProgress : is receiving
  Conversation "1" --> "0..1" Progress : shows
  Conversation "1" --> "0..1" Failure : may show
  User "1" ..> "1" Progress : can cancel
  User "1" ..> "1" Failure : can retry
```

`ReplyInProgress` is separate from `Message` on purpose. Text arriving right
now is shown, but it is not part of the conversation until the turn ends
well, so a cancelled or failed turn leaves no half answer behind.

#### AA2. Detailed class diagram (solution level, three layers)

```mermaid
classDiagram
  direction TB
  class AssistantBubble {
    <<UI>>
    +render() floating button
  }
  class AssistantPanel {
    <<UI>>
    -open: boolean
    -width: number
    +render(assistant)
  }
  class AssistantThread {
    <<UI>>
    +render(thread, partial, working, error)
  }
  class Composer {
    <<UI TodayView>>
    +onSubmit(text)
  }
  class useAssistant {
    <<hook>>
    +useAssistant() Assistant
  }
  class createAssistant {
    <<client logic useAssistant.ts>>
    -state: AssistantState
    -listeners: Set
    -current: number
    +getState() AssistantState
    +subscribe(listener) Unsubscribe
    +send(text) Promise
    +retry() Promise
    +cancel()
    +setDraft(draft)
    +dropProposal(id)
    +updateProposal(next)
    -runTurn() Promise
    -readEvents(body) AsyncGenerator
  }
  class AssistantState {
    +thread: Message[]
    +partial: string
    +working: boolean
    +proposals: ProposalView[]
    +error: AiError
    +draft: string
  }
  class AssistantRoute {
    <<controller api/assistant>>
    +dynamic: force-dynamic
    +maxDuration: 60
    +POST(request) Response
  }
  class Chat {
    <<service chat.ts>>
    +MAX_MESSAGES
    +MAX_CHARS
    +parseMessages(body) BetaMessageParam[]
    +sseResponse(events) Response
  }
  class PromptBuilder {
    <<prompt.ts>>
    +buildSystemPrompt(input) string
  }
  class TurnRunner {
    <<turn.ts>>
    +runAssistantTurn(turn) AsyncGenerator
  }
  class RequireUser {
    <<lib/auth/require-user.ts>>
    +requireUser() CurrentUser or Response
  }
  class ChatStreamEvent {
    <<union contract.ts>>
    +types: text, tool_start, tool_end, proposal, error, done
  }
  AssistantBubble ..> AssistantPanel : opens
  AssistantPanel ..> AssistantThread
  AssistantPanel ..> useAssistant
  Composer ..> useAssistant : send(text)
  useAssistant ..> createAssistant : useSyncExternalStore
  createAssistant --> AssistantState
  createAssistant ..> AssistantRoute : POST, SSE
  AssistantRoute ..> RequireUser
  AssistantRoute ..> Chat : parseMessages, sseResponse
  AssistantRoute ..> PromptBuilder
  AssistantRoute ..> TurnRunner
  Chat ..> ChatStreamEvent : one per data line
  createAssistant ..> ChatStreamEvent : reads
```

`createAssistant` is a plain object, not a hook, and it takes its `fetch` as
an argument. That is why the thread rules are tested with no browser and no
model: `useAssistant.test.ts` drives it with a fake fetch that yields a
scripted list of events.

#### AA3. Sequence diagram: ask a question and watch the reply arrive

```mermaid
sequenceDiagram
  actor U as User
  participant B as AssistantBubble
  participant P as AssistantPanel
  participant A as createAssistant
  participant R as POST /api/assistant
  participant PB as buildSystemPrompt
  participant T as runAssistantTurn
  participant M as Ollama (local model)
  participant TL as get_schedule / find_free_slots

  U->>B: press the bubble
  B->>P: open the panel
  U->>P: type "When am I free for two hours before Friday?"
  P->>A: send(text)
  A->>A: push the user message, working = true, partial = ""
  A->>R: POST {messages}
  R->>R: requireUser(), parseMessages
  R->>PB: buildSystemPrompt({user, today, tools})
  PB-->>R: system prompt with the user's name, time zone and today's date
  R->>T: runAssistantTurn({system, messages, tools, signal})
  T->>M: the turn
  M-->>T: tool_use find_free_slots
  T-->>A: data: {type: "tool_start", name: "find_free_slots"}
  A->>P: show "Looking at your calendar..."
  T->>TL: run(input)
  TL-->>T: the gaps, as text
  T-->>A: data: {type: "tool_end", ok: true}
  M-->>T: text, in pieces
  loop each piece
    T-->>A: data: {type: "text", text}
    A->>A: partial += text
    A->>P: render partial live
  end
  T-->>A: data: {type: "done"}
  A->>A: partial joins the thread as one assistant message, working = false
  A->>P: render the finished reply
  P-->>U: "You have 2 hours free Wednesday 2-4 PM and Thursday 10 AM-12 PM."
```

#### AA4. Sequence diagram: cancel, and a failed turn with Retry

```mermaid
sequenceDiagram
  actor U as User
  participant P as AssistantPanel
  participant A as createAssistant
  participant F as fetch (AbortController)
  participant R as POST /api/assistant
  participant S as sseResponse
  participant T as runAssistantTurn

  rect rgb(245,245,245)
    Note over U,T: Cancel (#144)
    U->>P: press Cancel while "Thinking..."
    P->>A: cancel()
    A->>F: controller.abort()
    F->>R: the connection closes
    R->>S: stream cancel()
    S->>T: generator.return()
    T->>T: the model call is aborted
    A->>A: drop partial, working = false, keep the draft
    A-->>U: no reply is added. The thread is as it was.
  end

  rect rgb(245,245,245)
    Note over U,T: Failure and Retry (#145)
    U->>P: ask again
    P->>A: send(text)
    A->>R: POST
    R->>T: run the turn
    T->>T: the model does not answer within AI_TURN_TIMEOUT_MS
    T-->>A: data: {type: "error", kind: "timeout", message: "That took too long. Try again."}
    T-->>A: data: {type: "done"}
    A->>A: drop partial, set error, keep the user's message and the draft
    A-->>U: the sentence, with a Retry button
    U->>P: press Retry
    P->>A: retry()
    A->>A: clear the error, re-send the same thread
    A->>R: POST
  end
```

Three rules are visible here. A cancelled turn adds nothing. A failed turn
keeps the question and the draft, so Retry costs one press. The user never
reads a code or a stack trace, only one of the four sentences in
`AI_ERROR_MESSAGE`.

---

### David Worku: the calendar on real data, and tasks

Sources: US-09 to US-14 in the [User Stories](https://github.com/abel-tolla/Atlas/blob/main/docs/User%20Stories.md); epics [#11](https://github.com/abel-tolla/Atlas/issues/11) Calendar View, [#12](https://github.com/abel-tolla/Atlas/issues/12) Hide, Notes and Priority, [#13](https://github.com/abel-tolla/Atlas/issues/13) Conflicts, [#14](https://github.com/abel-tolla/Atlas/issues/14) Your Own Events and [#18](https://github.com/abel-tolla/Atlas/issues/18) Tasks; the [Calendar Implementation Plan](https://github.com/abel-tolla/Atlas/blob/main/docs/Calendar%20Implementation%20Plan.md), Part E.

#### DW1. Conceptual class diagram (problem level)

```mermaid
classDiagram
  class User
  class Calendar {
    view
    range
  }
  class Event {
    title
    start
    end
    allDay
    source
  }
  class LocalLayer {
    notes
    priority
    important
    hidden
    overlapFriendly
  }
  class Conflict {
    acknowledged
  }
  class Task {
    title
    estimate
    deadline
    done
  }
  class Deadline {
    at
  }
  class HistoryEntry {
    kind
    summary
  }
  User "1" --> "1" Calendar : opens
  Calendar "1" --> "0..*" Event : shows in a range
  Event "1" --> "0..1" LocalLayer : is annotated by
  Event "2" --> "0..*" Conflict : overlaps in
  User "1" --> "0..*" Conflict : resolves
  Event "1" --> "0..*" HistoryEntry : records
  User "1" --> "0..*" Task : keeps
  Task "0..*" --> "0..1" Event : may be for
  Task "1" --> "0..1" Deadline : is due at
  Calendar "1" --> "0..*" Deadline : marks
```

A synced event is read-only. The local layer is the user's own writing on top
of it, and it is why Atlas never has to change the original in Google or
Canvas.

#### DW2. Detailed class diagram (solution level, three layers)

```mermaid
classDiagram
  direction TB
  class CalendarPage {
    <<UI>>
    -view: day, week or month
    -anchor: Date
  }
  class CalendarView {
    <<UI>>
  }
  class TimeGrid {
    <<UI>>
    +layoutDay(events)
  }
  class MonthGrid {
    <<UI>>
  }
  class DeadlineMark {
    <<UI>>
  }
  class ConflictDialog {
    <<UI>>
    +choose(keep)
  }
  class TasksPanel {
    <<UI>>
    -showDone: boolean
    -presetEventId: string
    +add(form)
    +complete(id)
    +remove(id)
  }
  class useEvents {
    <<hook>>
    +useEvents(range) EventsResult
  }
  class calendarApi {
    <<facade, client>>
    +getEvents(range) EventsResult
    +subscribe(listener)
    +moveEvent(id, start, end)
    +resolveConflict(ids, keep)
    +setLocal(id, key, value)
  }
  class taskApi {
    <<facade, client>>
    +getTasks(opts) TaskView[]
    +createTask(input)
    +updateTask(id, patch)
    +deleteTask(id)
  }
  class CalendarRoutes {
    <<controller api/calendar>>
    +GET /events
    +POST /events
    +PATCH /events/[id]
    +DELETE /events/[id]
    +POST /conflicts
  }
  class TaskRoutes {
    <<controller api/tasks>>
    +GET, POST
    +PATCH /[id]
    +DELETE /[id]
  }
  class EventsRoute {
    <<controller api/events>>
    +GET(from, to) EventSummary[]
  }
  class CalendarService {
    <<service calendar.ts>>
    +loadCalendar(db, userId, range) CalendarPayload
    +createEvent(db, userId, input) WriteResult
    +updateEvent(db, userId, id, input) WriteResult
    +deleteEvent(db, userId, id)
    +setLocal(db, userId, id, key, value)
    +resolveConflict(db, userId, ids, keep)
    +overlapsWith(db, userId, span) Hit[]
  }
  class TaskService {
    <<service tasks.ts>>
    +listTasks(db, userId, opts) TaskView[]
    +tasksDueBetween(db, userId, from, to)
    +tasksForEvent(db, userId, eventId)
    +createTask(db, userId, input) TaskView
  }
  class ReadOnlyError {
    <<error>>
  }
  class CalendarInputError {
    <<error>>
  }
  class events {
    <<Table>>
  }
  class event_overrides {
    <<Table>>
  }
  class tasks {
    <<Table>>
  }
  CalendarPage ..> CalendarView
  CalendarView ..> TimeGrid
  CalendarView ..> MonthGrid
  TimeGrid ..> DeadlineMark
  CalendarView ..> ConflictDialog
  CalendarPage ..> useEvents
  useEvents ..> calendarApi : subscribe + getEvents
  calendarApi ..> CalendarRoutes : fetch
  TasksPanel ..> taskApi
  TasksPanel ..> EventsRoute : the event picker
  taskApi ..> TaskRoutes
  CalendarRoutes ..> CalendarService
  TaskRoutes ..> TaskService
  EventsRoute ..> TaskService
  CalendarService ..> ReadOnlyError : throws for a synced event
  CalendarService ..> CalendarInputError : throws for a bad span
  CalendarService ..> events
  CalendarService ..> event_overrides
  TaskService ..> tasks
```

`calendarApi` kept its shape from Deliverable 04 and only its bodies changed,
from the mock store to `fetch`. Not one view component was edited. That is
the facade earning its place.

#### DW3. Sequence diagram: open the calendar on real rows

```mermaid
sequenceDiagram
  actor U as User
  participant P as CalendarPage (UI)
  participant H as useEvents
  participant A as calendarApi (facade)
  participant R as GET /api/calendar/events
  participant S as loadCalendar
  participant DB as Neon
  participant V as TimeGrid (UI)

  U->>P: open /calendar, week view
  P->>H: useEvents({from, to})
  H->>A: subscribe(listener)
  H->>A: getEvents(range)
  A->>R: fetch ?from=&to=
  R->>R: requireUser()
  R->>S: loadCalendar(db, userId, range)
  S->>DB: select events in range, not deleted, visible calendars only
  S->>DB: select event_overrides for those ids
  S->>S: merge the local layer (notes, priority, important, hidden)
  S->>S: findConflicts over the merged list
  S->>DB: select the sync status of the connections
  S-->>R: {events, conflicts, status, history}
  R-->>A: 200 JSON
  A->>A: store and notify
  A-->>H: EventsResult
  H-->>P: events, loading = false
  P->>V: layoutDay for each day
  V-->>U: cards, side by side where they overlap, "!" on a conflict,<br/>a deadline drawn at its own hour
```

Deliverable 04 showed this same flow with the merge and the conflict pass
running on the client. Both now run in `loadCalendar`, on the server, next to
the database.

#### DW4. Sequence diagram: plan for an event, from the calendar to a task

```mermaid
sequenceDiagram
  actor U as User
  participant V as Event popover (UI)
  participant T as TasksPanel (UI)
  participant E as GET /api/events
  participant A as taskApi
  participant R as POST /api/tasks
  participant S as tasks.createTask
  participant DB as Neon

  U->>V: open a Canvas assignment, press "Plan for this event"
  V->>T: open Tasks with presetEventId
  T->>E: GET ?from=now&to=now+120d
  E-->>T: EventSummary[] for the picker
  T-->>U: the form, with the assignment already chosen
  U->>T: title, estimate 90 min, deadline
  T->>A: createTask({title, estimateMinutes, deadlineAt, eventId})
  A->>R: POST JSON
  R->>R: requireUser()
  R->>S: createTask(db, userId, input)
  S->>S: check the title, the estimate and the deadline
  alt bad input
    S-->>R: throw TaskInputError
    R-->>T: 400 {error: a sentence the user can act on}
    T-->>U: the message under the field
  else ok
    S->>DB: insert tasks row
    S-->>R: TaskView
    R-->>T: 201
    T->>A: getTasks()
    T-->>U: the task is in the open list, with its deadline
  end
```

The task row is what makes the assistant useful later: `get_tasks` reads it,
and a proposal can place work blocks against it.

---

### Nader Abouelregal: the shared iCal reader and the three connections

Sources: US-04, US-06 and US-09 in the [User Stories](https://github.com/abel-tolla/Atlas/blob/main/docs/User%20Stories.md); epics [#8](https://github.com/abel-tolla/Atlas/issues/8) Connect Google Calendar, [#9](https://github.com/abel-tolla/Atlas/issues/9) Sync Events, [#10](https://github.com/abel-tolla/Atlas/issues/10) Connect Microsoft Calendar and [#44](https://github.com/abel-tolla/Atlas/issues/44) Connect Canvas; the [iCal Contract](https://github.com/abel-tolla/Atlas/blob/main/docs/iCal%20Contract.md).

#### NA1. Conceptual class diagram (problem level)

```mermaid
classDiagram
  class User
  class CalendarLink {
    url
    provider
  }
  class Connection {
    provider
    status
    lastSynced
  }
  class SourceCalendar {
    name
    visible
  }
  class ImportedEvent {
    title
    start
    end
    allDay
  }
  class SyncRun {
    trigger
    status
    counts
  }
  class LinkProblem {
    reason
  }
  User "1" --> "0..*" CalendarLink : pastes
  CalendarLink "1" --> "1" Connection : becomes, once it is proved to work
  CalendarLink "1" ..> "0..1" LinkProblem : may be refused as
  Connection "1" --> "0..*" SourceCalendar : holds
  SourceCalendar "1" --> "0..*" ImportedEvent : holds
  Connection "1" --> "0..*" SyncRun : records
```

`LinkProblem` is in the problem model on purpose. Pasting a link is the step
a user is most likely to get wrong, so "why it was refused" is part of the
feature, not an afterthought.

#### NA2. Detailed class diagram (solution level, three layers)

```mermaid
classDiagram
  direction TB
  class FeedConnectForm {
    <<UI>>
    -url: string
    -error: string
    +submit()
  }
  class ConnectionsPanel {
    <<UI settings>>
    +render(connections)
    +toggleCalendar(id, visible)
  }
  class ConnectRoutes {
    <<controller api/connect>>
    +POST /google
    +POST /microsoft
    +POST /canvas
    +maxDuration
  }
  class ConnectFlow {
    <<service ical/connect.ts>>
    +checkedUrl(raw) URL
    +connectFeed(db, userId, feedUrl, rules, deps) Result
    -explain(error, rejected) never
  }
  class FeedProviderRules {
    <<interface, strategy>>
    +provider: Provider
    +check(input) URL
    +label(url) string
  }
  class GoogleRules {
    <<google rules>>
  }
  class MicrosoftRules {
    <<microsoft rules>>
  }
  class CanvasRules {
    <<canvas rules>>
  }
  class IcalAdapter {
    <<ical/adapter.ts>>
    +FEED_CALENDAR_ID: "feed"
    +createIcalAdapter(get) ProviderAdapter
    +fetchIcs(get, url) string
  }
  class ProviderAdapter {
    <<interface>>
    +listCalendars(credentials)
    +fetchEvents(credentials, calendar, window)
    +refresh(credentials)
  }
  class IcsParser {
    <<ical/parse.ts>>
    +checkIcs(text) {name}
    +parseIcs(text, window) IcsFeed
  }
  class Http {
    <<ical/http.ts>>
    +createHttpsGet(options) HttpGet
    +httpsGet: HttpGet
    +checkAddress(raw) URL
    +isPublicAddress(address) boolean
  }
  class ConnectError {
    <<error>>
    +code: ConnectErrorCode
  }
  class FeedFormatError {
    <<error>>
  }
  class UnsafeAddressError {
    <<error>>
  }
  class SyncEngine {
    <<sync/engine.ts>>
    +syncAccount(db, id, trigger, deps)
    +syncAllAccounts(db, deps)
  }
  class connected_accounts {
    <<Table>>
    +authType: auth_type
    +externalAccountId: text
  }
  class source_calendars {
    <<Table>>
  }
  class events {
    <<Table>>
  }
  FeedConnectForm ..> ConnectRoutes
  ConnectionsPanel ..> ConnectRoutes
  ConnectRoutes ..> ConnectFlow
  ConnectFlow ..> FeedProviderRules : check and label
  GoogleRules ..|> FeedProviderRules
  MicrosoftRules ..|> FeedProviderRules
  CanvasRules ..|> FeedProviderRules
  ConnectFlow ..> IcalAdapter : fetchIcs, to prove the link first
  ConnectFlow ..> ConnectError : throws
  ConnectFlow ..> SyncEngine : first sync
  IcalAdapter ..|> ProviderAdapter
  IcalAdapter ..> IcsParser
  IcalAdapter ..> Http
  IcsParser ..> FeedFormatError : throws
  Http ..> UnsafeAddressError : throws
  SyncEngine ..> ProviderAdapter
  SyncEngine ..> connected_accounts
  SyncEngine ..> source_calendars
  SyncEngine ..> events
```

One adapter, one parser, one HTTP getter, three small rule objects. The sync
engine from Deliverable 04 was not touched: it still only knows
`ProviderAdapter`.

#### NA3. Sequence diagram: connect Google Calendar with a secret iCal link

```mermaid
sequenceDiagram
  actor U as User
  participant F as FeedConnectForm (UI)
  participant R as POST /api/connect/google
  participant C as connectFeed
  participant G as GoogleRules.check
  participant H as httpsGet (address guard)
  participant P as checkIcs
  participant DB as Neon
  participant E as syncAccount

  U->>F: paste the secret address in iCal format
  F->>R: POST {url}
  R->>R: requireUser()
  R->>C: connectFeed(db, userId, url, GoogleRules, deps)
  C->>G: check(url)
  alt not a Google calendar link
    G-->>C: throw ConnectError("rejected")
    C-->>R: ConnectError
    R-->>F: 400 "That is not a Google Calendar link..."
  else the shape is right
    C->>H: fetchIcs(url)
    H->>H: checkAddress: reject loopback, link-local and private ranges
    alt a private address
      H-->>C: UnsafeAddressError
      C-->>F: 400 "unsafe_address"
    else public
      H-->>C: the ICS text
      C->>P: checkIcs(text)
      alt not an iCalendar feed
        P-->>C: FeedFormatError
        C-->>F: 400 "That calendar link didn't work. Copy it again..."
      else a real feed
        P-->>C: {name}
        Note over C: only now is anything saved
        C->>DB: upsert connected_accounts (authType "ical",<br/>externalAccountId = sha256 of the url)
        C->>E: syncAccount(db, id, "connect", deps)
        E->>DB: upsert source_calendars "feed", then the events
        E-->>C: SyncResult {created, updated, removed}
        C-->>R: {accountId, sync}
        R-->>F: 200
        F-->>U: "Google connected. 143 events imported."
      end
    end
  end
```

The link is proved to work before a row is written, so a typo never becomes a
broken connection the user has to hunt for in Settings. Re-pasting the same
link updates the same connection, because the account id is a hash of the
URL.

#### NA4. Sequence diagram: the daily sync reads three feeds through one adapter

```mermaid
sequenceDiagram
  participant C as Vercel Cron
  participant R as GET /api/cron/daily-sync
  participant E as syncAllAccounts
  participant A as syncAccount
  participant AD as createIcalAdapter()
  participant H as httpsGet
  participant P as parseIcs
  participant DB as Neon

  C->>R: GET with the Bearer secret
  R->>R: timingSafeEqual
  R->>E: syncAllAccounts(db, deps)
  E->>DB: select accounts that are not needs_reconnect
  loop each account: Google, Outlook, Canvas
    E->>A: syncAccount(db, id, "daily", deps)
    A->>DB: claimLock (sync_locked_until)
    alt already locked by Sync Now
      A-->>E: {outcome: "skipped"}
    else claimed
      A->>DB: insert sync_runs (running)
      A->>AD: listCalendars(credentials)
      AD-->>A: one calendar, FEED_CALENDAR_ID "feed"
      A->>AD: fetchEvents(credentials, "feed", window)
      AD->>H: withRetry(get the ICS)
      H-->>AD: the text
      AD->>P: parseIcs(text, window)
      Note over P: one parser for all three.<br/>It reads Windows time-zone names,<br/>all-day events and Canvas assignments.
      P-->>AD: IcsFeed {events}
      AD-->>A: RemoteEvent[]
      A->>DB: upsert events, mark the missing ones deleted
      A->>DB: sync_runs succeeded, clear the lock
    end
  end
  E-->>R: SyncResult[]
  R-->>C: counts only
```

---

### Kero Shafik: the planning tables and their services

Sources: US-14, US-15 and US-16 in the [User Stories](https://github.com/abel-tolla/Atlas/blob/main/docs/User%20Stories.md); issues [#119](https://github.com/abel-tolla/Atlas/issues/119) to [#127](https://github.com/abel-tolla/Atlas/issues/127), under epics [#18](https://github.com/abel-tolla/Atlas/issues/18) Tasks and [#19](https://github.com/abel-tolla/Atlas/issues/19) Work Blocks; the "Data" section of the [PRD](https://github.com/abel-tolla/Atlas/blob/main/docs/PRD.md).

#### KS1. Conceptual class diagram (problem level)

```mermaid
classDiagram
  class User
  class Task {
    title
    estimate
    deadline
    important
    done
  }
  class WorkBlock {
    when
  }
  class Event {
    title
    start
    end
  }
  class TrackedTime {
    minutes
  }
  class Progress {
    estimated
    done
    remaining
  }
  class Proposal {
    kind
    status
  }
  User "1" --> "0..*" Task : keeps
  User "1" --> "0..*" WorkBlock : schedules
  WorkBlock "1" --> "1" Event : occupies
  WorkBlock "0..*" --> "0..*" Task : covers
  WorkBlock "1" --> "0..*" TrackedTime : records per task
  Task "1" --> "1" Progress : has
  Proposal "1" ..> "0..*" WorkBlock : would create
  Proposal "1" ..> "0..*" Task : would create
  Task "0..*" --> "0..1" Event : may be for
```

A task and an event are separate on purpose: one task can be worked on in
several sittings, and one event (a midterm) can start a whole list of tasks.
A work block is the thing that joins them.

#### KS2. Detailed class diagram (solution level, three layers)

```mermaid
classDiagram
  direction TB
  class TasksPanel {
    <<UI>>
  }
  class ProposalCard {
    <<UI>>
  }
  class TaskRoutes {
    <<controller api/tasks>>
    +GET, POST, PATCH, DELETE
  }
  class TaskService {
    <<service tasks.ts>>
    +listTasks(db, userId, opts) TaskView[]
    +tasksDueBetween(db, userId, from, to)
    +tasksForEvent(db, userId, eventId)
    +getTask(db, userId, id)
    +createTask(db, userId, input) TaskView
    +updateTask(db, userId, id, patch)
    +deleteTask(db, userId, id) boolean
  }
  class TaskInputError {
    <<error>>
  }
  class BlockService {
    <<service blocks.ts>>
    +getBlock(db, userId, id) BlockView
    +listBlocks(db, userId, range) BlockView[]
    +taskProgress(db, userId) TaskProgressView[]
    +createBlock(db, userId, input) {block, overlaps}
    +setBlockTasks(db, userId, id, taskIds)
    +moveBlock(db, userId, id, times)
    +trackMinutes(db, userId, id, perTask)
    +deleteBlock(db, userId, id)
    -ownedTasks(db, userId, ids)
    -rollUpMinutes(db, userId, taskIds)
  }
  class BlockInputError {
    <<error>>
  }
  class CalendarService {
    <<calendar.ts>>
    +createEvent(db, userId, input) WriteResult
    +updateEvent(db, userId, id, input)
    +deleteEvent(db, userId, id)
  }
  class tasks {
    <<Table 0003_tasks.sql>>
    +id: uuid
    +userId: text
    +title: text
    +estimateMinutes: integer
    +minutesDone: integer
    +deadlineAt: timestamptz
    +important: boolean
    +eventId: uuid
    +completedAt: timestamptz
  }
  class work_blocks {
    <<Table>>
    +id: uuid
    +userId: text
    +eventId: uuid, unique, cascade
  }
  class work_block_tasks {
    <<Table>>
    +blockId: uuid
    +taskId: uuid
    +minutesDone: integer
    +PK(blockId, taskId)
    +check minutes >= 0
  }
  class events {
    <<Table>>
  }
  class proposals {
    <<Table 0006_proposals.sql>>
  }
  TasksPanel ..> TaskRoutes
  ProposalCard ..> BlockService : through approveProposal
  TaskRoutes ..> TaskService
  TaskService ..> TaskInputError : throws
  TaskService ..> tasks
  BlockService ..> BlockInputError : throws
  BlockService ..> CalendarService : a block's time is its event's time
  BlockService ..> work_blocks
  BlockService ..> work_block_tasks
  BlockService ..> tasks : rolls up minutes_done
  CalendarService ..> events
  work_blocks "1" --> "1" events : cascade delete
  work_blocks "1" --> "0..*" work_block_tasks
  tasks "1" --> "0..*" work_block_tasks
  tasks "0..*" --> "0..1" events
```

Three constraints do work that code would otherwise have to do, and do it
better, because the database cannot forget:

- `work_blocks.event_id` is **unique** and **cascade delete**. A block cannot
  share an event, and deleting the event deletes the block. Without its time
  a block is nothing.
- `work_block_tasks` has a **composite primary key** on `(block_id, task_id)`.
  Adding the same task to a block twice cannot double its tracked time.
- A **check constraint** keeps `minutes_done` at zero or above, so no rounding
  mistake can push a task's progress backwards.

#### KS3. Sequence diagram: approving a plan creates tasks, events and blocks in one transaction

```mermaid
sequenceDiagram
  participant S as approveProposal
  participant TX as db.transaction
  participant T as tasks.createTask
  participant B as blocks.createBlock
  participant C as calendar.createEvent
  participant DB as Neon

  S->>TX: begin
  TX->>DB: update proposals set status = approved where status = pending
  Note over TX: the flip is the lock. A second click finds no pending row.
  loop each new task in the payload
    S->>T: createTask(tx, userId, task)
    T->>DB: insert tasks
    T-->>S: id, kept to fill taskIndexes
  end
  loop each proposed block
    S->>B: createBlock(tx, userId, spec)
    B->>C: createEvent(title, startsAt, endsAt, category "Work block")
    C->>C: check the times, refuse an end before the start
    C->>DB: insert events, insert the history entry
    C-->>B: {event, overlaps}
    B->>DB: insert work_blocks (eventId)
    B->>DB: insert work_block_tasks, one row per task
    B-->>S: {blockId, eventId}
  end
  alt anything throws
    TX->>DB: rollback, the flip included
    Note over S: the proposal is pending again and the calendar is untouched
  else all good
    TX->>DB: commit
  end
```

Before this design the three writes were separate, and a failure partway left
orphan tasks on the user's screen. One transaction, one outcome.

#### KS4. Sequence diagram: track a block, and watch task progress follow

```mermaid
sequenceDiagram
  actor U as User
  participant I as Inbox "How did it go?" (UI)
  participant B as blocks.trackMinutes
  participant RU as rollUpMinutes
  participant P as blocks.taskProgress
  participant DB as Neon

  U->>I: "About right" on a finished block
  I->>B: trackMinutes(db, userId, blockId, perTask)
  B->>DB: update work_block_tasks.minutes_done for each task
  B->>RU: rollUpMinutes(db, userId, touched task ids)
  RU->>DB: sum work_block_tasks.minutes_done per task
  RU->>DB: write the sum into tasks.minutes_done
  Note over RU: the sum is the truth, the column is the cache.<br/>Re-tracking the same block cannot double-count.
  B-->>I: BlockView
  I->>P: taskProgress(db, userId)
  P->>DB: estimate_minutes and minutes_done per open task
  P-->>I: TaskProgressView[] {estimated, done, remaining}
  I-->>U: "CS 321 midterm: 90 of 240 minutes done"
  Note over P: get_planning_stats reads exactly this,<br/>so the assistant and the screen agree.
```

---

## Software reuse

We did not copy classes or methods from any other project. Every reused
element is a package listed in `web/package.json`, used through its public
API. The table below adds what this sprint brought in; the rest carried over
from [Deliverable 04](Deliverable-04-Business-Logic#software-reuse).

| Reused element | Original author | Where we use it | Link |
| --- | --- | --- | --- |
| **Ollama**: serves the local model and exposes an Anthropic-compatible `/v1/messages` endpoint | Ollama | The assistant's model host, through `AI_BASE_URL` | https://ollama.com |
| **`@anthropic-ai/sdk`**: the typed client, the streaming tool runner (`client.beta.messages.toolRunner`) and `betaZodTool` | Anthropic | `web/src/server/ai/model.ts`, `turn.ts`, `contract.ts` | https://github.com/anthropics/anthropic-sdk-typescript |
| **Zod**: schema validation, used for every tool input and for the proposal payload | Colin McDonnell and contributors | `web/src/server/ai/proposal.ts`, `web/src/server/ai/tools/*` | https://zod.dev |
| **Server-Sent Events** (a web platform feature, not a package): the one-way stream format | WHATWG | `web/src/server/ai/chat.ts`, `useAssistant.ts` | https://html.spec.whatwg.org/multipage/server-sent-events.html |
| **`Intl.DateTimeFormat`** (a platform feature): all time-zone arithmetic, so no time-zone package is installed | ECMA-402 | `web/src/server/ai/zone.ts` | https://tc39.es/ecma402/ |
| **`AbortSignal.timeout` and `AbortSignal.any`** (platform features): the turn budget and the Cancel button in one signal | WHATWG | `web/src/server/ai/turn.ts` | https://developer.mozilla.org/docs/Web/API/AbortSignal |
| Auth.js, Drizzle ORM, Next.js App Router, Neon, PGlite, Resend, Vercel Cron, date-fns, lucide-react, Alata | see Deliverable 04 | unchanged | [Deliverable 04](Deliverable-04-Business-Logic#software-reuse) |

**Tutorials, posts and tools we followed.** We read the Anthropic SDK's tool
runner documentation and the Ollama documentation for its Anthropic-compatible
endpoint. We read the MDN pages for Server-Sent Events and `AbortSignal`. We
used an AI coding assistant during implementation; every line it produced was
reviewed by the member who owns the piece before it was committed, and the
design documents in `docs/` were written first and by hand.

**Was reuse beneficial?** Yes, with two clear costs.

- **The SDK's tool runner was the single biggest saving.** It handles the
  multi-turn loop of "model asks for a tool, we run it, we send the result
  back" and the streaming, so `turn.ts` is about a hundred lines instead of
  several hundred.
- **`betaZodTool` ties the schema to the runtime check.** One Zod object is
  both the JSON schema the model is given and the validation that runs before
  our code sees the input. There is no second copy to drift.
- **Not installing a time-zone package was also a saving.** `Intl` is in the
  platform, is correct, and needs no updates when a country changes its rules.
- **Cost 1: the SDK is tied to one API shape.** Using Ollama meant finding a
  server that speaks that shape. It does, so this cost us reading rather than
  code, but a different model host could have cost a rewrite.
- **Cost 2: a local model is slower and less reliable than a hosted one.** We
  raised the request timeout to 180 seconds and the turn timeout to 300
  seconds, because a 7B model loads gigabytes of weights from disk on the
  first call after a restart. The error path (#145, #146) is not decoration
  for us; we hit it regularly in development.

---

## Agreement minutes with the GTA

> **TODO: fill this in before submission.** This section is worth 15 points.
> Record the GTA's name, the meeting date, the feature and issue numbers you
> agreed on, the UX categories the GTA accepted, and any change the GTA asked
> for.

What we brought to the meeting, from the repository:

- **Feature agreed:** the AI assistant with proposals and approval, that is
  epics **AI Chat #24**, **AI Tools #25** and **Proposals and Approval #26**,
  built as user stories **#140 to #158**.
- **UX categories:** progressive disclosure and complementary view, as set
  out in [The Endgame feature](#the-endgame-feature).
- **Pending work shown from the previous sprint:** the calendar on real data
  (change log #1) and the design diagrams that Deliverable 04 left as TODO
  for Kero Shafik, David Worku and Nader Abouelregal, which are now in
  [Design diagrams](#design-diagrams).

---

## Takeaways from UX design, software design and implementation

### How UX design refined the product

> **TODO: add the three screenshots named below** to
> `Atlas Wiki/images/` and link them here. The rubric asks for three
> screenshots of the product, each with its justification. The justifications
> are written; only the image files are missing.

**1. The assistant is a bubble, not a page.**
*Screenshot to add: `endgame-bubble.png`, the Today screen with the bubble in
the corner.*
The first design had the assistant as a sixth item in the sidebar, next to
Calendar and Tasks. Storyboarding showed the problem: a user who is looking at
Thursday in the week view and wants to ask about Thursday had to leave the
week view to ask. The assistant became a floating bubble that opens into a
side panel on every screen, so the question is asked next to the thing it is
about. On Calendar and Schedule it is a panel beside the grid; elsewhere it
is the bubble. This is US-23, and it is the reason the complementary view
works at all: both views are on screen at once.

**2. The proposal card shows the heading first, the blocks next, and the edit
fields only on request.**
*Screenshot to add: `endgame-proposal-card.png`, a card reading "3 tasks and
4 work blocks".*
Our first card listed every block with every field editable. It was the
tallest thing on the screen and it made a suggestion look like a form to fill
in, when the common answer is simply "yes". The card now leads with one line
("3 tasks and 4 work blocks"), lists the blocks with their times underneath,
and keeps the edit fields behind **Modify**. Approve is one press for the
common case, and the long form is still one press away. This is the
progressive disclosure category in one component.

**3. A deadline is drawn at its own hour, and the week starts on Sunday.**
*Screenshot to add: `endgame-calendar-week.png`, the week view with a
deadline mark.*
We used Atlas ourselves for a week and both details went wrong in the same
way: we missed things. A deadline shown only in the all-day strip at the top
was read as "some time that day" and then forgotten, and a week starting on
Monday made every one of us misread which column was today. Commits
`aa2cfa5` and `bc48e04` fixed both. Neither was in any requirement. We found
them by using the product.

### Two problems we found during design, not implementation

> **TODO: add the two documentation screenshots** named below to
> `Atlas Wiki/images/`. The rubric asks for screenshots of the documentation
> in which each problem was caught.

**1. "The AI must not change my calendar" is not enforceable with a status
column.**
*Documentation screenshot to add: `endgame-design-proposals.png`, the
"Rules for the AI" section of `docs/PRD.md` next to the target-file table in
`docs/plans/ai-proposals.md`.*
Our first data design gave `events` a `status` column with a `proposed`
value. While we were writing the Proposals plan, before any code, we walked
through what would have to be true for that to be safe: every query in the
calendar, in the sync engine, in the export and in every future feature would
have to remember `WHERE status <> 'proposed'`. One forgotten clause and a
suggestion appears on the user's calendar as a real commitment. We changed
the design to a separate `proposals` table, so a propose tool has nowhere to
write a real event even if it tries. Caught in design, this cost us one
paragraph. Caught in implementation, it would have cost a migration, a data
fix and a rewrite of every calendar query.

**2. Three AI epics, three people, one set of files.**
*Documentation screenshot to add: `endgame-design-contract.png`, the frozen
contract table and the file-ownership table in
`docs/plans/ai-shared-rules.md`.*
The three epics (Chat, Tools, Proposals) all needed the same tool type, the
same stream events, the same error strings and the same model client. Our
first plan was to build them in order, which meant two people idle. Our
second plan was to build them at once, which we could see would end in a
merge conflict in every shared file. Before any slice started we froze six
files as the contract (`contract.ts`, `model.ts`, `turn.ts`, `proposal.ts`,
the `proposals` table and its migration), wrote a file-ownership table saying
who may edit what, made `globals.css` append-only, and gave each slice its
own git worktree with a written plan. The three branches merged in commits
`9f17e32`, `c6e8f2f` and `f9294cc` with no conflict in any shared file. The
cost was one commit (`5d6fd81`) and one afternoon of design.

### Takeaways from software design

- **A seam is worth building before you need it.** `calendarApi.ts` was
  written as a facade over mock data in Sprint 1. In this sprint we replaced
  its bodies with `fetch` calls and no view component changed. The same is
  true of `ProviderAdapter`: switching Google, Microsoft and Canvas from REST
  APIs to iCal links did not touch the sync engine.
- **Put the rule where it cannot be skipped.** The rules we are proudest of
  are not in comments. "The AI cannot write events" is a table boundary. "A
  task cannot be added to a block twice" is a primary key. "A proposal is
  approved once" is a conditional `UPDATE` inside a transaction.
- **Dependency injection is what made the AI testable.** Nothing in the test
  suite calls a model. `createAssistant` takes its `fetch`, the tools take
  their database, the sync engine takes its adapters, and `aiClient()` can be
  reset. 702 tests pass in under five minutes with no network and no API key.

### Takeaways from implementation

- **Parallel work needs a written contract, not good intentions.** See
  problem 2 above.
- **The unhappy path is most of the work on an AI feature.** Timeout,
  cancel, model down, unreadable output, a stale proposal, a deleted task, a
  busy slot, a double click. Each is a branch in `turn.ts` or
  `approveProposal`, and each has a test.
- **Tests fight each other if you let them.** Every test file starts its own
  in-memory PGlite database. One worker per core starved them, and the suite
  failed in ways the code had nothing to do with. Bounding the worker count
  (`9dc36ed`) fixed it.

### Current state

| Check | Result |
| --- | --- |
| `npx tsc --noEmit` | Passes with no errors |
| `npx vitest run` | **35 files, 702 tests passed, 1 skipped**, in 294 seconds |

---

## What is next for Atlas

### Immediately after this sprint

| # | Work | Issue | Why it is first |
| --- | --- | --- | --- |
| 1 | **Persistent chat threads** | [#185](https://github.com/abel-tolla/Atlas/issues/185), [#186](https://github.com/abel-tolla/Atlas/issues/186) | The thread lives in memory. A refresh loses it. This is the first thing every tester asked for. |
| 2 | **Reschedule proposals** | [#183](https://github.com/abel-tolla/Atlas/issues/183), [#184](https://github.com/abel-tolla/Atlas/issues/184) | `propose_reschedule` moves an existing block instead of making a new one. The approval gate and the clash check already exist, so this is one more propose tool. |
| 3 | **Zones, buffers and a work cap** | [#165](https://github.com/abel-tolla/Atlas/issues/165) to [#170](https://github.com/abel-tolla/Atlas/issues/170) | `find_free_slots` currently offers any gap in the day. It should not offer 2 AM. Zones are the user's own rules about where Atlas may plan. |
| 4 | **Block tracking in the inbox** | [#128](https://github.com/abel-tolla/Atlas/issues/128) to [#133](https://github.com/abel-tolla/Atlas/issues/133) | `trackMinutes` and `taskProgress` are written and tested. The one-tap inbox prompt is the UI that feeds them. |
| 5 | **Plan from pasted instructions** | [#159](https://github.com/abel-tolla/Atlas/issues/159) to [#163](https://github.com/abel-tolla/Atlas/issues/163) | `propose_plan` and the `plan` proposal kind already exist. What is missing is the paste input and the full review screen. |

### Later

- **Learning from tracked time** ([#177](https://github.com/abel-tolla/Atlas/issues/177) to [#181](https://github.com/abel-tolla/Atlas/issues/181)). Once blocks are tracked, Atlas knows that this user's "one hour" of reading is really ninety minutes, and estimates stop being guesses. This is the feature that makes Atlas better than a calendar with a chatbot in it.
- **Fixed, rolling and target routines** ([#134](https://github.com/abel-tolla/Atlas/issues/134) to [#176](https://github.com/abel-tolla/Atlas/issues/176)). The Routines page is still a placeholder.
- **Custom alerts** ([#199](https://github.com/abel-tolla/Atlas/issues/199) to [#209](https://github.com/abel-tolla/Atlas/issues/209)): in-app and email first, then PWA push and SMS.
- **Connect Apple Calendar** over CalDAV ([#195](https://github.com/abel-tolla/Atlas/issues/195) to [#198](https://github.com/abel-tolla/Atlas/issues/198)). The `ProviderAdapter` interface means this is one new adapter.
- **24-hour undo** ([#187](https://github.com/abel-tolla/Atlas/issues/187), [#188](https://github.com/abel-tolla/Atlas/issues/188)). Approving a plan creates several rows at once, which is exactly when a user wants one button to take it back.
- **Real-time sync by webhook** ([#211](https://github.com/abel-tolla/Atlas/issues/211)), to replace the daily poll.

### Known limits we would fix first

| Limit | Where | What it would take |
| --- | --- | --- |
| The chat thread is lost on refresh | `useAssistant.ts` | #185, a `chat_messages` table |
| A block's time is split evenly across its tasks | `work_block_tasks` | A `planned_minutes` column, when a user asks for it |
| iCal feeds are read-only and refresh once a day | `server/ical/*` | OAuth apps for Google and Microsoft, which need app verification |
| Free slots ignore sleep and working hours | `free-slots.ts` | Zones, #165 to #170 |
| The local model is slow on a cold start | `model.ts` | A hosted endpoint; `AI_BASE_URL` is already the only setting that would change |

---

## Demo plan

10 minutes, in class, 2026-12-03. The demo comes first, as the deliverable
asks.

| Time | What | Who |
| --- | --- | --- |
| 0:00–0:30 | What Atlas is, in two sentences | **TODO** |
| 0:30–2:00 | **Demo:** sign in. Connect a Google Calendar link in Settings. Events appear, colour-coded by source. | **TODO** |
| 2:00–3:30 | **Demo:** the calendar on real data. Week view, a conflict with its "!" badge, a deadline mark, drag an Atlas event to a new time, add a task from an assignment. | **TODO** |
| 3:30–6:00 | **Demo, the Endgame feature:** ask the three questions. "What should I work on right now?" "When am I free for two hours before Friday?" "Plan study blocks for my CS 321 midterm." Approve the proposal. Show the blocks appear on the calendar. Approve one into a busy slot and show the conflict dialog. | **TODO** |
| 6:00–6:30 | **Demo:** stop the model and ask again. "Assistant unavailable." Every other screen still works. | **TODO** |
| 6:30–8:00 | UX takeaways: the bubble, the proposal card, the deadline mark | **TODO** |
| 8:00–9:00 | Software design takeaways: the proposals table as the gate, the frozen contract, the three parallel slices | **TODO** |
| 9:00–10:00 | What is next | **TODO** |

**Before the demo, check:**

1. `cd web && npx tsc --noEmit` and `npx vitest run` both pass.
2. `ollama serve` is running and the model in `AI_MODEL` is pulled.
3. Ask one question **before** class starts. The first call after a restart
   loads the model weights from disk and is slow; the second is not.
4. A Google or Canvas calendar link is connected, with events in the week on
   screen, and at least one open task with a deadline.
