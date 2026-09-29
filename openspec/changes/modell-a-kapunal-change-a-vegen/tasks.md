# Tasks

## 1. A jóváhagyás landol
- [ ] 1.1 `src/commands/approve.ts`: a nyugta megírásával együtt landolja a deltát (a mai archive ellenőrzései és írásai), `landed_at` és `landed` (node → hash) a nyugtába; minden ellenőrzés az első írás előtt. A kód idézi az *Approval lands the model; archive closes the change when its work is done* node-ot.
- [ ] 1.2 Újra-jóváhagyás: a landolt same-id másolatok változatlannak számítanak a `plan`-ban; az újabb `approve` csak a különbséget landolja és lecseréli a nyugtát; változás nélkül nem landol semmit; elutasít, ha egy felülírandó elfogadott node a `landed` hash óta változott; a már törölt REMOVED tétel no-op. `kotta plan` egy landolt change-en kimondja, mikor landolt.

## 2. Az archive lezár
- [ ] 2.1 `src/commands/archive.ts`: csak mozgat; elutasít: nincs nyugta, a `model/` a legutóbbi igen óta változott (megnevezi), a cél létezik.
- [ ] 2.2 Kipipálatlan feladatok: `UNFINISHED_TASKS` elutasítás a tételekkel, `data.unfinishedTasks`; `--unfinished --by <ki>` archivál és `archived_unfinished: {by, at, items}`-et ír a nyugtába. A kód idézi az *Archiving a change with unfinished tasks asks the human first* node-ot.
- [ ] 2.3 A kimenetek: az `approve` megnevezi a következő lépést (implementáció a node-azonosítókkal, majd `kotta archive`); a CLI deklaráció (`--unfinished`, `--by`) és `docs/cli.md`.

## 3. A `gap` és a folyamatban lévő munka
- [ ] 3.1 `src/commands/gap.ts`: a nyitott change-ek `approval.yaml`-jának `landed` listája alapján `in-progress` állapot (a change nevével) a bizonyíték nélküli node-okon; nem hiány, nem nem-nulla kilépés; a JSON és a szöveges kimenet. A kód idézi a *Promises of an open approved change are in progress* node-ot.

## 4. Tesztek
- [ ] 4.1 Tesztek a példákra, a node-azonosítókat megnevezve: *Approval lands the model and leaves the change open*, *A model changed after approval lands only the difference*, *A re-approval does not overwrite a node edited since the landing*, *Archive moves a finished change and refuses one never approved*, *Archive refuses model changes that never got a yes*, *Unticked tasks stop the archive until the human says yes*, *A landed node of an open change is in progress, not missing*, *After the archive a landed node needs its evidence*, *An approval leaves a receipt*.

## 5. Egy sorrend mindenütt (dokumentáció)
- [ ] 5.1 `skills/plan-change/SKILL.md`: javaslat → tervezés → jóváhagyás (landol) → implementáció → archiválás; a befejezetlen feladatoknál az ügynök kérdez, és csak igenre adja át a `--unfinished`-et.
- [ ] 5.2 `templates/AGENTS.md` négy réteges bekezdése ugyanígy; `kotta sync` után a `.kotta/AGENTS.md` követi.
- [ ] 5.3 Teszt: a kiadott szabályfájl és a skill ebben a sorrendben nevezi meg a lépéseket (`tests/integration/sync.test.ts` vagy külön teszt).
- [ ] 5.4 `docs/getting-started.md` (5–7. lépés), `docs/planning-phase.md` (`approve` landol, `archive` lezár, elutasítások, `--unfinished`), `docs/openspec.md` (a táblázat, és az OpenSpec archive-ja `--skip-specs`-szel), `docs/agents.md`, `docs/modules-and-evidence.md` az `in-progress` állapottal, `README.md` bejárása.

## 6. A nyilvános oldal
- [ ] 6.1 `site/index.html`: a munkafolyamat-szakasz (`#how`) négy lépése (Propose → Plan → Approve → Archive) helyett a teljes folyamat egy sorrendben: javaslat (OpenSpec change) → tervezés (modell-delta provenance-szal, `kotta plan`) → jóváhagyás (az egy kapu: emberi igen, `kotta approve`, amely landolja a modellt) → implementáció (a kód a node-azonosítókat idézi; az ügynök szól, ha a kód megelőzi a specet) → archiválás (`kotta archive`, lezárja a change-et; befejezetlen munkát csak az ember igenjével). Az „On top of OpenSpec" táblázat „Landing a change" sora és a quickstart blokk ugyanígy.
- [ ] 6.2 Az oldal szerkezete, akadálymentessége és JavaScript nélküli olvashatósága marad; `site/tests/site.spec.ts` a lépések fejléceit és a quickstart parancsait az új szöveghez igazítja, a 0.x szókincs tilalma marad.

## 7. Ellenőrzés
- [ ] 7.1 `npm run typecheck`, `npm test`, `npm run test:site`, `kotta validate`, `kotta gap`, CHANGELOG-bejegyzés.
