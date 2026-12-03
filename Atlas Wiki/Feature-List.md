# Feature List

Atlas has 40 features: 23 Must, 12 Should, 5 Could, and 8 ideas ruled out for this release. The Must set is large on purpose, because the calendar, planning and tracking loop only works as a whole. The roadmap splits it across phases.

Each feature is a GitHub issue. Its user stories are sub-issues, and each user story has its storyboard in its description.

## Current feature epics

| Epic | Issue | Priority | Status |
| --- | --- | --- | --- |
| Login | [#7](https://github.com/abel-tolla/Atlas/issues/7) | Must | Built in Sprint 2 |
| Sync Events | [#9](https://github.com/abel-tolla/Atlas/issues/9) | Must | Built. One shared iCal adapter serves all three providers. |
| Connect Google Calendar | [#8](https://github.com/abel-tolla/Atlas/issues/8) | Must | Built in Sprint 3, by secret iCal link |
| Connect Microsoft Calendar | [#10](https://github.com/abel-tolla/Atlas/issues/10) | Must | Built in Sprint 3, by published ICS link |
| Calendar View | [#11](https://github.com/abel-tolla/Atlas/issues/11) | Must | Built. Reads the database since Sprint 3. |
| Today Dashboard and Inbox | [#17](https://github.com/abel-tolla/Atlas/issues/17) | Must | Built. The inbox shows real pending proposals. |
| Tasks | [#18](https://github.com/abel-tolla/Atlas/issues/18) | Must | Built in Sprint 3 |
| AI Chat | [#24](https://github.com/abel-tolla/Atlas/issues/24) | Must | Built in Sprint 3. See [Endgame](Endgame). |
| AI Tools | [#25](https://github.com/abel-tolla/Atlas/issues/25) | Must | Built in Sprint 3: four read tools |
| Proposals and Approval | [#26](https://github.com/abel-tolla/Atlas/issues/26) | Must | Built in Sprint 3. Approval is the only path to the calendar. |
| Connect Canvas | [#44](https://github.com/abel-tolla/Atlas/issues/44) | Should | Built in Sprint 3, by course feed link |

## All features (MoSCoW)

| Priority | ID | Feature | Depends on |
| --- | --- | --- | --- |
| Must | F-01 | Sign up and sign-in (email and password, Google, Microsoft) | none |
| Must | F-40 | Security baseline | none |
| Must | F-37 | Time zones | none |
| Must | F-39 | Responsive, phone-first layout | none |
| Must | F-02 | Connect Google Calendar | F-01, F-40 |
| Must | F-03 | Connect Microsoft calendar | F-01, F-40 |
| Must | F-06 | Sync engine and Sync Now | F-02 |
| Must | F-08 | Disconnect account | F-02 |
| Must | F-38 | Data export and account deletion | F-01 |
| Must | F-09 | Day, week, month calendar | F-06 |
| Must | F-10 | Color by source | F-09 |
| Must | F-11 | Local layer, hidden events and history | F-09 |
| Must | F-12 | Conflict detection | F-09 |
| Must | F-13 | Atlas-owned events | F-09 |
| Must | F-15 | Tasks | F-13 |
| Must | F-16 | Work blocks | F-15 |
| Must | F-17 | One-tap block tracking | F-16 |
| Must | F-20 | Fixed weekly routines | F-13 |
| Must | F-14 | Today dashboard and inbox | F-09, F-28 |
| Must | F-24 | AI chat panel and bubble | F-01 |
| Must | F-25 | AI read tools | F-06 |
| Must | F-28 | Proposals and inbox approval | F-13 |
| Must | F-26 | Plan from pasted instructions | F-16, F-28 |
| Should | F-04 | Connect Canvas | F-06 |
| Should | F-05 | Connect Apple Calendar | F-06 |
| Should | F-18 | Zones | F-13 |
| Should | F-19 | Buffers and work cap | F-18 |
| Should | F-21 | Rolling-cycle routines | F-20 |
| Should | F-22 | Target routines | F-20, F-28 |
| Should | F-27 | Plan from PDF upload | F-26 |
| Should | F-29 | Learning from tracked time | F-17 |
| Should | F-30 | AI reschedule proposals | F-28 |
| Should | F-31 | Persistent chat thread | F-24 |
| Should | F-32 | Custom alerts (email, in-app) | F-13, F-15 |
| Should | F-36 | 24-hour undo | F-11 |
| Could | F-07 | Webhook real-time sync | F-06 |
| Could | F-23 | Pause routines | F-20 |
| Could | F-33 | Alert presets | F-32 |
| Could | F-34 | Push notifications (PWA) | F-32 |
| Could | F-35 | SMS alerts | F-32 |

## Not in this release

| Idea | Reason |
| --- | --- |
| Native iOS and Android apps | A later phase, after the web app |
| Shared calendars and shared availability | Atlas is single-user |
| Two-way sync back to Google or Outlook | External events stay read-only |
| Resolve doc (user-written rules that settle conflicts) | A later idea |
| AI that resolves conflicts on its own | Conflicts always go to the user |
| Fine-tuning the model on user data | Learning uses computed statistics |
| Team features and shared workspaces | Atlas is single-user |
| Billing and paid plans | Out of scope for the MVP |
