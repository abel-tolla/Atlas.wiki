# Deliverable 03: First Sprint

## Sprint 1 MVP: the Today screen

The Sprint 1 MVP implements the **Today screen**, the dashboard users see first ([Today Dashboard and Inbox #17](https://github.com/abel-tolla/Atlas/issues/17)). It follows the storyboard layout and ships in light and dark themes. The other sidebar destinations (Calendar, Schedule, Tasks, Routines, Settings) are placeholder pages. Business logic and database persistence were planned for Sprint 2, so all data on the screen is mock data.

To run it, see the README in the repository. The Sprint 1 code is at commit [`c6b6771`](https://github.com/abel-tolla/Atlas/commit/c6b6771).

### Screen layout

| Region | Contents |
| --- | --- |
| Sidebar | Atlas logo, navigation (Today, Calendar, Schedule, Tasks, Routines, Settings), a color-coded calendar legend (Google, Outlook, Canvas, Apple, Atlas), and the user profile with a plan label |
| Header | Page title and date, "Synced" timestamp, dark mode toggle and a Sync Now button |
| Main column | AI composer ("Ask Atlas about your day...") with three suggestion chips, followed by the Inbox |
| Right column | Today's timeline with an "Open calendar" link, and a Tasks due card |

### Components

- **AI composer:** a text input with a send button and suggestion chips, such as "What should I work on now?" and "Can I finish this before Friday?"
- **Inbox:** a header with a count badge and four card types:
  - **AI proposal:** the suggested work blocks with their times, plus Approve, Modify and Dismiss.
  - **Conflict:** names the two overlapping items, with Keep study block, Keep shift and Both are fine. Atlas does not pick a winner. The user does.
  - **How did it go?:** one-tap block tracking with Faster, About right and Longer, and links for Partial, Skipped and Exact minutes.
  - **Connection expired:** says that cached events still show, and offers a Reconnect button.
- **Timeline:** an hourly grid from 8 AM to 9 PM with event cards, a red "now" line and side-by-side placement for overlapping events.
- **Event card:** a source-colored accent bar plus a text source label, so color is never the only signal. A "!" badge marks conflicting events. A dashed outline marks a block that still needs to be checked off.
- **Tasks due:** a checklist with the estimate, due date, an "Important" flag and a source tag (Canvas or Atlas).

### Interactions

- The theme toggle switches between light and dark.
- "Open calendar" and the sidebar items go to their pages.
- Approve, Modify and Dismiss, the conflict choices and the one-tap tracking buttons update the inbox.

### Data

All content comes from local mock objects shaped like the planned database tables (events, tasks, work blocks, proposals, connected accounts). Components take data through props, so Sprint 2 can replace the mocks with API calls without a change to the layout.

### Design decisions

- **Review before commit.** AI suggestions appear only as inbox proposals and never change the calendar until approved.
- **The user decides conflicts.** The screen flags overlaps and offers choices, with no automatic resolution.
- **Color plus text.** Every event shows its source name next to its color.
- **Graceful degradation.** The expired-connection card shows that cached events stay visible, and the rest of the screen works without the AI composer.
- **Single home screen.** Timeline, tasks, inbox and the AI entry point sit on one screen, with the full calendar one click away.

## Challenges

| Challenge | What we did |
| --- | --- |
| **Choice of framework.** The plan said Next.js with Tailwind CSS and shadcn/ui. A server was not needed for a UI-only sprint, and the setup took time away from the screen. | We built Sprint 1 with Vite, React, TypeScript and plain CSS. In Sprint 2 we moved the same components to Next.js when we needed a server (see [Deliverable 04](Deliverable-04-Business-Logic), change log #1). |
| **No backend yet.** The Today screen needs events, tasks and proposals, but sync and the database were not built. | We wrote mock data in `data.ts`, shaped like the planned tables, so only the data layer changes later. |
| **Theme flash.** The page showed the light theme for a moment before the dark theme loaded. | A small script in `index.html` sets the theme before the first paint. |
| **Overlapping events on the timeline.** Two events at the same time covered each other. | The timeline puts overlapping events side by side in two lanes. |
| **Naming.** The code said "Outlook", but the issues and the PRD said "Microsoft". | We use "Microsoft" for the provider and "Outlook" as the label users see. |
| **Canvas access.** Many schools need admin approval for Canvas developer keys. | The first version connects with a feed link or a personal access token. |
| **Microsoft consent.** Some organizations block users from approving new apps. | Storyboard 3.5 shows a plain admin-approval message. We note it as a known limit. |
| **Open questions from storyboarding.** Eight decisions were not settled, such as one account or two for the same email. | We wrote a suggested default for each (see [Deliverable 02](Deliverable-02-Storyboarding#open-questions-found-while-storyboarding)). |

## Not done in Sprint 1

Calendar, Schedule, Tasks, Routines and Settings pages (placeholders), real calendar sync, authentication, the AI model connection, notifications and database storage.

## Next sprint

Sprint 2 adds the business logic and the database: sign-in ([Login #7](https://github.com/abel-tolla/Atlas/issues/7)), the sync engine ([Sync Events #9](https://github.com/abel-tolla/Atlas/issues/9)) and the calendar ([Calendar View #11](https://github.com/abel-tolla/Atlas/issues/11)).

The source files are listed in the [Implementation Summary](Implementation-Summary).
