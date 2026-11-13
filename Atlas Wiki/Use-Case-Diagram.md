# Use Case Diagram

## Use Case Diagram (Deliverable 01)

Three actors (User, Google Calendar, Canvas) and ten use cases. Connect Google and Connect Canvas specialize Connect a calendar (**generalization**). Both **include** Sync events. Warn about busy time **extends** Schedule a work block.

![Use case diagram: 3 actors, 10 use cases](images/d01-use-case.png)

| Use case | Actor | Description |
| --- | --- | --- |
| Sign in | User | Sign in with Google or Microsoft |
| Connect a calendar | User | Abstract goal: link an outside calendar |
| Connect Google | User, Google Calendar | Grant read-only access and pick sub-calendars |
| Connect Canvas | User, Canvas | Link Canvas by token or feed |
| Sync events | Google Calendar, Canvas | Import events without duplicates, daily and on demand |
| View calendar | User | See day, week or month, colored by source |
| View Today and inbox | User | See the day's timeline, tasks, blocks and inbox |
| Create a task | User | Add a task with estimate, deadline and event |
| Schedule a work block | User | Reserve free time for tasks |
| Warn about busy time | User | Flag a slot that overlaps another event. The user decides. |

## Revised Use Case Diagram Sprint 1

Storyboarding (Deliverable 02) and the Sprint 1 planning changed the diagram. The revised diagram has five actors and fifteen use cases.

```mermaid
flowchart LR
  U((User))
  GC((Google Calendar))
  MS((Microsoft Calendar))
  CV((Canvas))
  AI((AI model))

  subgraph Atlas["Atlas (Sprint 1 and Sprint 2)"]
    SI([Sign in])
    SG([Sign in with Google])
    SM([Sign in with Microsoft])
    CC([Connect a calendar])
    CGo([Connect Google])
    CMs([Connect Microsoft])
    CCa([Connect Canvas])
    SY([Sync events])
    SN([Sync Now])
    VC([View calendar])
    VT([View Today and inbox])
    RC([Resolve a conflict])
    AA([Ask the assistant])
    AP([Approve an AI proposal])
    CT([Create a task])
  end

  U --- SI
  U --- CC
  U --- VC
  U --- VT
  U --- AA
  U --- CT
  SG -. generalizes .-> SI
  SM -. generalizes .-> SI
  CGo -. generalizes .-> CC
  CMs -. generalizes .-> CC
  CCa -. generalizes .-> CC
  CGo -. include .-> SY
  CMs -. include .-> SY
  CCa -. include .-> SY
  SN -. extends .-> SY
  RC -. extends .-> VT
  AP -. extends .-> VT
  SY --- GC
  SY --- MS
  SY --- CV
  AA --- AI
```

### What changed and why

| Change | Reason | Related feature |
| --- | --- | --- |
| **Sign in** is now an abstract use case with two children: Sign in with Google and Sign in with Microsoft. | The Login storyboards (1.1 and 1.2) showed two different flows. Login became its own epic. | [Login #7](https://github.com/abel-tolla/Atlas/issues/7) |
| **Connect Microsoft** and the **Microsoft Calendar** actor are new. | Daniel's storyboards (3.1 to 3.5) showed that work meetings live in Outlook. Connecting a calendar is separate from signing in. | [Connect Microsoft Calendar #10](https://github.com/abel-tolla/Atlas/issues/10) |
| **Sync Now** extends Sync events. | Storyboard 2.6: the user can start a sync by hand, with a 60-second cooldown. | [Sync Events #9](https://github.com/abel-tolla/Atlas/issues/9) |
| **Resolve a conflict** extends View Today and inbox. | The Sprint 1 Today screen shows conflict cards with Keep study block, Keep shift and Both are fine. The user decides. | [Today Dashboard and Inbox #17](https://github.com/abel-tolla/Atlas/issues/17) |
| **Ask the assistant** and the **AI model** actor are new. | The AI Chat storyboards (5.1 to 5.7) put the assistant on every screen. | [AI Chat #24](https://github.com/abel-tolla/Atlas/issues/24) |
| **Approve an AI proposal** extends View Today and inbox. | AI suggestions appear only as inbox proposals, and the user approves them. | [Proposals and Approval #26](https://github.com/abel-tolla/Atlas/issues/26) |
| **Schedule a work block** and **Warn about busy time** are out of the diagram for now. | They move to a later sprint. The Sprint 1 MVP is the Today screen and Sprint 2 is login, sync and the calendar. | [Work Blocks #19](https://github.com/abel-tolla/Atlas/issues/19) |
