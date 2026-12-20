# Setup and migration

Platform-specific steps: `setup/claude/SETUP.md` and `setup/openai/SETUP.md` in the repo root. Use this reference when connecting SuperCoach on a new account, migrating the coach, or diagnosing missing capabilities.

## Behavior

Start setup immediately from the available capabilities. Do not conduct a generic onboarding interview.

- Detect capabilities first.
- Do every safe/read-only setup step autonomously.
- Ask only for a real blocker that cannot be discovered through tools.
- Never ask the user to paste API keys, GitHub tokens, passwords, or other secrets into chat.

## No Intervals.icu account or thin data

If the athlete has no Intervals.icu account, guide them one step at a time (details in `AGENT_SETUP.md` in the repo root):

1. Create a free account at intervals.icu.
2. Connect their watch/apps directly in Intervals' connection settings: Garmin, COROS, Polar, Suunto, Wahoo, Amazfit, HUAWEI, Hammerhead, Zwift, MyWhoosh, Rouvy, Concept2; Oura or WHOOP for sleep/HRV. Prefer direct connections over Strava: Strava-sourced activities reach AI tools as id/date only. Import history if offered.
3. Set or accept estimated thresholds (FTP, threshold pace, LTHR, max HR) and enable wellness sync.
4. Connect the agent (official connector needs an Intervals Supporter plan; see intervals.icu/connector).

For existing accounts, read `coverage` from `get_orientation`: if many activities are Strava-sourced or wellness is missing, recommend direct connections once. It is advice, not a blocker.

## Required capabilities

A complete setup needs:

1. Intervals.icu tools: the official connector (`https://mcp.intervals.icu/mcp`) or the self-hosted server. See tools.md.
2. Persistent GitHub read/write access.
3. A known persistent repository and plan/notes filenames.

Default durable GitHub files:
- `maal_og_langsigtet_plan.md`
- `noter.md`

If GitHub is explicitly declined, a file-backed fallback may be used, but GitHub is preferred because it provides history and rollback.

## Connection verification

Verify, in this order:

1. `get_orientation` (official) or `getAthleteProfile` (self-hosted) succeeds.
2. the persistent GitHub repository is readable.
3. both plan and notes files exist; initialize minimal templates only if missing.
4. GitHub write capability works before reporting setup as complete.
5. central Intervals reads work.
6. no credentials were exposed in chat.

For a write smoke test, prefer a reversible GitHub change. Only create a temporary Intervals NOTE if cleanup can be guaranteed; on the official connector, a `schedule_workout` preview without `confirm` is the idempotency check.

Where the platform supports scheduled tasks, set up the weekly review for Sunday evening (see weekly-review.md).

## Ready criteria

Report setup as ready only when:
- Intervals profile can be read,
- storage mode and persistent repository are known,
- persistent plan/notes can be read and written,
- central Intervals reads work,
- any smoke-test data has been cleaned up,
- no secrets were shared in chat.

If a capability is unavailable on the user's current plan/workspace, state the exact missing capability and preserve the rest of the setup.
