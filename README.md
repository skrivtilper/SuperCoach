# 🧠 Pers supercoach

Personlig løbe- og cykelcoach med Intervals.icu som datakilde og et privat GitHub-repo som langtidshukommelse.

## Vælg platform

| Platform | Start her |
|---|---|
| **Claude** (claude.ai, desktop, mobil) | [`setup/claude/SETUP.md`](setup/claude/SETUP.md) |
| **ChatGPT / OpenAI** (connector, plugin eller Custom GPT) | [`setup/openai/SETUP.md`](setup/openai/SETUP.md) |
| Anden agent | [`agent-manifest.yaml`](agent-manifest.yaml) → [`AGENT_SETUP.md`](AGENT_SETUP.md) |

> 🤖 **LLM/agent:** Læs [`agent-manifest.yaml`](agent-manifest.yaml) → [`AGENT_SETUP.md`](AGENT_SETUP.md) → den platformsfil, der matcher dig → [`skills/supercoach/SKILL.md`](skills/supercoach/SKILL.md).

## Den ønskede brugeroplevelse

Brugeren skal kunne give en agent dette repo og skrive:

```text
Her er repoet, sæt det op for mig.
```

Agenten skal derefter **starte setup med det samme**, capability-detecte først, udføre alle sikre trin selv og kun spørge brugeren, når der er en reel blocker.

Ingen generelle setup-interviews. Ingen API-nøgler eller tokens i chatten.

Hvis brugeren mangler Intervals.icu eller GitHub, guider agenten trin for trin gennem oprettelse og sikker forbindelse. Hvis brugeren **specifikt ikke ønsker GitHub**, bruges den dokumenterede filbaserede fallback.

---

## Arkitektur

**Intervals.icu** er sandhed for profil, aktiviteter, planlagte workouts/noter, wellness og fitness/form.

**GitHub-mode (anbefalet)** bruger et privat persistent-repo `SuperCoachPersistent` til:
- `maal_og_langsigtet_plan.md`
- `noter.md`
- `reviews/YYYY-Www.md` (ugeevalueringer)

**Fil-mode (fallback)** bruger `supercoach_memory.md`. Den er mindre robust: persistence afhænger af platformen, Git-historik/rollback mangler normalt, og backup er mere manuel.

**Coach-logikken** ligger i én skill, [`skills/supercoach/`](skills/supercoach/), som bruges på både Claude og OpenAI.

---

## Intervals-adgang: to muligheder

| | Officiel Intervals.icu Connector | Selvhostet [`mcp-server/`](mcp-server/) |
|---|---|---|
| URL | `https://mcp.intervals.icu/mcp` | din egen deployment |
| Auth | Intervals' egen OAuth | API-nøgle + GitHub-token server-side |
| Platforme | Claude, ChatGPT (kræver Intervals Supporter) | ChatGPT-plugin |
| Skrivning | Kalender, sletning, batch-ændringer, wellness, sæson, bibliotek og coaching-fil; sletninger og batches kræver preview + "ja" | Fuld API inkl. sletning og `external_id` |
| Anbefalet | **Ja** | Når fuld API eller GitHub-via-server er nødvendigt |

Tool-mapping mellem de to: [`skills/supercoach/references/tools.md`](skills/supercoach/references/tools.md).

---

## Filer

| Fil/mappe | Formål |
|---|---|
| [`agent-manifest.yaml`](agent-manifest.yaml) | Maskinlæsbar kontrakt: platforme, entrypoints, storage, success criteria |
| [`AGENT_SETUP.md`](AGENT_SETUP.md) | Fælles bootstrap-regler, beslutningstræ, smoke test |
| [`setup/claude/`](setup/claude/) | Claude-setup + scheduled task til ugeevaluering |
| [`setup/openai/`](setup/openai/) | ChatGPT-setup: connector, plugin/MCP, Custom GPT |
| [`skills/supercoach/`](skills/supercoach/) | Coach-skill (runtime, setup, tools, ugeevaluering) |
| [`Instruks.md`](Instruks.md) | Runtime-instruks til Custom GPT (legacy) |
| [`mcp-server/`](mcp-server/), [`plugin.json`](plugin.json), [`mcp.json`](mcp.json) | Selvhostet OpenAI-plugin |
| `openAPI intervals_icu.yaml`, `github-contents-openapi.yaml` | OpenAPI-specs til Custom GPT Actions |
| [`templates/`](templates/) | Startskabeloner til plan og memory-fil |
| [`archive/`](archive/) | Historiske filer |

Root-filer med gamle navne kan være redirects og må ikke behandles som live brugerdata.

---

## Smoke test og "klar"

Et setup afsluttes med en smoke test, der verificerer Intervals-read, persistent storage read/write, idempotens (eller en rapporteret begrænsning), at ingen secrets er delt, og at ingen testdata efterlades. Detaljer i [`AGENT_SETUP.md`](AGENT_SETUP.md) og platformsfilerne.

Agenten må melde "klar til brug", når Intervals kan læses, storage-mode er kendt og kan læses/skrives, plan/noter findes, smoke testen er bestået eller en konkret begrænsning er rapporteret, og ingen secrets er delt.
