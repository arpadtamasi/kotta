# Tasks

## 1. A landolás és a zárás szétválasztása
- [ ] 1.1 `src/commands/archive.ts`: a landolás nem mozgatja a change-et; `landed_at` a nyugtába; második futás azonos deltán nem ír, jelzi a landolást; a kimenet megnevezi a következő lépést (implementáció, majd `--close`). A kód idézi a *The model lands at the gate; the change closes when its work is done* node-ot.
- [ ] 1.2 `--close`: mozgatás az `openspec/changes/archive/<dátum>-<név>/` alá; nem landolt, jóváhagyott change-et előbb landol; CLI deklaráció és `docs/cli.md`.
- [ ] 1.3 `--close` figyelmeztet a `tasks.md` kipipálatlan tételeire (`UNFINISHED_TASKS`, `data.unfinishedTasks`), nem utasít el. A kód idézi a *Closing a change with unfinished tasks warns and closes* node-ot.
- [ ] 1.4 `src/commands/plan.ts`: landolt change-en a jelentés kimondja, mikor landolt; `formatApprove` üzenete a következő lépésekkel.
- [ ] 1.5 Tesztek a példákra (*An approved change stays open after its model lands*, *Landing a landed change lands nothing*, *Closing moves the change to the archive*, *Unticked tasks are named when the change closes*, *An approval leaves a receipt*), a node-azonosítókat megnevezve.

## 2. Egy sorrend mindenütt
- [ ] 2.1 `skills/plan-change/SKILL.md`: plan → kapu → a modell landol → implementáció → zárás.
- [ ] 2.2 `templates/AGENTS.md` négy réteges bekezdése ugyanígy; `kotta sync` után a `.kotta/AGENTS.md` követi; a sync-teszt a sorrendet ellenőrzi (*The rules file, the skill and the guide agree on the order*).
- [ ] 2.3 `docs/getting-started.md` (5–7. lépés), `docs/planning-phase.md` (`archive` és `--close`, a figyelmeztetés), `docs/openspec.md` (a táblázat és az OpenSpec archive-ja `--skip-specs`-szel), `docs/agents.md`, `README.md` bejárása.

## 3. A nyilvános oldal
- [ ] 3.1 `site/index.html`: a munkafolyamat-szakasz (`#how`) négy lépése (Propose → Plan → Approve → Archive) helyett a teljes folyamat egy sorrendben: javaslat (OpenSpec change) → tervezés (modell-delta provenance-szal, `kotta plan`) → a kapu (emberi igen, `kotta approve`) → a modell landol (`kotta archive`) → implementáció (a kód a node-azonosítókat idézi; az ügynök szól, ha a kód megelőzi a specet) → a change zárása (`kotta archive --close`, figyelmeztet a nyitott feladatokra). Az „On top of OpenSpec" táblázat „Landing a change" sora és a quickstart blokk ugyanígy.
- [ ] 3.2 Az oldal szerkezete, akadálymentessége és JavaScript nélküli olvashatósága marad; `site/tests/site.spec.ts` a lépések fejléceit és a quickstart parancsait az új szöveghez igazítja, a 0.x szókincs tilalma marad (*The public page tells the flow in the product's order*).

## 4. Ellenőrzés
- [ ] 4.1 `npm run typecheck`, `npm test`, `npm run test:site`, `kotta validate`, `kotta gap`, CHANGELOG-bejegyzés.
