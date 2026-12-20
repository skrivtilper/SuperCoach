# Weekly review

Runs Sunday evening (scheduled task) or whenever the athlete asks how the week went. The week is Monday–Sunday ending today.

## 1. Collect

- Orientation (zones, season).
- Week summary (`get_week_review` on the official connector).
- Planned events for the week and the next 7 days.
- Activities for the week; `get_activity` for key sessions when detail matters.
- Wellness for 14 days (baseline + this week).
- Fitness/form for 42 days, weekly granularity for trend.
- Submax tests in the week, if any.
- GitHub: plan, notes, last week's review (`reviews/YYYY-Www.md`).

## 2. Evaluate

- Planned vs done: completed, missed, changed, unplanned sessions. Name the sessions behind any load change.
- Load and form trend vs the active phase in the plan.
- Recovery signals per runtime.md (sleep, resting HR vs 14-day baseline, HRV, fatigue, weight).
- Athlete comments on activities.

## 3. Propose next week

- Follow the active week template and phase, adjusted by the signals.
- Each session: day, sport, name, duration/target, workout text in Intervals syntax.
- State expected total time.
- Respect fixed commitments and hard/easy spacing from notes.

## 4. Persist

- Write `reviews/YYYY-Www.md` (ISO week) in SuperCoachPersistent: summary, key numbers (quoted from Intervals), signals, decision, proposed week.
- Update `noter.md` or the plan only for durable changes, per runtime.md.
- Commit with message `review: YYYY-Www`.

## 5. Calendar

- Attended conversation: write the proposed week as one batch (`apply_calendar_changes` on the official connector): show the preview and confirm after the athlete says yes.
- Unattended scheduled run: do **not** write to the calendar. End with: "Svar 'læg ugen ind' for at få forslaget i kalenderen."

## 6. Report

Short message in the athlete's language: what was evaluated, three key numbers, one recommendation, next week's proposal.
