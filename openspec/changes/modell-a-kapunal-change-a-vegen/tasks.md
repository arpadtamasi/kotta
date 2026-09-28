# Tasks

## 1. A jóváhagyás landol, az archive lezár
- [ ] 1.1 `src/commands/approve.ts`: a nyugta megírásával együtt landolja a deltát (a mai archive ellenőrzései és írásai), `landed_at` a nyugtába; minden ellenőrzés az első írás előtt. A kód idézi az *Approval lands the model; archive closes the change when its work is done* node-ot.
- [ ] 1.2 Újra-jóváhagyás: a landolt same-id másolatok változatlannak számítanak a `plan`-ban; az újabb `approve` csak a különbséget landolja és lecseréli a nyugtát; változás nélkül nem landol semmit. `kotta plan` egy landolt change-en kimondja, mikor landolt.
- [ ] 1.3 `src/commands/archive.ts`: csak mozgat; elutasít, ha nincs nyugta; `UNFINISHED_TASKS` / `data.unfinishedTasks`, kilépési kód nulla; figyelmeztetés, ha a `model/` a legutóbbi igen óta változott. A kód idézi az *Archiving a change with unfinished tasks warns and archives* node-ot.
- [ ] 1.4 A kimenetek: az `approve` megnevezi a következő lépést (implementáció a node-azonosítókkal, majd `kotta archive`); a CLI deklaráció leírásai.
- [ ] 1.5 Tesztek a példákra (*Approval lands the model and leaves the change open*, *A model changed after approval lands only the difference*, *Archive moves a finished change and refuses one never approved*, *Unticked tasks are named when the change is archived*, *Archive names model changes that never got a yes*, *An approval leaves a receipt*), a node-azonosítókat megnevezve.

## 2. Egy sorrend mindenütt
- [ ] 2.1 `skills/plan-change/SKILL.md`: javaslat → tervezés → jóváhagyás (landol) → implementáció → archiválás.
- [ ] 2.2 `templates/AGENTS.md` négy réteges bekezdése ugyanígy; `kotta sync` után a `.kotta/AGENTS.md` követi; a sync-teszt a sorrendet ellenőrzi (*The rules file, the skill and the guide agree on the order*).
- [ ] 2.3 `docs/getting-started.md` (5–7. lépés), `docs/planning-phase.md` (`approve` landol, `archive` lezár, a figyelmeztetések), `docs/openspec.md` (a táblázat, és az OpenSpec archive-ja `--skip-specs`-szel), `docs/cli.md`, `docs/agents.md`, `README.md` bejárása.

## 3. A nyilvános oldal
- [ ] 3.1 `site/index.html`: a munkafolyamat-szakasz (`#how`) négy lépése (Propose → Plan → Approve → Archive) helyett a teljes folyamat egy sorrendben: javaslat (OpenSpec change) → tervezés (modell-delta provenance-szal, `kotta plan`) → jóváhagyás (az egy kapu: emberi igen, `kotta approve`, amely landolja a modellt) → implementáció (a kód a node-azonosítókat idézi; az ügynök szól, ha a kód megelőzi a specet) → archiválás (`kotta archive`, lezárja a change-et, figyelmeztet a nyitott feladatokra). Az „On top of OpenSpec" táblázat „Landing a change" sora és a quickstart blokk ugyanígy.
- [ ] 3.2 Az oldal szerkezete, akadálymentessége és JavaScript nélküli olvashatósága marad; `site/tests/site.spec.ts` a lépések fejléceit és a quickstart parancsait az új szöveghez igazítja, a 0.x szókincs tilalma marad (*The public page tells the flow in the product's order*).

## 4. Ellenőrzés
- [ ] 4.1 `npm run typecheck`, `npm test`, `npm run test:site`, `kotta validate`, `kotta gap`, CHANGELOG-bejegyzés.
