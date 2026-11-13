# Deliverable 01: Requirements

The [System Overview](System-Overview) holds the product vision and the architecture sketch. The [Use Case Diagram](Use-Case-Diagram) page holds the use case diagram and the description of each use case.

## Rationale for building the system

**Problem.** Classes, shifts, meetings and deadlines live in separate calendars (Canvas, Google, Outlook, Apple). No app shows the whole day, so people check four apps each morning, miss deadlines buried in Canvas and double-book themselves. None of these apps helps turn a deadline into planned work.

**Motivation.** Our team lives this problem, and so do working professionals with meeting-heavy days. Students are the first users we aim at, because Canvas deadlines make the value obvious.

**Solution.** Atlas shows all calendars in one view, then lets users attach tasks to events and reserve work blocks on free time. Synced events stay read-only, so the original calendars are never touched.

**Alternatives.** Motion, Reclaim, Sunsama, Akiflow and Google Calendar (from third-party review pages). Motion and Reclaim automate scheduling but center on Google and Outlook. Sunsama and Akiflow need manual planning and have no free plan. Google Calendar has no view across providers. None of the pages we found describe Canvas support. Atlas adds Canvas, leaves priority and conflicts to the user, and works fully without AI.

### How user stories shaped the rationale

| Feature | Before (assumption) | After (what the story showed) | Value |
| --- | --- | --- | --- |
| Calendar View | Users want a nicer calendar | Users want one place that shows where each event came from | Fewer apps to check, no double-booking |
| Today Dashboard and Inbox | A calendar alone is enough | Users need to know what needs them now | The next action is clear in seconds |
| Tasks and Work Blocks | Users plan in their heads | Deadlines stay unplanned until time is reserved | Deadlines become scheduled work |
| Connect Canvas | Users can re-type deadlines | Re-typing is the step they skip | Deadlines appear without effort |

## Methodology used

**Why agile.** Our requirements keep changing, so a fixed plan would be out of date by the next meeting. Against the four Agile values:

- **Individuals and interactions:** each member owns a slice end to end, and we meet every sprint.
- **Working software:** every sprint ends in a demo a user can click.
- **Customer collaboration:** students are our first users, and the GTA reviews our repository.
- **Responding to change:** the plan can be cut at any phase, and features can move between sprints.

**Why these methods.** FDD gives us features as the unit of work, because users judge Atlas by what they can do. XP gives us user stories that refine each feature into testable pieces, plus testing habits for rules like conflict detection. Scrum runs the work in 2-week sprints with a backlog, a demo and a retrospective.

## Requirements engineering: addressing user needs

| Rank | Feature | Description | Value and rationale |
| --- | --- | --- | --- |
| 1 | Calendar View | Target user: anyone with several calendars. The user switches between day, week and month and clicks an event for details. The system loads the visible range, colors each event by source and labels the source. | One place to see everything and spot clashes. Every other feature builds on it. |
| 2 | Tasks and Work Blocks | Target user: anyone with deadlines. The user adds a task with an estimate and deadline, attaches it to an event, then places a work block on free time. The system tracks minutes planned and warns when a block lands on a busy slot. | Turns a deadline into scheduled work. This is where Atlas goes beyond viewing. |
| 3 | Today Dashboard and Inbox | Target user: all users. The user lands on Today and sees the day's timeline, tasks due and work blocks. The system builds the inbox live from overlapping events and expired connections. | The next action is clear in seconds. A grid alone does not answer what needs the user now. |
| 4 | Connect Canvas | Target user: students. The user pastes a Canvas token or calendar feed, and assignments appear as dated events. The system updates an existing assignment when its due date changes instead of duplicating it. | Student deadlines live in Canvas, and no competitor we found supports it. |

**Prioritization:** Must before Should, then by what blocks other features, then by value to users. Canvas is a Should, so it ranks last and moves first if a sprint slips.
**Estimation:** we assume 10 hours per person per week.

### Rationale for the highest-priority feature: Calendar View

**Before.** Maya has a part-time job and a full course load. She sees an essay due Friday in Canvas, a shift on Thursday 4 to 9 PM in Google Calendar and a club meeting Thursday at 7 PM in Outlook. She never sees them side by side, so she agrees to the meeting and double-books herself.

**After.** Maya opens Atlas, and the week view shows all three in their source colors. Thursday evening shows the shift and the meeting overlapping. She tells the club she can only stay an hour and plans essay time around the shift.

**Value.** She avoids a double-booking and sees her whole week in one place.

### User stories (one for each member)

| Member | User story |
| --- | --- |
| Athar Ahmad | As a student with a job, I want one week view of my class and work events, so that I stop double-booking myself. |
| Abel Tolla | As a user with a work and a personal account, I want my calendars to appear after I connect them once, so that I do not re-enter events. |
| David Worku | As a student, I want each event colored and labeled by source, so that I can tell a class from a shift at a glance. |
| Nader Abouelregal | As a user, I want to click an event to see its time, location and source, so that I do not open another app. |
| Kero Shafik | As a user, I want to switch between day, week and month and jump to today, so that I can zoom in or out on my schedule. |

### Dependencies

- Calendar View needs sign-in, a connected Google calendar and the sync engine.
- Tasks and Work Blocks need Calendar View and Atlas-owned events. Tasks come before work blocks.
- Today Dashboard and Inbox need Calendar View and Tasks and Work Blocks. The inbox leaves out AI proposals and unmarked blocks for now.
- Connect Canvas needs the sync engine.
- Connect Canvas is specific to students. The other three features serve every user.

## MVP project management

A **feature** is what a user can accomplish, so it starts and ends with the user ("see all my calendars in one week view"). A **functionality** is a piece developers build to make that possible ("events range query API"). Each user story is delivered by several functionalities.

The plan uses the five Calendar View stories above and three more:

- As Maya, I want to add an essay task and reserve a work block, so that the deadline becomes scheduled time.
- As Jordan, I want Today to show my day and flag clashes, so that I know what needs me first.
- As Maya, I want my Canvas assignments to appear with due dates, so that I do not re-type them.

**MVP:** a signed-in user sees events from two sources (Google and Canvas) in one week view with source colors, creates a task, places a work block on free time, and sees Today with its inbox.

### Plan, allocation and estimates

Each 2-week sprint gives about 100 hours (5 people, 10 hours a week). Hours include testing.

| Step | Functionality | Owner | Sprint |
| --- | --- | --- | --- |
| 1 | Repo, CI, deploy, database, sign-in | Athar | 1 |
| 2 | Connect Google Calendar | Abel | 1 |
| 3 | Sync engine with Sync Now cooldown | Nader | 1 |
| 4 | Events range query API | Abel | 1 |
| 5 | Calendar grid, source colors, popover | David | 1 |
| 6 | Canvas connect (token or feed) | Abel | 1 |
| 7 | Canvas import and connect screens | Kero | 1 |
| 8 | Atlas events and tasks API | Athar | 2 |
| 9 | Work blocks API | Nader | 2 |
| 10 | Task screens | Kero | 2 |
| 11 | Work block scheduling screen, busy-time warning | David | 2 |
| 12 | Today timeline | Nader | 2 |
| 13 | Tasks due and work blocks panel | David | 2 |
| 14 | Live inbox, phone layout | Abel | 2 |
