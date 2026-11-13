# Implementation Summary

One sentence for each source file in the MVP. Configuration, generated code and test files are left out. All paths are in the [`web/`](https://github.com/abel-tolla/Atlas/tree/main/web) folder.

## Sprint 1 (Deliverable 03): the Today screen

Built with Vite, React, TypeScript and CSS. Commit [`c6b6771`](https://github.com/abel-tolla/Atlas/commit/c6b6771).

| File | What it does |
| --- | --- |
| `index.html` | The page shell, with a script that sets the theme before the first paint. |
| `src/main.tsx` | Mounts the React app into the page. |
| `src/App.tsx` | Holds the current view and switches between Today and the placeholder pages. |
| `src/data.ts` | Mock events, tasks, inbox items and accounts, shaped like the planned database tables. |
| `src/useTheme.ts` | Reads, toggles and saves the light or dark theme. |
| `src/styles.css` | All styles, with color tokens for the light and dark themes and the source colors. |
| `src/components/AtlasLogo.tsx` | The Atlas logo as inline SVG, so its colors follow the theme. |
| `src/components/Sidebar.tsx` | Navigation, the calendar legend and the user profile. |
| `src/components/Header.tsx` | Page title and date, the "Synced" time, the theme toggle and Sync Now. |
| `src/components/Composer.tsx` | The "Ask Atlas" input with suggestion chips. |
| `src/components/Inbox.tsx` | The inbox cards: AI proposal, conflict, "How did it go?" and connection expired. |
| `src/components/Timeline.tsx` | Today's hourly timeline with the "now" line and side-by-side overlapping events. |
| `src/components/TasksDue.tsx` | The Tasks due checklist. |
| `src/components/Placeholder.tsx` | The "coming soon" page for Calendar, Schedule, Tasks, Routines and Settings. |

## Sprint 2 (Deliverable 04): business logic and persistence

Built with Next.js, React, TypeScript, Auth.js, Drizzle ORM and Neon PostgreSQL.

### User interface layer

| File | What it does |
| --- | --- |
| `src/app/layout.tsx` | The root layout: fonts, global styles and the theme script. |
| `src/app/globals.css` | All styles (moved from `styles.css`). |
| `src/app/(app)/layout.tsx` | The signed-in layout. It checks the session on the server and wraps pages in the app shell. |
| `src/app/(app)/page.tsx` | The Today page. |
| `src/app/(app)/calendar/page.tsx` | The Calendar page. |
| `src/app/(app)/settings/page.tsx` | The Settings page with the connections panel. |
| `src/app/(app)/schedule/page.tsx`, `tasks/page.tsx`, `routines/page.tsx` | Placeholder pages. |
| `src/app/(auth)/layout.tsx` | The layout for the sign-in pages. |
| `src/app/(auth)/login/page.tsx`, `signup/page.tsx`, `forgot-password/page.tsx`, `reset-password/page.tsx`, `verify-email/page.tsx` | The sign-in, sign-up, password reset and email verification pages. |
| `src/components/AppShell.tsx` | The sidebar and header around every signed-in page. |
| `src/components/TodayView.tsx` | The Today screen (composer, inbox, timeline, tasks due). |
| `src/components/auth/*.tsx` | The forms and buttons for sign-in, sign-up, password reset and resending the verification email. |
| `src/components/calendar/CalendarPage.tsx` | The Calendar page state: view, date range and the open dialog. |
| `src/components/calendar/CalendarView.tsx` | Chooses the day, week or month grid and handles loading, empty and delayed states. |
| `src/components/calendar/CalendarToolbar.tsx` | The Today, previous and next controls and the Day, Week, Month switcher. |
| `src/components/calendar/TimeGrid.tsx` | The day and week grid, with drag to move. |
| `src/components/calendar/MonthGrid.tsx` | The month grid with "+N more" badges. |
| `src/components/calendar/EventDetails.tsx` | The event popover: time, location, source, notes, priority and hide. |
| `src/components/calendar/EventForm.tsx` | The form to create and edit Atlas events. |
| `src/components/calendar/ConflictDialog.tsx` | The dialog to resolve two overlapping events. |
| `src/components/calendar/Dialog.tsx`, `Popover.tsx`, `parts.tsx` | Shared dialog, popover and small display parts. |
| `src/components/settings/ConnectionsPanel.tsx` | Connect Canvas, list connections, pick courses and run Sync Now. |
| `src/useEvents.ts` | A React hook that loads the events of a date range and reloads them after a change. |

### Application layer (business logic)

| File | What it does |
| --- | --- |
| `src/proxy.ts` | Sends visitors with no session cookie to the login page. |
| `src/auth.ts` | The Auth.js setup: Google, Microsoft and email/password sign-in, and server-side sessions. |
| `src/app/api/auth/[...nextauth]/route.ts` | The Auth.js route handler. |
| `src/lib/auth/actions.ts` | Server actions behind the sign-in forms. They read the form, call the service and redirect. |
| `src/lib/auth/service.ts` | The sign-in rules: sign-up, credential check, email verification and password reset. |
| `src/lib/auth/password.ts` | Hashes passwords and checks their strength. |
| `src/lib/auth/common-passwords.ts` | The list of common passwords that sign-up refuses. |
| `src/lib/auth/tokens.ts` | Makes and uses one-time email tokens. |
| `src/lib/auth/sessions.ts` | Creates, checks and deletes session rows. |
| `src/lib/auth/rate-limit.ts` | Counts attempts and blocks too many. |
| `src/lib/auth/email.ts` | Writes and sends the verification and reset emails. |
| `src/lib/auth/messages.ts` | Turns error codes into messages for the user. |
| `src/lib/auth/current-user.ts`, `require-user.ts` | Get the signed-in user, or refuse the request. |
| `src/lib/auth/rules.ts` | Shared password length rules. |
| `src/server/sync/engine.ts` | The sync engine: one account at a time, with a lock, retries, removals and the Sync Now cooldown. |
| `src/server/sync/types.ts` | The contract between the engine and each provider adapter. |
| `src/server/sync/adapters.ts` | The list of provider adapters (Canvas now, Microsoft next). |
| `src/server/sync/retry.ts` | Retries a provider call with backoff. |
| `src/server/sync/fakeProvider.ts` | A fake provider for the engine tests. |
| `src/server/canvas/adapter.ts` | The Canvas adapter for the sync engine. |
| `src/server/canvas/api.ts` | Reads courses and assignments from the Canvas REST API. |
| `src/server/canvas/feed.ts` | Reads the Canvas calendar feed link. |
| `src/server/canvas/http.ts` | A safe HTTPS client for Canvas, with timeouts and limits. |
| `src/server/canvas/connect.ts` | Checks a Canvas token or feed link and saves the connection. |
| `src/server/canvas/fixtures.ts` | Sample Canvas data for the tests. |
| `src/server/connections.ts` | Lists a user's connections and shows or hides their calendars. |
| `src/server/secrets.ts` | Encrypts and decrypts stored tokens. |
| `src/app/api/connect/canvas/route.ts` | `POST`: connects a Canvas account. |
| `src/app/api/connections/route.ts` | `GET`: lists the user's connections. |
| `src/app/api/connections/[id]/calendars/[calendarId]/route.ts` | Shows or hides one calendar or course. |
| `src/app/api/sync/route.ts` | `POST`: Sync Now, with the 60-second cooldown on the server. |
| `src/app/api/cron/daily-sync/route.ts` | The daily sync that Vercel Cron calls. |
| `src/app/api/health/route.ts` | Reports whether the database answers and the schema is migrated, with counts and timings only. |
| `src/calendarApi.ts` | The calendar data layer: events, local changes and conflicts. It still runs on mock data in the browser. |
| `src/conflicts.ts` | Finds overlapping events. |
| `src/layout.ts` | Places events in columns on the day and week grid. |
| `src/time.ts` | Date helpers for days, weeks and months. |
| `src/useTheme.ts` | Reads, toggles and saves the theme. |

### Persistence layer

| File | What it does |
| --- | --- |
| `src/db/index.ts` | Opens the database connection. |
| `src/db/schema/auth.ts` | Tables for users, linked accounts, sessions, email tokens and rate limits. |
| `src/db/schema/calendar.ts` | Tables for connected accounts, calendars, events, local changes, history, conflicts and sync runs. |
| `src/db/schema/index.ts`, `types.ts` | Exports the schema and the database type. |
| `src/db/testing.ts`, `src/test/db.ts` | An in-memory PostgreSQL database for the tests. |
| `drizzle/*.sql` | The SQL migrations that create the tables. |
