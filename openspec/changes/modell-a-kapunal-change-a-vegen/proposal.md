# A modell a kapunál landol, a change a munka végén zárul

## Why

Az operátor, 2026-09-28: „az oktat-ai agentje simán archivált egy meg nem valósított change-et —
nem tárgyaljuk ezt rendesen a doksiban?" Az operátor visszagörgette. Később, ugyanaznap: „a
folyamat rendesen legyen leírva az oldalon is".

A gyökérok: a `kotta archive <change>` két dolgot tesz egyszerre.

1. A jóváhagyott modell-deltát bevezeti a `.kotta/spec/`-be, és újragenerálja az
   `openspec/specs/**`-t.
2. Az OpenSpec change könyvtárát átmozgatja az `openspec/changes/archive/<dátum>-<név>/` alá.

Az OpenSpecben az archivált change **kész**. A Kottában az archiválás csak annyit jelent, hogy a
modellt elfogadták. A `plan-change` skill a legutóbbi change óta plan → kapu → archive → implement
sorrendet ír, így egy ügynök rögtön az igen után archivál: a change a kipipálatlan `tasks.md`-jével
kikerül az `openspec/changes/`-ből, az `opsx:apply` már nem találja, és késznek látszik, kód nélkül.

A dokumentáció ráadásul ellentmond önmagának:

- `docs/getting-started.md` 6. lépés: előbb implementálj, aztán archive;
- `docs/openspec.md`: a `kotta archive` az OpenSpec archive-ja helyett áll, az implementációról
  semmit;
- a `plan-change` skill: fordított sorrend;
- a nyilvános oldal (`site/index.html`): Propose → Plan → Approve → Archive, és ott vége.

## What Changes

- **A modell a kapunál landol.** A `kotta archive <change>` a jóváhagyás után bevezeti a deltát és
  újragenerálja a narratívát, de a change-et **nyitva hagyja** az `openspec/changes/<név>/` alatt, a
  `tasks.md`-jével együtt. Az `approval.yaml` kap egy `landed_at` mezőt; a második futás semmit sem
  landol, csak jelzi, hogy már landolt, és a `kotta plan` is ezt mondja.
- **A change a munka végén zárul.** Új lépés: `kotta archive <change> --close` mozgatja az
  archívumba. Ha a modell még nem landolt, előbb landolja (ugyanazzal a nyugtával és
  ellenőrzésekkel).
- **Biztosíték, nem sorompó.** A lezárás a `tasks.md` minden kipipálatlan tételét egy
  figyelmeztetésben megnevezi, és `--json` alatt az `unfinishedTasks` mezőben adja; nem utasít el.
- **Egy sorrend mindenütt:** a skill, a `templates/AGENTS.md` négy réteges bekezdése, a
  `docs/getting-started.md`, `docs/planning-phase.md`, `docs/openspec.md`, `docs/cli.md`, a README
  és a nyilvános oldal (munkafolyamat-szakasz és quickstart): javaslat → tervezés → a kapu → a modell
  landol → implementáció (a kód a node-ok azonosítóit idézi; az ügynök szól, ha a kód megelőzi a
  specet) → a change zárása.

## Capabilities

### Modified Capabilities
- `planning-phase`: a landolás és a lezárás szétválik; a lezárás figyelmeztet a nyitott feladatokra;
  minden felület egy sorrendet mond.

## Impact

- `src/commands/archive.ts`, `src/commands/plan.ts`, a CLI deklaráció (`--close`), tesztek.
- `skills/plan-change/SKILL.md`, `templates/AGENTS.md` (és a generált `.kotta/AGENTS.md`),
  `docs/getting-started.md`, `docs/planning-phase.md`, `docs/openspec.md`, `docs/cli.md`,
  `docs/agents.md`, `README.md`.
- `site/index.html` és `site/tests/site.spec.ts`.
- A már archivált change-ek maradnak, ahol vannak.
