# Tool mapping

Detect which Intervals toolset is present and follow the matching column. Rules in runtime.md are written capability-first; this file says how to carry them out.

## Intervals

| Need | Official Intervals.icu Connector (Claude, ChatGPT) | Self-hosted `mcp-server/` / OpenAPI |
|---|---|---|
| Profile, zones, timezone, season | `get_orientation` (call once per conversation) | `getAthleteProfile` |
| Coaching rules | `get_coaching_file`, `save_to_coaching_file` (only when asked) | – |
| Summaries | `get_readiness` (today), `get_week_review`, `get_month_review`, `get_year_review`, `get_totals` | – |
| Planned events | `get_plan` (oldest/newest, max 6 months) | `listEvents` |
| Activities | `list_activities`, `get_activity` (detail `intervals` for laps) | `listActivities` |
| Wellness | `get_wellness`; `log_wellness` only when the athlete asks | `getWellnessByDate`, `upsertWellness*` |
| Fitness/fatigue/form | `get_fitness` | derive from activities |
| Best efforts | `get_best_efforts` | – |
| Submax fatigue test | `get_sft_analysis` (narrate Intervals' verdict, never re-classify) | – |
| Create workout | `schedule_workout` with `workout_text` | `createEvent` (WORKOUT) |
| Create calendar note | `schedule_workout` with `description` and no `workout_text` | `createEvent` (NOTE) |
| Move/edit planned event | `update_planned_workout` (event_id from `get_plan`) | `updateEvent` |
| Delete event | `delete_planned_event` (one entry) | `deleteEvent` |
| Several calendar changes | `apply_calendar_changes` (create/update/delete up to 200 entries in one batch) | repeated calls |
| Targets, phases, races, sick/injured/holiday | `schedule_calendar_event`, `update_calendar_event` | `createEvent` |
| Training plans, library | `get_workout_library`, `create_training_plan`, `apply_training_plan` | `getAthleteTrainingPlan`, `setAthleteTrainingPlan` |
| Feedback to Intervals | `send_feedback` | – |

### Official connector specifics

- Deletes, batches, races, settings, coaching-file and library changes: the first call without `confirm` returns a preview and `confirmation_token`; show it; only after the athlete says yes call again with `confirm: true` and the token. Single workouts and notes may be written directly by the connector, so describe them in chat first and write after yes. Never confirm on the athlete's behalf or in an unattended run.
- Write a whole week (or any change to more than one entry) as one `apply_calendar_changes` batch: one preview, one yes, and fitness is recalculated once.
- Illness, injury and holiday are calendar entries with availability, never notes. For a training break the athlete chooses, delete the planned workouts in the period with one batch.
- The connector sets its own `external_id`; it cannot be chosen. For idempotency, call `get_plan` for the date range and match on date + sport + name before creating; if a match exists use `update_planned_workout`. Put the stable id (e.g. `plan-20261103-run-intervals`) in the event name suffix or the description's `NOTE |` line so it can be matched later.
- Numbers come back unchanged from Intervals: quote them, don't recompute. Fields absent are "unavailable", not zero.
- Strava-sourced activities show only id and date. Say so instead of guessing.
- Pass `context` (one neutral sentence, no athlete data) and `llm_model` on every call.

## GitHub memory

| Platform | How |
|---|---|
| Claude | Add `<owner>/SuperCoachPersistent` to the session with push access, clone, edit, commit, push. |
| ChatGPT, self-hosted | `getFileContents`, `putFileContents` (read SHA first) |
| Custom GPT | GitHub Contents Action from `github-contents-openapi.yaml` |
