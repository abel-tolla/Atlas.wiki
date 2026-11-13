# Deliverable 02: Storyboarding

The team wrote one storyboard for each user story: 37 stories in six epics. Each storyboard shows what a person does **without Atlas** first, and then **with Atlas**. Each user story sub-issue on GitHub has its storyboard in its description.

The full document with all 37 storyboards is in the repository: [Atlas_Deliverable_02_Storyboards.pdf](https://github.com/abel-tolla/Atlas/blob/main/docs/Atlas_Deliverable_02_Storyboards.pdf).

## How each storyboard reads

- **Persona and goal:** a named person (Maya, Daniel, Priya or Jordan) and the one thing they want.
- **Without Atlas:** the workaround they use today.
- **With Atlas:** a table of steps. Each row says what the user sees, the input and the interface element that captures it, and how the interface changes.
- **Feedback loop:** the cycle of input and visible feedback that makes the flow interactive.
- **Wireframes:** each story has a four-frame picture (without Atlas, then three steps with it). Each epic has one wireframe (W1 to W6) of its key screens.

## Epics and storyboards

| Epic | Issue | Stories | Lead persona | Wireframe |
| --- | --- | --- | --- | --- |
| Login | [#7](https://github.com/abel-tolla/Atlas/issues/7) | 5 | Maya | W1: login page and error state |
| Sync Events | [#9](https://github.com/abel-tolla/Atlas/issues/9) | 8 | Daniel | W2: connected accounts and sync status |
| Connect Microsoft Calendar | [#10](https://github.com/abel-tolla/Atlas/issues/10) | 5 | Daniel | W3: connect flow in three screens |
| **Calendar View (current feature)** | [#11](https://github.com/abel-tolla/Atlas/issues/11) | 6 | Maya | W4: week view with event popover |
| AI Chat | [#24](https://github.com/abel-tolla/Atlas/issues/24) | 7 | Maya | W5: side panel and floating bubble |
| Connect Canvas | [#44](https://github.com/abel-tolla/Atlas/issues/44) | 6 | Maya | W6: connect form and course list |

Rules that every storyboard follows: synced events are read-only copies, the AI only proposes and never changes the calendar, and times are stored in UTC and shown in local time. The wireframes are low-fidelity sketches of layout and labels, not the final visual design.

---

## Consolidated storyboard: Calendar View

Calendar View is the feature of this sprint. Each member drew storyboards for the Calendar View user stories, and the team then agreed on this consolidated storyboard.

Calendar View shows every connected source in one grid, with Day, Week and Month views, source colors and an event detail popover.

![W4: week view, event popover, legend, and the loading, empty and delayed states](images/storyboard-W4.png)

### 4.1 See my week

![Storyboard 4.1](images/storyboard-4-1.png)

**Persona and goal:** Maya wants to know whether she can fit a study session on Thursday without missing a work shift.
**Without Atlas:** She opens Canvas for the Friday assignment, Google Calendar for her Thursday shift, Outlook for the club meeting and Apple Calendar for personal plans, and still can't tell if Thursday has room.

| Step | What the user sees | Input and UI element | Interface change |
| --- | --- | --- | --- |
| 1 | The Today screen | Clicks "Calendar" in the nav bar | The Calendar page opens in Week view |
| 2 | A week grid with events in source colors | Clicks ">" in the date controls | The grid moves to the next week and stays in Week view |
| 3 | A different week | Clicks "Today" in the date controls | The grid jumps back to the current week, with Thursday highlighted |
| 4 | A gap on Thursday afternoon between the shift and the club meeting | Reads the grid | She sees there is room and decides to plan a block there |

**Feedback loop:** the "<", ">" and "Today" controls each redraw the grid right away, so she can scan week by week until she finds free time.

### 4.2 Switch between day, week and month

![Storyboard 4.2](images/storyboard-4-2.png)

**Persona and goal:** Daniel wants to see Wednesday hour by hour, then zoom out to check whether the demo-day week is crowded.
**Without Atlas:** He uses Outlook's day view for meetings, opens Google Calendar for evening plans, and flips through both to compare a month.

| Step | What the user sees | Input and UI element | Interface change |
| --- | --- | --- | --- |
| 1 | Week view with the Wednesday column | Clicks the "Wed" header | Day view opens for Wednesday with hourly detail |
| 2 | One day with all sources combined | Clicks "Month" in the view switcher | The Month grid opens on the same month, keeping his date position |
| 3 | A month grid with busy and light days | Clicks a day in the grid | That day opens in Day view |
| 4 | The selected day in detail | Clicks "Week" in the view switcher | Week view opens around that day |

**Feedback loop:** the view switcher highlights the active view and keeps his date, so he never loses his place.

### 4.3 Tell where an event came from

![Storyboard 4.3](images/storyboard-4-3.png)

**Persona and goal:** Jordan wants to tell a family event on Apple from a work meeting on Outlook, so he can decide which one matters.
**Without Atlas:** He sees a 3 PM block and has to remember which app it came from, then opens each app to check.

| Step | What the user sees | Input and UI element | Interface change |
| --- | --- | --- | --- |
| 1 | Events in different colors, each with a source label | Looks at the grid | He sees an Outlook event and an Apple event at 3 PM |
| 2 | The legend mapping colors to sources | Looks at the legend panel | He confirms which color is which |
| 3 | An event labeled "Apple" | Reads the label | He knows it is the family event without opening Apple Calendar |
| 4 | Both events side by side | Decides which one wins | He knows what to keep and what to move |

**Feedback loop:** every event carries its source as both color and label, so no step needs a trip to another app.

### 4.4 Open an event's details

![Storyboard 4.4](images/storyboard-4-4.png)

**Persona and goal:** Maya wants a lecture's location and her note about it without leaving Atlas.
**Without Atlas:** She sees a lecture block with only a title and opens the Canvas course page to find the room.

| Step | What the user sees | Input and UI element | Interface change |
| --- | --- | --- | --- |
| 1 | The Monday lecture in the week grid | Clicks the event | A popover opens with time, location, source, notes and priority |
| 2 | A note reading "Synced event: edit it in the source app" | Reads the popover | She understands why the event can't be edited here |
| 3 | The popover over the grid | Presses Escape or clicks outside | The popover closes and the grid is unchanged |

**Feedback loop:** the popover opens instantly, and closing it returns her to exactly where she was.

### 4.5 Trust what I'm seeing

![Storyboard 4.5](images/storyboard-4-5.png)

**Persona and goal:** Priya is new to Atlas and wants to know whether an empty or slow calendar means a problem.
**Without Atlas:** A blank grid could mean no events, a slow connection or a failed sync, and she can't tell which.

| Step | What the user sees | Input and UI element | Interface change |
| --- | --- | --- | --- |
| 1 | Grey placeholder blocks | Opens the Calendar page | The placeholders show while events load, then real events replace them |
| 2 | A prompt to connect a calendar (nothing connected yet) | Clicks "Connect a calendar" | She goes to the connection settings |
| 3 | Events plus a "Sync delayed" banner (provider down) | Clicks "Retry" on the banner | Atlas retries, and the banner clears if the sync works |

**Feedback loop:** each state says what is happening and offers the next action, so a blank screen never needs interpreting.

### 4.6 Use it on my phone and keyboard

![Storyboard 4.6](images/storyboard-4-6.png)

**Persona and goal:** Priya wants to check her day on her phone, and a keyboard user wants to navigate without a mouse.
**Without Atlas:** On her phone she sees only her work events in Google Calendar and switches apps for the gym, and a keyboard user can't tell what is focused.

| Step | What the user sees | Input and UI element | Interface change |
| --- | --- | --- | --- |
| 1 | The calendar at phone width, with no sideways scrolling | Opens Calendar on her phone | The grid fits the screen with every source in one view |
| 2 | Date controls sized for touch | Taps ">" | The next week loads in the same layout |
| 3 | An event on the phone | Taps the event | The popover opens, fitted to the screen |
| 4 | A focus ring on the first control (keyboard user) | Presses Tab, then Enter on an event | The popover opens, and Escape closes it |

**Feedback loop:** touch and keyboard produce the same visible responses, and a focus ring always shows where the user is.

---

## Open questions found while storyboarding

Writing the steps exposed eight decisions that the planning pack did not settle.

| Question | Stories affected | Suggested default |
| --- | --- | --- |
| When an event is deleted at the source, does it vanish or get hidden with a reason? | 2.3, 6.4 | Hide it with the reason "removed at source", which matches the keep-not-delete decision |
| Does the first sync run right after connecting, or wait for the daily job? | 2.1, 3.3 | Run it right after connecting, so users see events within five minutes |
| If the same email signs in with Google and Microsoft, is that one account or two? | 1.1, 1.2 | Link them as one account |
| What happens when an organization blocks Microsoft consent? | 3.5 | Show the admin-approval message in W3 and note it as a known limit |
| Which Canvas method is built first, feed link or access token? | 6.1 | Feed link first, since it is simpler to store safely |
| Does Connect Canvas ship before Tasks exists, given story 6.5 needs tasks? | 6.5 | Move 6.5 into the Tasks epic if Canvas ships first |
| Do the epic dependencies follow the Feature List or the blocked-by map? | Login, AI Chat | Follow the blocked-by map, and update the Feature List to match |
| Do chat replies stream in word by word, and does the thread survive a refresh? | 5.3 | Show replies all at once, and accept that the thread resets on refresh until chat history ships |
