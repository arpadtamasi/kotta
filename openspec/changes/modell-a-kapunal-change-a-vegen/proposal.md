# A modell a jóváhagyáskor landol, a change a munka végén archiválódik

## Why

Az operátor, 2026-09-28: „az oktat-ai agentje simán archivált egy meg nem valósított change-et —
nem tárgyaljuk ezt rendesen a doksiban?" Az operátor visszagörgette. Később, ugyanaznap: „a
folyamat rendesen legyen leírva az oldalon is".

A gyökérok: a `kotta archive <change>` két dolgot tesz egyszerre.

1. A jóváhagyott modell-deltát bevezeti a `.kotta/spec/`-be, és újragenerálja az
   `openspec/specs/**`-t.
2. Az OpenSpec change könyvtárát átmozgatja az `openspec/changes/archive/<dátum>-<név>/` alá.

Az OpenSpecben az archivált change **kész**. A Kottában az archiválás eddig csak annyit jelentett,
hogy a modellt elfogadták. A `plan-change` skill plan → kapu → archive → implement sorrendet ír,
így egy ügynök rögtön az igen után archivál: a change a kipipálatlan `tasks.md`-jével kikerül az
`openspec/changes/`-ből, az `opsx:apply` már nem találja, és késznek látszik, kód nélkül.

A dokumentáció ráadásul ellentmond önmagának:

- `docs/getting-started.md` 6. lépés: előbb implementálj, aztán archive;
- `docs/openspec.md`: a `kotta archive` az OpenSpec archive-ja helyett áll, az implementációról
  semmit;
- a `plan-change` skill: fordított sorrend;
- a nyilvános oldal (`site/index.html`): Propose → Plan → Approve → Archive, implementáció nélkül.

Az operátor döntése (chat, 2026-09-28): „ok — plan → approve → implement → archive".

## What Changes

- **A jóváhagyás landolja a modellt.** A `kotta approve <change> --by <ki>` rögzíti az igent, és
  ugyanabban a lépésben bevezeti a deltát a `.kotta/spec/`-be és újragenerálja a narratívát. A
  nyugta (`approval.yaml`) rögzíti, mikor landolt és mi landolt. A change nyitva marad a
  `tasks.md`-jével.
- **Az implementáció nem Kotta-parancs**: OpenSpec apply vagy kézzel; a kód a node-azonosítókat
  idézi; a 7. szabály változatlan.
- **A modell változhat jóváhagyás után, archiválás előtt**, ugyanabban a change-ben: új terv, új
  igen, és az `approve` csak a különbséget landolja. Elutasít, ha egy felülírandó elfogadott node-ot
  azóta közvetlenül átírtak a specifikációban; egy már törölt node törlése nem hiba.
- **Az archive csak lezár.** A `kotta archive <change>` átmozgatja a change-et az archívumba; a
  specifikációhoz nem nyúl. Elutasít, ha a change-et soha nem hagyták jóvá, vagy ha a `model/` a
  legutóbbi igen óta változott. „Archiválva" = kész, mint az OpenSpecben.
- **Befejezetlen munka archiválása az ember igenjéhez kötött** (operátor, 2026-09-29: „igen"). Ha a
  `tasks.md`-ben kipipálatlan tétel van, az archive elutasít és megnevezi őket (`UNFINISHED_TASKS`,
  `unfinishedTasks`), hacsak az ember kifejezett igenjét nem adják át: `--unfinished --by <ki>`,
  amit az ügynök csak azután adhat, hogy a chatben megkérdezte és igent hallott. Az igen a change
  `approval.yaml`-jébe kerül (`archived_unfinished`).
- **A `kotta gap` tudja, mi van folyamatban.** Egy nyitott, jóváhagyott change által landolt,
  bizonyíték nélküli node `in-progress` állapotú (a change nevével), nem hiányzó ígéret, és nem
  teszi nem-nullává a kilépési kódot. Archiválás után a szokásos szabály érvényes.
- **Egy sorrend mindenütt** (dokumentációs munka, nem modell-szabály): a skill, a
  `templates/AGENTS.md`, a `docs/`, a README és a nyilvános oldal: javaslat → tervezés →
  jóváhagyás → implementáció → archiválás.

## Capabilities

### Modified Capabilities
- `planning-phase`: a landolás a jóváhagyáshoz kerül, az archiválás csak lezár, befejezetlen munkát
  csak az ember igenjével.
- `evidence`: a nyitott, jóváhagyott change node-jai folyamatban vannak.

## Impact

- `src/commands/approve.ts`, `src/commands/archive.ts`, `src/commands/plan.ts`, `src/commands/gap.ts`, tesztek.
- `skills/plan-change/SKILL.md`, `templates/AGENTS.md` (és a generált `.kotta/AGENTS.md`),
  `docs/getting-started.md`, `docs/planning-phase.md`, `docs/openspec.md`, `docs/cli.md`,
  `docs/agents.md`, `README.md`.
- `site/index.html` és `site/tests/site.spec.ts`.
- A már archivált change-ek maradnak, ahol vannak.
