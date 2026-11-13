# System Overview

## Product vision

Atlas is a web app that puts every calendar you use (Google, Outlook, Canvas, Apple) on one screen, color-coded by source, and helps you plan the work around those events. You open **Today**, see what is on and what is due, then add tasks and work blocks to your deadlines. Atlas never changes your original calendars.

**Who it is for:** anyone with several calendars. Students are the first users, because Canvas deadlines make the value obvious. Working professionals with meeting-heavy days have the same problem.

## The parts of the system

| Part | What it does |
| --- | --- |
| **Events** | Pulled in from connected calendars. They are read-only copies, so Atlas never edits the source. The user can add a local layer: hide, notes and priority. |
| **Tasks** | Things to prepare for an event, such as an assignment or a demo, with an estimate and a deadline. |
| **Work blocks** | Time reserved on the calendar to work on a task. |
| **Today and inbox** | The home screen: the day's timeline, tasks due, and an inbox that flags clashes and expired connections. The inbox is computed live from the data. |
| **AI assistant** | Answers questions about the user's schedule. It only proposes changes, and the user approves each one in the inbox. Atlas works fully without it. |

Rules that every part follows:

- Synced events are read-only copies.
- The user decides priorities and conflicts. Overlapping events are allowed.
- The AI only proposes and never changes the calendar by itself.
- Times are stored in UTC and shown in local time.

## Architecture (Deliverable 01 sketch)

![Architecture sketch: one Next.js app on Vercel connects the database, calendars, AI and alerts](images/d01-architecture.png)

One Next.js app on Vercel holds the React frontend and the backend API. The backend reads and writes PostgreSQL and pulls events from the calendar APIs. The AI engine and email or SMS alerts come in later releases.

## Architecture now (Sprint 2)

In Sprint 2 the app became a three-layer system. Dependencies point down only.

```mermaid
flowchart TD
  subgraph UI["User interface layer (React)"]
    A[Login and sign-up forms]
    B[Today, Calendar and other pages]
  end
  subgraph APP["Application layer (Next.js)"]
    C[Server actions and API routes]
    D[Auth service]
    E[Sync engine]
  end
  subgraph DATA["Persistence layer"]
    F[Drizzle ORM]
    G[(Neon PostgreSQL)]
  end
  A --> C --> D --> F
  B -.-> C
  C --> E --> F --> G
  E --> H[[Calendar providers: Microsoft, Canvas]]
```

See [Deliverable 04](Deliverable-04-Business-Logic) for the detailed class and sequence diagrams.
