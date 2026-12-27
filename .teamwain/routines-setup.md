# Routines projektu FilHerCZ/zkouska-naradi: balíček k založení

Jedna Routine na roli Dispečera. Vše níže obsahuje jen jména proměnných, nikdy id ani token.

## Kroky — kdo je dělá a proč

1. [Claude in Chrome] Založí každou Routine v claude.ai/code (název, repo, base větev, prompt z tohoto balíčku). Proč: mechanické přepsání dlouhého promptu, nikdo ho nepíše znovu.
2. [Claude in Chrome] Nastaví model Sonnet (Opus jen tam, kde balíček uvádí důvod). Proč: role jsou psané pro Sonnet a je levnější.
3. [Claude in Chrome] Odebere VŠECHNY konektory (Gmail, Drive, …). Proč: Routine založená z chatu zdědí všechny konektory chatu; menší oprávnění a nižší cena.
4. [Claude in Chrome] Přidá spouštěč „API“. Proč: Dispečer Routine spouští přes API /fire.
5. [ty] U každé Routine klikni „Generate token“ a zkopíruj id (`trig_…`) a token (`sk-ant-…`). Proč: token je tajemství; vkládáš ho jen ty, Claude ho nikdy nečte ani nevkládá.
6. [ty] Vlož id + token jako řádky `JMÉNO=hodnota` do secretu TEAMWAIN_DISPATCH_ENV na https://github.com/FilHerCZ/zkouska-naradi/settings/secrets/actions. Proč: tajemství zůstane mimo repo i mimo každý chat.

## Proč Sonnet a žádné konektory

- Model: Sonnet pro všechny role (Opus jen s uvedeným důvodem) — role jsou psané pro něj a stojí méně.
- Konektory: žádné — menší oprávnění pro session bez dozoru a nižší cena (Routine založená z chatu jinak zdědí všechny).

## 1. teamwain: implementator-sonnet

- Repo: `FilHerCZ/zkouska-naradi` (base větev: `main`)
- Model: **Sonnet**
- Konektory: **žádné (odeber všechny)**
- Spouštěč: **API**
- Úlohy této Routine (jeden prompt, rozhoduje řádek `role:` v textu běhu): **implementator + recenzent + zadavatel**
- Proměnná s id routine: `ROUTINE_IMPLEMENTATOR_SONNET_ID`
- Proměnná s tokenem: `ROUTINE_IMPLEMENTATOR_SONNET_TOKEN`

Prompt (doslova):

```markdown
# Jedna Routine, více rolí (implementator, recenzent, zadavatel)

Tato Routine dělá víc než jednu práci. Text běhu začíná řádkem `role: <druh>`, za ním je číslo `#N`. Druh vezmi z toho řádku a přečti JEN prompt role tohoto druhu z výchozí větve (`git fetch origin main && git show origin/main:<soubor>`, nikdy z pracovní kopie). Řiď se jím přesně tak, jako by to byl tento prompt; prompty ostatních rolí se v tomto běhu neuplatní. Prompty rolí a jejich soubory:

- `role: implementator` → `.claude/routines/implementator.md`
- `role: recenzent` → `.claude/routines/recenzent.md`
- `role: zadavatel` → `.claude/routines/zadavatel.md`

Bez řádku `role:` (starší Dispečer) rozhodni podle toho, co je `#N`: pull request = recenzent, ISSUE se štítkem `teamwain:idea` = zadavatel, jiné issue = implementátor. Neznámá role, role mimo seznam nebo soubor, který nejde přečíst = skonči bez zápisu.
```

## Prompt pro Claude in Chrome

Otevři https://claude.ai/code a založ 1 Routines pro repozitář FilHerCZ/zkouska-naradi přesně podle balíčků výše, po jedné sekci.
U každé Routine: název, repo, base větev a blok promptu zkopíruj doslova; nastav model podle balíčku; ODEBER každý konektor (Gmail, Drive, …); přidej spouštěč „API“.
Tam skonči: NEklikej na „Generate token“, token ani id Routine nikam nečti, nekopíruj ani nevkládej. Napiš mi, až všechny Routines existují; tokeny vygeneruji sám.

## Co zbývá ručně

U každé Routine klikni „Generate token“ a vlož id a token jako řádky do secretu TEAMWAIN_DISPATCH_ENV na https://github.com/FilHerCZ/zkouska-naradi/settings/secrets/actions:

ROUTINE_IMPLEMENTATOR_SONNET_ID=<id>
ROUTINE_IMPLEMENTATOR_SONNET_TOKEN=<token>

(`<id>` a `<token>` nahraď jen v secretu, nikdy v souboru repozitáře).
