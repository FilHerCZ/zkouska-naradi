# Instalace Teamwain

Repozitář: `FilHerCZ/zkouska-naradi` · práci dělá: `claude-routines` · spouštění: `actions` · nasazení: `pages` · oznámení: `none` · build: `none`

Vygenerováno příkazem `teamwain setup`. Minimální cesta = GitHub + jedno předplatné AI.

## Přehled instalace: co se stane, kdo co dělá a proč

### 🤖 Průvodce (`teamwain setup`) — dělá sám

- **Štítky issue (prompt, stavy) se založí v repozitáři.** — podle nich se řídí fronta práce. (~1 min)
- **Environmenty (schvalování, dispečer) se založí.** — drží tajemství a schvalovatele mimo repozitář. (~2 min)
- **Ruleset chrání výchozí větev.** — nikdo (ani AI) nemůže obejít review a CI. (~2 min)
- **Na GitHubu je zapnuté skenování tajemství a ochrana při pushi.** — když omylem vložíš API klíč do kódu, GitHub push zastaví dřív, než se klíč zveřejní (pro veřejné repo zdarma). (~1 min)
- **Oprávnění týmu (kdo smí spustit práci) se doplní do konfigurace.** — v organizaci jsou kolegové MEMBER, jinak by jejich issue fronta odmítla. (~1 min)
- **GitHub Pages se zapnou (zdroj: GitHub Actions), aby tvoje appka i pulpit dostaly adresu.** — Teamwain web zveřejňuje zdarma; bez toho „Otevři svoji appku“ nikam nevede. <https://github.com/FilHerCZ/zkouska-naradi/settings/pages> (~1 min)
- **Soubory Teamwain se zapíšou a otevře se draft PR.** — změna jde přes review jako každá jiná. (~3 min)
- **Zkušební issue se založí (nespustí).** — bezpečně vyzkoušíš celý tok na malém úkolu. (~1 min)

### 🧠 AI (Claude (Routines)) — dělá po instalaci

- **AI zvládne zkušební issue (PR sloučen / issue zavřeno).** — důkaz, že celý tok funguje; začni přepnutím issue do stavu „připraveno“. <https://github.com/FilHerCZ/zkouska-naradi/issues>
- **Implementátor: vezme issue ve stavu „připraveno“ a udělá z něj draft PR.** — píše kód v rámci issue (STOP a DO NOT z issue platí), nikdy neslučuje.
- **Recenzent: zkontroluje PR s nízkým rizikem a okomentuje ho.** — druhý pohled před tvým sloučením.
- **Zadavatel: promění tvůj nápad z formuláře v malé úkoly pro AI.** — popíšeš, co chceš, vlastními slovy; je-li nápad nejasný, zeptá se jednou.
- **AI nikdy nic neslučuje a nenasazuje: výsledkem je vždy draft PR a komentář s hlášením.** — slučování a schvalování rizika B zůstává člověku, aby se nic nedostalo do produkce bez tebe.

### 👤 Ty — jen to, co AI ani průvodce nesmí nebo nemůže

- **Tokeny a tajemství uložíš do GitHub environmentů (hodnotu napíšeš ty).** — bezpečnost: hodnotu nesmí znát ani AI, ani průvodce v logu; jde jen přes skrytý vstup. <https://github.com/FilHerCZ/zkouska-naradi/settings/secrets/actions> (~10 min)
- **Máš admin práva k repozitáři a Actions smí běžet.** — oprávnění nastavuje jen vlastník; průvodce je nemůže dát sám sobě. <https://github.com/FilHerCZ/zkouska-naradi/settings/actions> (~5 min)
- **Routine pro každou roli vytvoříš v Claude a zapíšeš jejich id.** — účet a tokeny Claude patří tobě; AI si je nesmí vytvořit sama (`teamwain routines` připraví balíček). <https://claude.ai> (~15 min)
- **Schvalovatelé jsou nastaveni v environmentech.** — schválení je lidské rozhodnutí; bez schvalovatele by se nic nespustilo. <https://github.com/FilHerCZ/zkouska-naradi/settings/environments> (~2 min)
- **Sloučíš instalační PR.** — jediné povinné kliknutí: Teamwain ještě neběží, takže ho nic nesloučí za tebe. <https://github.com/FilHerCZ/zkouska-naradi/pulls> (~1 min)
- **Schvalování změn s rizikem B.** — trvalá povinnost člověka: co zasahuje citlivé části, posuzuješ ty. <https://github.com/FilHerCZ/zkouska-naradi/pulls>

## Účty a přihlášení

| Účet / přihlášení | Co to je | Kde to založíš | Druh | Kam se uloží | Odhad |
|---|---|---|---|---|---|
| GitHub **(nutné)** | Účet s admin právy k repozitáři (štítky, environmenty, secrety, ruleset). | <https://github.com/signup> | přihlášení (preferováno) | lokální přihlášení `gh` | 5 min |
| Claude: předplatné + Routine **(nutné)** | Předplatné Claude s možností Routines; Routine pro každou roli (implementátor, recenzent) a její token spouštění (`sk-ant-…`) + ID routine (`trig_…`). | <https://claude.ai> | přihlášení + token | GitHub secret (viz T6c) | 15 min |
| GitHub Pages (web zdarma na github.io) | Žádný další účet ani token: web se zveřejní z GitHub Actions jen tokenem workflow. Pages se musí jednou zapnout se zdrojem GitHub Actions. | podle služby | přihlášení (preferováno) | nic se neukládá (žádné tajemství) | 2 min |
| Server pro Dispečera | Volitelné: bez serveru poběží Dispečer v GitHub Actions (výchozí); server se hodí, když chceš tik častěji nebo nechceš platit minuty Actions. Linux VPS (např. Oracle Cloud Free) a SSH přístup; Dispečer se k GitHubu hlásí fine-grained tokenem jen pro tento repozitář (viz docs/servery.md). | <https://www.oracle.com/cloud/free/> | SSH přístup | token Dispečera na serveru (root, režim 600); nic z toho nejde do repa | 45 min |

## Co jsme zapsali

```bash
teamwain init --repo FilHerCZ/zkouska-naradi --owner FilHerCZ --adapter-deploy pages --sessions claude-routines --language cs --dispatch actions --package-json create
```

## Co init založí a co v tom typicky změníš

Vedle configu a workflowů založí `init` výchozí datové soubory Teamwain (`templates/starter/`). Jsou bezpečné: Dispečer jede ve stínu (`shadow`), riziko jen A, jedna session, žádné nasazení. Existující soubor `init` nepřepíše (nechá ho a ohlásí); co v nich změníš, `sync` nepřepisuje ani nehlásí jako konflikt.

| Soubor | Co v něm typicky změníš |
|---|---|
| `deploy/dispatch.json` | Routines (names of your sessions) and the Dispatcher limits; usually the routine list once your sessions exist. |
| `deploy/work-queue.json` | Labels, the header of an issue (`prompt-meta`), limits of parallel sessions and the night shift, paths a session may never touch. |
| `deploy/release-train.json` | Merge / deploy windows and the time zone, which paths always need a human tap (`riskB`). |
| `deploy/risk.json` | Paths and accounts that make a pull request risk B (needs a human review); add the security-relevant folders of your project. |
| `deploy/gate-risk.json` | Which folders are code and which are docs, and which checks each area needs. |
| `deploy/pr-repair.json` | Names of the repair labels (rarely changed). |
| `deploy/approval-tiers.json` | Which steps need which approval level (A merge after review, B needs a human, C owner only). |
| `deploy/local-checks.json` | The commands of your checks (`npm run check`, `npm run check:full`); change them to what your project really runs. |
| `deploy/ruleset.json` | The checks the default branch requires before a merge (the gate stamp stays). |
| `deploy/deps-audit.json` | The folders whose libraries are checked for known holes (each needs its own `package-lock.json`). |
| `deploy/semgrep-starter.json` | What the code rules of `.semgrep/rules/` scan: the whole project except `scanExclude` (built output, libraries). |
| `deploy/approved-ai-addons.json` | AI add-ons (skills) a person approved: folder, source, exact version and fingerprint; empty in a new project. `teamwain addon check <link>` reads an add-on first and prints its line. |

## Co zbývá ručně

1. Přihlas se k GitHubu: `gh auth login` (bez osobního tokenu v repu).
2. Tajemství (klíče, tokeny, URL webhooků) nikdy nepiš do příkazové řádky ani do repa. Průvodce je uloží do GitHub environmentů přes `gh secret set` (hodnota na stdin); co jsi přeskočil, doplň stejným příkazem a `teamwain doctor --online` to ohlásí, dokud chybí.
3. V `teamwain.config.json` nahraď hodnoty `SET-*` / `SET_*` (doctor je hlásí), pak spusť `teamwain sync`.
4. Bez serveru (actions): data Dispečera (`deploy/dispatch.json`) a `dispatch-tick.yml` už jsou založené; doplň secrets `TEAMWAIN_DISPATCH_ENV` a `TEAMWAIN_DISPATCH_GITHUB_TOKEN` v environmentu `teamwain-dispatch` a spusť workflow poprvé ručně s `confirm_state` (docs/rozhodnuti/T6c-dispecer-actions.md).
5. Claude Routines: spusť `teamwain routines` — vypíše hotový balíček pro každou roli a prompt pro Claude in Chrome (soubor `.teamwain/routines-setup.md`). Ručně zbývá jen: u každé Routine kliknout „Generate token“ a vložit id + token do secretu TEAMWAIN_DISPATCH_ENV na https://github.com/FilHerCZ/zkouska-naradi/settings/secrets/actions (řádky `JMÉNO=hodnota`, jména jsou v adapterOptions.sessions-claude-routines).
6. Zapni GitHub Pages: Settings → Pages → Source: GitHub Actions; pak se web objeví na https://<owner>.github.io/<repo>/.
7. Další schvalovatele přidej do `trust.actors` v configu; změny z průvodce commitni a otevři jako PR.

## Tým

Pracuje na projektu víc lidí? Co nastavit (aktéři, role, schvalování, STOP, přehled `teamwain team`) je v dokumentaci Teamwain, v souboru `docs/tym.md` jeho repozitáře.
