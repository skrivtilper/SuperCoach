# SuperCoach på Claude

Agent-protokol for at sætte SuperCoach op i **Claude** (claude.ai web/desktop/mobil). Læs først [`../../AGENT_SETUP.md`](../../AGENT_SETUP.md) for de fælles regler (ingen secrets i chatten, start med det samme, én blocker ad gangen).

## Byggeklodser

| Funktion | Claude-løsning |
|---|---|
| Coach-instruks | Skill: [`skills/supercoach/`](../../skills/supercoach/) (samme `SKILL.md`-format som OpenAI) |
| Træningsdata | Officiel **Intervals.icu Connector** (remote MCP, OAuth) – `https://mcp.intervals.icu/mcp` |
| Langtidshukommelse | Privat GitHub-repo `SuperCoachPersistent` via Claudes GitHub-adgang (clone → ret → commit → push) |
| Ugentlig evaluering | Scheduled task søndag aften, se [`weekly-review-task.md`](weekly-review-task.md) |

Den selvhostede [`mcp-server/`](../../mcp-server/) er **ikke nødvendig** på Claude.

## Setup-flow (agenten udfører)

### 1. Intervals.icu Connector

Detektér: findes der værktøjer fra Intervals-connectoren (`get_orientation`, `get_plan`, `list_activities`, …)?

- **Ja:** kald `get_orientation`. Lykkes det, er Intervals verificeret.
- **Brugeren har ingen Intervals-konto:** følg onboarding-trinene i [`AGENT_SETUP.md`](../../AGENT_SETUP.md#brugeren-mangler-intervalsicu) – opret konto og forbind ur/fitness-apps direkte (ikke via Strava) – før connectoren tilføjes.
- **Nej:** bed brugeren tilføje en custom connector i Claude:
  - Navn: `Intervals.icu Connector`
  - URL: `https://mcp.intervals.icu/mcp`
  - Log ind på intervals.icu og godkend (Calendar *Read* + *Update* er skriverettigheden).
  - Vælg "Always allow" for læseværktøjerne, så scheduled tasks ikke går i stå på godkendelser.
- Connectoren kræver Intervals **Supporter** (se intervals.icu/connector). Fejler `get_status`/`get_orientation` på det, så navngiv det som blocker.

Tjek derefter datakilderne via `coverage` i `get_orientation` (se [`AGENT_SETUP.md`](../../AGENT_SETUP.md#brugeren-har-intervalsicu--tjek-datakilder)) og anbefal direkte forbindelser, hvis Strava fylder meget eller wellness mangler.

Kendte forhold ved den officielle connector:
- Strava-importerede aktiviteter vises kun med dato/id (Stravas vilkår).
- Læser op til 12 måneder tilbage, 6 måneder pr. kald.
- Sletninger, batch-ændringer (`apply_calendar_changes`), løb, indstillinger, coaching-fil og bibliotek kræver preview + brugerens "ja". Enkelte træninger og noter kan skrives direkte, så beskriv dem i chatten først.
- Den kan slette planlagte events, lave mange kalenderændringer i én batch, logge wellness, sætte sygdom/ferie, ugemål og faser, og bygge træningsplaner. Se tool-mapping i [`skills/supercoach/references/tools.md`](../../skills/supercoach/references/tools.md).
- Efter en connector-opdatering skal brugeren genforbinde for at få nye værktøjer.

### 2. GitHub-hukommelse

1. Tilføj brugerens private repo `<owner>/SuperCoachPersistent` til sessionen med **push**-adgang.
2. Fejler det med manglende adgang, er blockeren: brugeren skal installere Claude GitHub App på sin konto/repo (eller genforbinde GitHub i Claudes indstillinger). Bed kun om netop det.
3. Findes repoet ikke: bed brugeren oprette det som **privat** (agenten kan normalt ikke oprette repoer), og initialisér derefter fra [`templates/`](../../templates/).
4. Læs `maal_og_langsigtet_plan.md` og `noter.md`. Initialisér kun manglende filer.
5. Skrivetest: commit en reversibel ændring (fx en `.supercoach-smoketest`-fil, som slettes i næste commit) – rør aldrig semantisk plan/note-indhold for testens skyld.

Fravælger brugeren GitHub eksplicit: brug fil-mode (`supercoach_memory.md`) gemt i et Claude-projekt eller som fil på brugerens computer, og forklar begrænsningerne én gang.

### 3. Installér skill

Skill-mappen [`skills/supercoach/`](../../skills/supercoach/) kan bruges direkte. Agenten kan foreslå skillen til brugeren (skill-forslag i chatten), eller brugeren kan zippe mappen og uploade den under Skills. `agents/openai.yaml` ignoreres af Claude.

### 4. Scheduled task: ugentlig evaluering

Opret en tilbagevendende scheduled task **søndag aften** i brugerens tidszone med prompten fra [`weekly-review-task.md`](weekly-review-task.md). Kør den én gang manuelt som test.

Vigtigt: Scheduled tasks kører uden en bruger til stede. Da Intervals-connectoren kun skriver efter et "ja", skal opgaven **foreslå** næste uges pas, ikke lægge dem i kalenderen. Brugeren bekræfter i en efterfølgende chat. GitHub-noter må gerne opdateres automatisk.

### 5. Smoke test

1. `get_orientation` + ét yderligere read (`get_plan` eller `get_wellness`).
2. GitHub read + reversibel write (se trin 2).
3. Idempotens: `schedule_workout` **uden** `confirm` (kun preview – skriver intet). `delete_planned_event` uden `confirm` kan også bruges som preview-test.
4. Ingen secrets i chatten.

### 6. Slutstatus

> Klar. Intervals-connectoren virker, hukommelsen ligger i GitHub (`SuperCoachPersistent`), skillen er installeret, og ugeevalueringen kører søndag aften. Bed mig bare planlægge eller evaluere din træning.
