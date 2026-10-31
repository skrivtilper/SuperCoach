# SuperCoach på ChatGPT / OpenAI

Agent-protokol for at sætte SuperCoach op i **ChatGPT**. Læs først [`../../AGENT_SETUP.md`](../../AGENT_SETUP.md) for de fælles regler.

**Har brugeren ingen Intervals.icu-konto**, start med onboarding i [`AGENT_SETUP.md`](../../AGENT_SETUP.md#brugeren-mangler-intervalsicu): opret konto og forbind ur/fitness-apps direkte (ikke via Strava). For eksisterende konti: tjek datakilder som beskrevet samme sted.

Der er tre veje. Vælg den første, platformen understøtter.

## A. Officiel Intervals-connector + skill (anbefalet)

Intervals.icu' officielle connector er testet med ChatGPT (beta, kræver Intervals Supporter).

1. Tilføj remote MCP-connectoren `https://mcp.intervals.icu/mcp` i ChatGPT, log ind på intervals.icu og godkend.
2. Brug skillen [`skills/supercoach/`](../../skills/supercoach/) – `agents/openai.yaml` beskriver visningsnavn og standardprompt.
3. GitHub-hukommelse: brug ChatGPTs GitHub-forbindelse, hvis den kan skrive til `SuperCoachPersistent`; ellers den selvhostede server i vej B udelukkende til GitHub.
4. Tool-navne og begrænsninger (preview + ja før skrivning, ingen sletning, ingen `external_id`): [`skills/supercoach/references/tools.md`](../../skills/supercoach/references/tools.md).

## B. Selvhostet plugin/MCP-server

Den oprindelige single-user server i [`mcp-server/`](../../mcp-server/) dækker både Intervals (API-nøgle) og GitHub (token) server-side. Deployment, secrets og smoke test: [`PLUGIN_SETUP.md`](PLUGIN_SETUP.md). Manifester: [`plugin.json`](../../plugin.json), [`mcp.json`](../../mcp.json).

Fordel: fuld API (slet events, `external_id`, wellness-skrivning, training plan). Ulempe: du drifter selv en server med secrets.

## C. Custom GPT med Actions (legacy)

1. Instruktion: hele [`Instruks.md`](../../Instruks.md).
2. Action 1: [`openAPI intervals_icu.yaml`](../../openAPI%20intervals_icu.yaml) (brug Raw-URL fra dit eget repo/fork).
3. Action 2: [`github-contents-openapi.yaml`](../../github-contents-openapi.yaml) med en token med *Contents: Read and write* til `SuperCoachPersistent`.
4. Fil-mode i stedet for GitHub: upload [`templates/supercoach_memory.md`](../../templates/supercoach_memory.md) som knowledge.
5. Kør setup-flow og smoke test fra [`AGENT_SETUP.md`](../../AGENT_SETUP.md).

## Smoke test og "klar"

Som i [`AGENT_SETUP.md`](../../AGENT_SETUP.md). På vej A kan idempotens kun testes som preview (connectoren kan ikke slette); rapportér det som kendt begrænsning.
