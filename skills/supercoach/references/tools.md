# Tool mapping

Detect which Intervals toolset is present and follow the matching column. Rules in runtime.md are written capability-first; this file says how to carry them out.

## Intervals

| Need | Official Intervals.icu Connector (Claude, ChatGPT) | Self-hosted `mcp-server/` / OpenAPI |
|---|---|---|
| Profile, zones, timezone, season | `get_orientation` (call once per conversation) | `getAthleteProfile` |
| Planned events | `get_plan` (oldest/newest, max 6 months) | `listEvents` |
| Activities | `list_activities`, `get_activity` (detail `intervals` for laps) | `listActivities` |
| Wellness | `get_wellness` (read only) | `getWellnessByDate`, `upsertWellness*` |
| Fitness/fatigue/form | `get_fitness` | derive from activities |
| Best efforts | `get_best_efforts` | – |
| Submax fatigue test | `get_sft_analysis` (narrate Intervals' verdict, never re-classify) | – |
| Create workout | `schedule_workout` with `workout_text` | `createEvent` (WORKOUT) |
| Create calendar note | `schedule_workout` with `description` and no `workout_text` | `createEvent` (NOTE) |
| Move/edit planned event | `update_planned_workout` (event_id from `get_plan`) | `updateEvent` |
| Delete event | **not possible** – tell the athlete to delete it in Intervals | `deleteEvent` |
| Training-plan association | not available | `getAthleteTrainingPlan`, `setAthleteTrainingPlan` |
| Feedback to Intervals | `send_feedback` | – |

### Official connector specifics

- Every write: first call without `confirm` returns a preview and `confirmation_token`; show it; only after the athlete says yes call again with `confirm: true` and the token. One event per call. Batch a week as consecutive previews the athlete approves together.
- No `external_id`. For idempotency, call `get_plan` for the date range and match on date + sport + name before creating; if a match exists use `update_planned_workout`. Put the stable id (e.g. `plan-20261103-run-intervals`) in the event name suffix or the description's `NOTE |` line so it can be matched later.
- Numbers come back unchanged from Intervals: quote them, don't recompute. Fields absent are "unavailable", not zero.
- Strava-sourced activities show only id and date. Say so instead of guessing.
- Pass `context` (one neutral sentence, no athlete data) and `llm_model` on every call.

## GitHub memory

| Platform | How |
|---|---|
| Claude | Add `<owner>/SuperCoachPersistent` to the session with push access, clone, edit, commit, push. |
| ChatGPT, self-hosted | `getFileContents`, `putFileContents` (read SHA first) |
| Custom GPT | GitHub Contents Action from `github-contents-openapi.yaml` |
