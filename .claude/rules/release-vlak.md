---
paths: [".github/workflows/**"]
---
# Release train
- 🚂 **Release train:** nasazení jsou okna ((nenastaveno), Europe/Prague); kapitán sloučení běží podle `(nenastaveno)`. Hotfix kdykoli ručně ((nenastaveno)) — jen při rozbité produkci nebo kvůli bezpečnosti; jinak změna počká na okno.
- 🔴 **Cloud PR NIKDY nesloučí sám.** Postup: draft PR → vlastník (nebo Chat na jeho pokyn) dá štítek `ready-to-ship` → kapitán ho sloučí v nejbližším okně. Štítky `ready-to-ship` a `ship-blocked` cloud session nedává ani nesundává.
- **PR, který mění sdílený modul** (`(nenastaveno)`), má v titulku **`[shared]`**. Kapitán podle toho řadí (sdílené nakonec, nejvýš 1 na okno) a hlídá to i podle souborů.
- **`[docs-skip] <důvod aspoň z 5 slov>` patří do titulku PR** (squash commit ho pak má v předmětu). Má-li ho commit a titulek ne, kapitán ho doplní.
- **PR, který mění `.github/workflows/`**, kapitán nedá do slotů: po slotech ho pustí bránou a místo sloučení pošle schvalovacímu kanálu (none) tlačítko Schválit; sloučí ho až workflow `teamwain-ship-workflows.yml` po klepnutí vlastníka (environment `teamwain-workflows` jen z výchozí větve, token s právem workflows jen v kroku sloučení, nikdy v bráně). Bez environmentu = odloženo s komentářem.
- **PR s rizikem B** (po zapnutí `riskB.requireTap`): do slotů nejde bez klepnutí vlastníka. Kapitán ve slotech `riskB.tapSlots` a při ostrém ručním běhu pošle JEDNU zprávu, klepnutí zapíše workflow `b-tap`, a jen success status `release-train/b-approval` s platným `ok=` na přesné hlavě pustí PR dál. Hodinový slot mimo `tapSlots` žádost neposílá. Cloud session štítky ani status nezapisuje.
- **Opravu brány nekopíruj do jiného PR** — po sloučení originálu vznikne konflikt (HTTP 422 při update větve) · počkej na sloučení originálu a pak merguj výchozí větev; opravu blokovaného PR dělá jeho původní session.
- Změníš-li kapitána, aktualizuj golden snímek jeho workflow v testech projektu.
