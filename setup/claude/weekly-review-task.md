# Scheduled task: ugentlig evaluering (Claude)

**Navn:** SuperCoach weekly review
**Tidspunkt:** søndag aften i brugerens tidszone (standard ca. kl. 18:30–19:00, Europe/Copenhagen)
**Kræver:** Intervals.icu Connector + push-adgang til `<owner>/SuperCoachPersistent`

## Prompt (indsættes som opgavens besked)

```text
Kør SuperCoach-ugeevalueringen. Brug supercoach-skillen og følg skills/supercoach/references/weekly-review.md.

1. Kald get_orientation. Hent derefter for ugen mandag–søndag der slutter i dag:
   planlagte events (get_plan), aktiviteter (list_activities), wellness (get_wellness, 14 dage)
   og fitness/form (get_fitness, 42 dage). Kig efter submax-tests med get_sft_analysis.
2. Clone <owner>/SuperCoachPersistent og læs maal_og_langsigtet_plan.md og noter.md.
3. Sammenlign plan mod udført, vurdér belastning og restitution efter runtime-reglerne.
4. Skriv evalueringen og et konkret forslag til næste uge (mandag–søndag) med pas i
   Intervals workout-syntaks.
5. Gem en ugeevaluering i reviews/YYYY-Www.md i SuperCoachPersistent. Opdatér kun
   noter.md/planen, hvis noget varigt har ændret sig. Commit og push.
6. Læg IKKE pas i Intervals-kalenderen – connectoren kræver brugerens ja. Afslut i stedet med
   "Svar 'læg ugen ind' for at få forslaget i kalenderen."
7. Send resultatet til brugeren som en kort besked (dansk): hvad blev evalueret,
   tre nøgletal, én anbefaling, og forslaget til næste uge.
```

Erstat `<owner>` med brugerens GitHub-brugernavn ved oprettelse.
