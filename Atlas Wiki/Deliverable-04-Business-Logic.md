# Deliverable 04: Business Logic Mini-Sprint

**Team:** Abel Tolla, Athar Ahmad, David Worku, Nader Abouelregal, Kero Shafik\n**Repository:** <https://github.com/abel-tolla/Atlas>\n**Sprint:** 2026-11-04 (Deliverable 03 demo) to 2026-11-13 (post-sprint demo)

This page holds the four Wiki sections that Deliverable 04 asks for: Change log, Technology used, Contributions and Design Decisions, and Software Reuse. All facts come from the code in `web/` and the git history.

---

## Contents

1. [Architecture overview](#architecture-overview)
2. [Change log](#change-log)
3. [Technology used](#technology-used)
4. [Contributions and design decisions](#contributions-and-design-decisions)
5. [Software reuse](#software-reuse)
6. [Demo plan for the GTA meeting](#demo-plan-for-the-gta-meeting)

---

## Architecture overview

Deliverable 03 was a UI-only demo: a Vite and React single-page app with mock data in `web/src/data.ts`. In this sprint the app moved to Next.js, which gives Atlas a server. Atlas now has three layers, and dependencies point down only.

| Layer | Responsibility | Where it lives |
| --- | --- | --- |
| **User interface** | Pages and forms. Shows state and sends user input to the server. Has no rules. | `web/src/app/(auth)/*`, `web/src/app/(app)/*`, `web/src/components/**` |
| **Application (business logic)** | The rules: sign-up, sign-in, verification, password reset, rate limits, sessions, calendar sync, retries, conflicts. | Controllers: `web/src/lib/auth/actions.ts`, `web/src/auth.ts`, `web/src/app/api/**`. Services: `web/src/lib/auth/service.ts` and its helpers, `web/src/server/sync/engine.ts` |
| **Persistence** | Tables, migrations and the database connection. | `web/src/db/schema/*.ts`, `web/drizzle/*.sql`, `web/src/db/index.ts`, Neon PostgreSQL |

```mermaid
flowchart TD
  subgraph UI["User interface layer (React)"]
    LF[LoginForm / SignupForm / ResetForm]
    CV[CalendarPage / CalendarView]
  end
  subgraph APP["Application layer (Next.js)"]
    ACT["Server actions: lib/auth/actions.ts"]
    NA["Auth.js config: auth.ts"]
    SVC["Auth service: lib/auth/service.ts"]
    HLP["password.ts / tokens.ts / sessions.ts / rate-limit.ts"]
    CRON["Route: /api/cron/daily-sync"]
    ENG["Sync engine: server/sync/engine.ts"]
    ADP["ProviderAdapter (interface)"]
  end
  subgraph DATA["Persistence layer"]
    DRZ["Drizzle ORM: db/index.ts, db/schema/*"]
    PG[("Neon PostgreSQL")]
  end
  LF --> ACT --> SVC --> HLP --> DRZ
  ACT --> NA --> SVC
  CRON --> ENG --> ADP
  ENG --> DRZ --> PG
  CV -. "mock store today, API in Part E" .-> APP
```

The Calendar UI still reads from the client-side mock store in `web/src/calendarApi.ts`. Part E of the [Canvas and Microsoft Sync Plan](https://github.com/abel-tolla/Atlas/blob/main/docs/Canvas%20and%20Microsoft%20Sync%20Plan.md) replaces the bodies of `calendarApi.ts` with `fetch` calls to the server. `calendarApi.ts` is the only seam, so no view changes.

---

## Change log

| # | Change | Type | Identified | How the team accommodated it |
| --- | --- | --- | --- | --- |
| 1 | The app moved from a Vite single-page app to **Next.js (App Router)**. | Architecture | 2026-11-12, during sync planning (Sync Plan, Part A). A server layer was needed for business logic and the database. | Moved in place in `web/` (commit `5d7de8a`). Components stayed the same. Components that use state get `'use client'`. The mock `calendarApi.ts` kept working, so we checked the move before any backend code. |
| 2 | **Persistence was added:** Neon PostgreSQL with Drizzle ORM. Before, all data was mock data in the browser. | Architecture | 2026-11-12, same planning session. | Schema and migrations in `web/src/db/schema/` and `web/drizzle/` (commit `224476f`). Each developer gets a Neon branch from `neon.ts`. Secrets come from Vercel with `vercel env pull`. Tests run on PGlite, an in-memory PostgreSQL, so they need no cloud database. |
| 3 | **Requirement F-01 / US-01 changed:** Atlas now has email and password accounts, with sign-up, email verification and password reset. Before, F-01 said Google and Microsoft sign-in only. | Requirements | 2026-11-12, while writing the Login Plan. | PRD, Feature List and User Stories updated (commit `fc56906`). The new work sits inside F-01 and US-01, so no IDs changed. Sign-up and reset storyboards are still missing from Deliverable 02. **TODO:** add them. |
| 4 | **Session design:** every sign-in method uses a JWT cookie that names a row in `auth_sessions`. The original plan was Auth.js database sessions. | Design | During the login build. Auth.js Credentials sign-in does not support database sessions. | `auth.ts` creates the row on sign-in and checks it on every request. Log out deletes the row, so an old cookie stops working at once (issue #210). |
| 5 | **Schema split:** `db/schema.ts` became `db/schema/auth.ts` and `db/schema/calendar.ts`. The login migration was renamed `0001_login.sql`. | Design | 2026-11-12, when the login and database branches met. | Commit `50504d5` merged the two schemas and regenerated the migration snapshot. |
| 6 | **Sync lock:** one sync per account at a time, with `connected_accounts.sync_locked_until`. | Design | During the sync engine build. The daily sync and Sync Now could mark each other's new events as removed. | Migration `0002_sync_lock.sql` (commit `143f41a`). A lock from a crashed run expires after 10 minutes. |
| 7 | **Roadmap:** Canvas sync moved from Phase 5 into this phase. | Requirements | Sync planning. | Recorded under Risks in the Sync Plan. The engine has one adapter per provider, so Canvas adds an adapter and nothing else. |
| 8 | **Calendar data model:** events now have real dates (`start`, `end`, `allDay`) and a local layer (hide, notes, priority). Before, an event was minutes after midnight on one day. | Design | Calendar Implementation Plan, step 0. | `calendarApi.ts`, `time.ts`, `layout.ts`, `conflicts.ts` (commit `bc2b594`). The shape matches the `events` and `event_overrides` tables. |
| 9 | **Canvas connected through the sync engine.** Canvas is the first real provider adapter, before Microsoft. | Design | 2026-11-13, while building Part D of the Sync Plan. There is still no tasks table for story #194. | `server/canvas/*` implements `ProviderAdapter` for both the REST API (access token) and the feed link (commit `6070c7a`). Settings gets a Connections panel, and `POST /api/sync` runs Sync Now with the cooldown on the server. Event ids survive due date changes, so tasks can attach once the Tasks epic adds the table. |

---

## Technology used

| Technology | Use in Atlas |
| --- | --- |
| **TypeScript** | The only language, for the client and the server. `npm run typecheck` checks it. |
| **Next.js 16 (App Router)** | The client-server framework. React Server Components render pages, **server actions** receive form posts, and **route handlers** serve `/api/*`. `proxy.ts` is the first auth check. |
| **React 19** | The UI layer. `useActionState` connects forms to server actions. `useSyncExternalStore` connects the calendar views to the data store. |
| **Auth.js (next-auth v5)** | Google, Microsoft Entra ID and email/password sign-in. |
| **Drizzle ORM + drizzle-kit** | The table definitions, typed queries and SQL migrations. |
| **Neon (serverless PostgreSQL)** | The production database, with one branch for each developer. |
| **PGlite** | In-memory PostgreSQL for the tests. |
| **Vitest** | Unit and integration tests (`npm test`). |
| **Resend** | Sends verification and password-reset emails. |
| **Vercel** | Hosting, environment variables and **Vercel Cron**, which calls the daily sync. |
| **date-fns**, **lucide-react** | Date math for the calendar, and icons. |
| **Git + GitHub** | Version control, issues and the Wiki. |

**Design patterns**

1. **Layered architecture.** UI, application and persistence, as shown in the overview. The UI never imports `db/`.
2. **Controller / service split.** `actions.ts` reads the form and decides where the browser goes. `service.ts` holds the rules. The route `/api/cron/daily-sync` checks the secret and calls `syncAllAccounts()`.
3. **Dependency injection.** `service.ts` takes `Deps { db, send, now }` and the engine takes `SyncDeps { adapters, now, retry, encryptionKey }`. Tests pass PGlite, a fake mailer, a fixed clock and a fake provider.
4. **Adapter.** `ProviderAdapter` is the contract between the engine and each calendar provider. `server/canvas/adapter.ts` implements it for Canvas, and `fakeProvider.ts` implements it for tests. Microsoft comes next.
5. **Facade.** `calendarApi.ts` is the one entry point for calendar data, so the mock can change to the real API with no change to the views.
6. **Observer.** `calendarApi.subscribe()` with `useSyncExternalStore` reloads the views after each change.
7. **Retry with backoff.** `withRetry()` in `server/sync/retry.ts` retries 5xx, timeouts and 429 answers.
8. **Guard / interceptor.** `proxy.ts` sends a visitor with no session cookie to `/login`. `requireUser()` does the real check on the server.

---

## Contributions and design decisions

### Work distribution

The team wrote the code together, in shared sessions. Abel Tolla and Athar Ahmad committed the result from their machines, so the "Committed by" column shows the git author. The "Written by" column shows who wrote each piece, with the % of each member.

| Piece | Committed by | Written by (%) | Design documents | Source code | Reviewed and approved by |
| --- | --- | --- | --- | --- | --- |
| Login: sign-up, sign-in, email verification, password reset, sessions, rate limits, route protection | Abel Tolla (`fc56906`, `50504d5`) | Abel | [Login Plan](https://github.com/abel-tolla/Atlas/blob/main/docs/Login%20Plan.md), diagrams A1 to A4 | `web/src/lib/auth/*`, `web/src/auth.ts`, `web/src/proxy.ts`, `web/src/components/auth/*`, `web/src/app/(auth)/*`, `web/src/db/schema/auth.ts` |Athar |
| Next.js migration | Athar Ahmad (`5d7de8a`) | Athar | [Sync Plan](https://github.com/abel-tolla/Atlas/blob/main/docs/Canvas%20and%20Microsoft%20Sync%20Plan.md), Part A | `web/src/app/**`, `web/next.config.ts`, `web/src/components/AppShell.tsx` | Abel |
| Database: Neon, Drizzle schema, migrations, token encryption | Athar Ahmad (`224476f`), Abel Tolla (schema merge in `50504d5`) | Kero | Sync Plan, Part A; diagram B1 | `web/src/db/**`, `web/drizzle/*`, `web/neon.ts`, `web/src/server/secrets.ts` | Nader|
| Sync engine and daily cron | Athar Ahmad (`143f41a`) | Nader | Sync Plan, Part B; diagrams B2, B3 | `web/src/server/sync/*`, `web/src/app/api/cron/daily-sync/route.ts`, `web/vercel.json` | Kero |
| Connect Canvas: adapter, connections API, Sync Now route, Connections panel | Athar Ahmad (`6070c7a`) | **TODO** | Sync Plan, Part D | `web/src/server/canvas/*`, `web/src/server/connections.ts`, `web/src/app/api/connect/canvas/route.ts`, `web/src/app/api/connections/**`, `web/src/app/api/sync/route.ts`, `web/src/components/settings/ConnectionsPanel.tsx` | **TODO** |
| Calendar view: day, week, month, event form, conflicts | Athar Ahmad (`bc2b594`) | David| [Calendar Implementation Plan](https://github.com/abel-tolla/Atlas/blob/main/docs/Calendar%20Implementation%20Plan.md), diagram B4 | `web/src/components/calendar/*`, `web/src/calendarApi.ts`, `web/src/conflicts.ts`, `web/src/layout.ts`, `web/src/time.ts` | Abel |

### Design principles applied

- **Single Responsibility.** Each file in `lib/auth/` has one reason to change. `password.ts` hashes and checks strength. `tokens.ts` makes and uses email tokens. `sessions.ts` manages session rows. `rate-limit.ts` counts attempts. `service.ts` combines them into the rules.
- **Separation of Concerns.** The forms in `components/auth/` only show state. Every rule runs on the server. For example, `LoginForm` calls `logIn()` and shows the error code it gets back. Calendar overlap rules are plain functions in `conflicts.ts`, not in the view.
- **Dependency Inversion.** The sync engine depends on the `ProviderAdapter` interface, not on Microsoft or Canvas code. The auth service gets its database and mailer through `Deps`, so tests use PGlite and a fake mailer.
- **Misplaced logic we found.** `calendarApi.ts` runs on the client and holds rules: merging overrides, flagging new conflicts and resolving conflicts. This was correct for a UI-only demo. Part E of the Sync Plan moves these rules to the server, behind API routes.

---

### Login feature

#### A1. Conceptual class diagram (problem level)

Sources: US-01 in [User Stories](https://github.com/abel-tolla/Atlas/blob/main/docs/User%20Stories.md), F-01 in the [Feature List](Feature-List), and the login storyboards from Deliverable 02.

```mermaid
classDiagram
  class User {
    name
    email
    password
    timeZone
  }
  class LinkedAccount {
    provider
  }
  class Session {
    expiry
    device
  }
  class EmailLink {
    purpose
    expiry
  }
  class AttemptLimit {
    count
    window
  }
  User "1" --> "0..*" LinkedAccount : signs in with
  User "1" --> "0..*" Session : has
  User "1" --> "0..*" EmailLink : receives
  User "1" ..> "0..*" AttemptLimit : is limited by
```

#### A2. Detailed class diagram (solution level, three layers)

```mermaid
classDiagram
  direction TB
  class LoginForm {
    <<UI>>
    -state: FormState
    +render(from, initialError)
  }
  class SignupForm {
    <<UI>>
    -state: FormState
    +render(from)
  }
  class AuthActions {
    <<controller actions.ts>>
    +logIn(state, form) Promise~FormState~
    +signUp(state, form) Promise~FormState~
    +verifyEmail(form) Promise~void~
    +requestPasswordReset(state, form) Promise~FormState~
    +resetPassword(state, form) Promise~FormState~
    +logOut() Promise~void~
  }
  class AuthConfig {
    <<controller auth.ts>>
    +signIn(provider, data)
    +signOut()
    +auth() Session
    -jwt(token, user)
  }
  class AuthService {
    <<service service.ts>>
    +signUpUser(deps, input) Promise~Result~
    +checkCredentials(deps, input) Promise~CredentialsResult~
    +verifyEmailToken(deps, token) Promise~User~
    +requestPasswordReset(deps, input) Promise~void~
    +resetPassword(deps, input) Promise~Result~
    +dropUnverifiedClaim(db, email) Promise~boolean~
  }
  class Deps {
    +db: Db
    +send: Mailer
    +now: Date
  }
  class Password {
    <<password.ts>>
    +hashPassword(p) Promise~string~
    +verifyPassword(p, stored) Promise~boolean~
    +checkPassword(p, email) PasswordProblem
  }
  class Tokens {
    <<tokens.ts>>
    +createEmailToken(db, userId, purpose, now) Promise~string~
    +consumeEmailToken(db, token, purpose, now) Promise~string~
  }
  class Sessions {
    <<sessions.ts>>
    +createSession(db, userId, meta) Promise~string~
    +checkSession(db, id) Promise~boolean~
    +deleteSession(db, id)
    +deleteUserSessions(db, userId)
  }
  class RateLimit {
    <<rate-limit.ts>>
    +allow(db, checks, now) Promise~boolean~
    +hit(db, name, id, now) Promise~boolean~
  }
  class users {
    <<Table>>
    +id: text
    +name: text
    +email: text
    +emailVerified: timestamp
    +passwordHash: text
    +timeZone: text
  }
  class auth_sessions {
    <<Table>>
    +id: text
    +userId: text
    +expiresAt: timestamp
  }
  class email_tokens {
    <<Table>>
    +tokenHash: text
    +purpose: text
    +expiresAt: timestamp
    +usedAt: timestamp
  }
  class rate_limits {
    <<Table>>
    +key: text
    +count: integer
    +expiresAt: timestamp
  }
  LoginForm ..> AuthActions : calls logIn
  SignupForm ..> AuthActions : calls signUp
  AuthActions ..> AuthConfig : signIn / signOut
  AuthActions ..> AuthService
  AuthConfig ..> AuthService : checkCredentials
  AuthConfig ..> Sessions
  AuthService --> Deps
  AuthService ..> Password
  AuthService ..> Tokens
  AuthService ..> RateLimit
  AuthService ..> Sessions
  AuthService ..> users
  Tokens ..> email_tokens
  Sessions ..> auth_sessions
  RateLimit ..> rate_limits
```

#### A3. Sequence diagram: log in with email and password

```mermaid
sequenceDiagram
  actor U as User
  participant F as LoginForm (UI)
  participant A as actions.logIn (controller)
  participant N as auth.ts (Auth.js)
  participant S as service.checkCredentials
  participant R as rate-limit.allow
  participant P as password.verifyPassword
  participant SS as sessions.createSession
  participant DB as Neon (users, rate_limits, auth_sessions)

  U->>F: enter email and password, press Log in
  F->>A: logIn(state, formData)
  A->>N: signIn("credentials", {email, password})
  N->>S: checkCredentials({db}, {email, password, ip})
  S->>R: allow(db, [login, loginIp])
  R->>DB: upsert counters
  alt over the limit
    S-->>N: {status: "limited"}
    N-->>A: TooManyAttempts
    A-->>F: {error: "too_many_attempts"}
  else within the limit
    S->>DB: select user by lower(email)
    S->>P: verifyPassword(password, hash or dummy hash)
    alt wrong password or no user
      S-->>N: {status: "invalid"}
      N-->>A: error
      A-->>F: {error, email}
    else email not verified
      S-->>N: {status: "unverified"}
      A-->>F: {error: "email_not_verified"} and a Resend button
    else ok
      S-->>N: {status: "ok", user}
      N->>SS: createSession(db, user.id, meta)
      SS->>DB: insert auth_sessions row
      N-->>A: signed JWT cookie
      A-->>U: redirect to the page in "from"
    end
  end
```

#### A4. Sequence diagram: sign up and verify the email

```mermaid
sequenceDiagram
  actor U as User
  participant F as SignupForm (UI)
  participant A as actions.signUp
  participant S as service.signUpUser
  participant T as tokens
  participant M as Resend (mailer)
  participant DB as Neon
  participant V as actions.verifyEmail
  participant N as auth.ts (verify-email provider)

  U->>F: name, email, password, press Sign up
  F->>A: signUp(state, formData)
  A->>S: signUpUser({db, send}, input)
  S->>S: validate email, name, password strength
  S->>DB: rate-limit check (signup, signupIp)
  S->>S: hashPassword (before the lookup, so timing is equal)
  S->>DB: find user by email
  alt new email
    S->>DB: insert users row
    S->>T: createEmailToken(userId, "verify")
    T->>DB: insert email_tokens (hash only)
    S->>M: verificationMail(link)
  else email already verified
    S->>M: duplicateSignupMail (screen shows the same result)
  end
  S-->>A: {ok: true}
  A-->>U: set pending-email cookie, redirect to /verify-email
  U->>V: open link from email
  V->>N: signIn("verify-email", {token})
  N->>S: verifyEmailToken({db}, token)
  S->>T: consumeEmailToken(token, "verify")
  T->>DB: mark token used
  S->>DB: set users.emailVerified = now
  N->>DB: insert auth_sessions row
  V-->>U: redirect into the app, signed in
```

---

### Database, calendar sync and calendar view

#### B1. Conceptual class diagram (problem level)

Sources: F-06 (sync engine) and the Calendar epics #11 to #14 in the [Feature List](Feature-List), and the calendar storyboards.

```mermaid
classDiagram
  class User
  class ConnectedAccount {
    provider
    status
  }
  class SourceCalendar {
    name
    color
    visible
  }
  class Event {
    title
    start
    end
    allDay
    kind
  }
  class LocalChanges {
    notes
    priority
    hidden
    overlapFriendly
  }
  class HistoryEntry {
    kind
    summary
  }
  class Conflict
  class SyncRun {
    trigger
    status
    counts
  }
  User "1" --> "0..*" ConnectedAccount : connects
  ConnectedAccount "1" --> "0..*" SourceCalendar : has
  SourceCalendar "1" --> "0..*" Event : holds
  User "1" --> "0..*" Event : owns Atlas events
  Event "1" --> "0..1" LocalChanges : has
  Event "1" --> "0..*" HistoryEntry : logs
  Event "2" --> "0..*" Conflict : overlaps in
  ConnectedAccount "1" --> "0..*" SyncRun : records
```

#### B2. Detailed class diagram: sync engine (solution level, three layers)

```mermaid
classDiagram
  direction TB
  class DailySyncRoute {
    <<controller api/cron/daily-sync>>
    +maxDuration: 300
    +GET(request) Response
    -authorized(request, secret) boolean
  }
  class SyncEngine {
    <<service engine.ts>>
    +WINDOW_DAYS_BACK: 60
    +WINDOW_DAYS_AHEAD: 180
    +MANUAL_COOLDOWN_MS: 60000
    +syncAccount(db, accountId, trigger, deps) Promise~SyncResult~
    +syncAllAccounts(db, deps) Promise~SyncResult[]~
    +syncNow(db, userId, deps) Promise~SyncResult[]~
    +syncWindow(now) SyncWindow
    -claimLock(db, id, now)
    -freshCredentials(db, account, adapter, now, deps)
    -saveCalendars(db, account, remote)
    -saveEvents(db, account, calendar, events, runId, window, now, counts)
  }
  class SyncDeps {
    +adapters: AdapterMap
    +now() Date
    +retry: RetryOptions
    +encryptionKey: string
  }
  class ProviderAdapter {
    <<interface>>
    +listCalendars(credentials) Promise~RemoteCalendar[]~
    +fetchEvents(credentials, calendar, window) Promise~RemoteEvent[]~
    +refresh(credentials) Promise~RefreshedTokens~
  }
  class FakeProvider {
    <<test adapter>>
  }
  class Retry {
    <<retry.ts>>
    +withRetry(work, options) Promise~T~
  }
  class Secrets {
    <<secrets.ts>>
    +seal(plain, options) string
    +open(value, options) string
  }
  class CooldownError {
    +retryAfterSeconds: number
  }
  class ReauthRequiredError
  class ProviderUnavailableError {
    +retryAfterMs: number
  }
  class connected_accounts {
    <<Table>>
    +id: uuid
    +userId: text
    +provider: provider
    +status: account_status
    +accessTokenEnc: text
    +refreshTokenEnc: text
    +lastSyncedAt: timestamp
    +lastManualSyncAt: timestamp
    +syncLockedUntil: timestamp
  }
  class source_calendars {
    <<Table>>
    +id: uuid
    +accountId: uuid
    +externalId: text
    +visible: boolean
  }
  class events {
    <<Table>>
    +id: uuid
    +sourceCalendarId: uuid
    +externalId: text
    +title: text
    +startsAt: timestamp
    +endsAt: timestamp
    +deletedAt: timestamp
    +lastSeenRunId: uuid
  }
  class sync_runs {
    <<Table>>
    +id: uuid
    +accountId: uuid
    +trigger: sync_trigger
    +status: sync_status
    +counts: jsonb
  }
  DailySyncRoute ..> SyncEngine : syncAllAccounts
  SyncEngine --> SyncDeps
  SyncDeps o-- ProviderAdapter
  FakeProvider ..|> ProviderAdapter
  SyncEngine ..> Retry
  SyncEngine ..> Secrets
  SyncEngine ..> CooldownError : throws
  ProviderAdapter ..> ReauthRequiredError : throws
  ProviderAdapter ..> ProviderUnavailableError : throws
  SyncEngine ..> connected_accounts
  SyncEngine ..> source_calendars
  SyncEngine ..> events
  SyncEngine ..> sync_runs
  connected_accounts "1" --> "0..*" source_calendars
  source_calendars "1" --> "0..*" events
  connected_accounts "1" --> "0..*" sync_runs
```

#### B3. Sequence diagram: daily background sync

```mermaid
sequenceDiagram
  participant C as Vercel Cron
  participant R as GET /api/cron/daily-sync
  participant E as engine.syncAllAccounts
  participant A as engine.syncAccount
  participant AD as ProviderAdapter
  participant DB as Neon

  C->>R: GET with "Authorization: Bearer CRON_SECRET"
  R->>R: timingSafeEqual(secret)
  alt bad or missing secret
    R-->>C: 401 (or 503 if not configured)
  else authorized
    R->>E: syncAllAccounts(db, {adapters})
    E->>DB: select accounts where status != needs_reconnect
    loop each account, one at a time
      E->>A: syncAccount(db, id, "daily", deps)
      A->>DB: claimLock (set sync_locked_until)
      alt already locked
        A-->>E: {outcome: "skipped"}
      else lock claimed
        A->>DB: insert sync_runs (running)
        A->>A: freshCredentials (open() tokens, refresh if near expiry)
        A->>AD: withRetry(listCalendars)
        A->>DB: upsert source_calendars
        loop each visible calendar
          A->>AD: withRetry(fetchEvents(window))
          A->>DB: upsert events, set deletedAt on missing ones
        end
        alt success
          A->>DB: sync_runs = succeeded, account = active
        else ReauthRequiredError or ProviderUnavailableError
          A->>DB: sync_runs = failed, account status and safe message
        end
        A->>DB: clear sync_locked_until
        A-->>E: SyncResult
      end
    end
    E-->>R: SyncResult[]
    R-->>C: counts only (accounts, succeeded, failed, needsReconnect, skipped)
  end
```

#### B4. Sequence diagram: open the calendar and see conflicts

This is the current flow. The data comes from the client-side store in `calendarApi.ts`. Part E replaces the store with `fetch` calls to the server, and the rest of the flow stays the same.

```mermaid
sequenceDiagram
  actor U as User
  participant P as CalendarPage (UI)
  participant H as useEvents hook
  participant API as calendarApi (facade)
  participant CF as conflicts.findConflicts
  participant L as layout.layoutDay
  participant V as TimeGrid / MonthGrid (UI)

  U->>P: open /calendar (week view)
  P->>H: useEvents(range)
  H->>API: subscribe(listener)
  H->>API: getEvents(range)
  API->>API: queryEvents and mergeOverride (notes, priority, hidden)
  API->>CF: findConflicts(events, acknowledged)
  CF-->>API: Map of event id to clashing ids
  API-->>H: EventsResult {events, status}
  H-->>P: events, loading = false
  P->>L: layoutDay(events of each day)
  L-->>P: columns and "+N more" groups
  P->>V: render events with conflict markers
  U->>V: drag an event to a new time
  V->>API: moveEvent(id, start, end)
  API->>API: commit() then notify listeners
  API-->>H: version changed
  H->>API: getEvents(range)
```

---

### TODO: Diagrams for Kirollos Shafik, David and Nader

The rubric asks each member for at least four diagrams of the code they wrote: a conceptual class diagram, a detailed class diagram, and two sequence diagrams. Another member must verify and approve them in the repo. Use the same format as A1 to A4.

---

## Software reuse

| Reused element | Original author | Where we use it | Link |
| --- | --- | --- | --- |
| Auth.js (`next-auth` v5) and `@auth/drizzle-adapter`: OAuth flow, Credentials provider, JWT cookies | Auth.js contributors | `web/src/auth.ts`, `web/src/app/api/auth/[...nextauth]/route.ts` | https://authjs.dev |
| Drizzle ORM and drizzle-kit: table definitions, queries, migrations | Drizzle Team | `web/src/db/**`, `web/drizzle/*` | https://orm.drizzle.team |
| Next.js App Router: server actions, route handlers, proxy | Vercel | `web/src/app/**`, `web/src/proxy.ts` | https://nextjs.org/docs |
| Neon branching script | Neon | `web/neon.ts` | https://neon.com/docs |
| PGlite: PostgreSQL in memory for tests | ElectricSQL | `web/src/test/db.ts`, `web/src/db/testing.ts` | https://pglite.dev |
| Resend SDK: sends emails | Resend | `web/src/lib/auth/email.ts` | https://resend.com/docs |
| Vercel Cron: calls the daily sync | Vercel | `web/vercel.json` | https://vercel.com/docs/cron-jobs |
| date-fns: week and month date math | date-fns contributors | `web/src/time.ts`, calendar views | https://date-fns.org |
| lucide-react: icons | Lucide contributors | UI components | https://lucide.dev |
| Alata font (`@fontsource/alata`) | Spyrosoft / Fontsource | `web/src/app/layout.tsx` | https://fontsource.org/fonts/alata |
| **TODO:** tutorials, Stack Overflow posts or AI coding assistants the team used | | | |

We did not copy classes or methods from other projects. All reuse is through the packages above, as listed in `web/package.json`.

**Was reuse beneficial?** Yes, for the most part.

- **Auth.js** saved us from writing the OAuth flows for Google and Microsoft, which are security-sensitive. One limit cost us time: its Credentials sign-in does not support database sessions. We added our own `auth_sessions` table so that log out ends the session on the server (change log #4).
- **Drizzle** gives typed queries, so a wrong column name fails at compile time. It also writes the SQL migrations from the schema.
- **PGlite** lets every test run against real PostgreSQL in memory. The tests need no cloud database and no network.
- **Next.js** gave us the server layer without a separate backend project. The move from Vite took one commit because the React components did not change.
- **Cost of reuse:** some packages are new or in beta (`next-auth` 5.0.0-beta). We pinned exact versions of `next-auth`, `@auth/drizzle-adapter` and `resend` so an update can't break sign-in by surprise.

---

## Demo plan for the GTA meeting

25 minutes, Friday 2026-11-13.

| Time | Topic | Who |
| --- | --- | --- |
| 0–3 min | Requirements: the "must have" features and change log #3 (F-01) | **TODO** |
| 3–10 min | Live demo: sign up, verify the email, log in, log out, protected pages | Abel Tolla |
| 10–16 min | Live demo: calendar views, conflicts, event form. Show the sync engine tests (`npm test`) | Athar Ahmad |
| 16–21 min | Design documentation: the three layers and diagrams A1 to B4 | **TODO** |
| 21–25 min | Technologies, issues we faced, what is not done yet | **TODO** |

**"Must have" status**

| Feature | Status |
| --- | --- |
| F-01 Sign in (Google, Microsoft, email and password) | Done. All three layers. |
| F-06 Sync engine | Engine, lock, retries and daily cron done and tested with a fake provider. The Canvas adapter, Sync Now (`POST /api/sync`) and the Connections panel are done. The Microsoft adapter is not done. |
| Calendar view (epic #11) and conflicts (epic #13) | Done in the UI, on the client-side store. Not yet connected to the database (Part E). |

**Issues we faced**

- Auth.js Credentials sign-in does not support database sessions (change log #4).
- The login branch and the database branch each had a schema. We merged them into `db/schema/` (change log #5).
- The daily sync and Sync Now could run at the same time on one account (change log #6).
- Real Google and Microsoft sign-in can't run in automated tests, because the providers block robots. Tests use email and password, with a fake mailer.
