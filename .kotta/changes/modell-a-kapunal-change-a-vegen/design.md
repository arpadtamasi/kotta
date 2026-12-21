# Design

## 1. A sorrend: plan → approve → implement → archive

Az operátor döntése (chat, 2026-09-28). A landolás — a delta bevezetése a `.kotta/spec/`-be és a
narratíva újragenerálása — a `kotta approve`-hoz kerül; a `kotta archive` csak lezár. Nincs külön
landoló parancs. Az implementáció nem Kotta-parancs.

## 2. `kotta approve`

A mai `archiveChange` ellenőrzés-és-írás része (`src/commands/archive.ts`) átkerül egy landoló
függvénybe, amelyet az `approve` hív, egyetlen tranzakcióként: előbb minden ellenőrzés fut — a mai
`approve` feltételei (friss tervezési jelentés, nincs nyitott kérdés, a delta validál) és a
landolás feltételei (`REMOVED_STILL_REFERENCED`, `NARRATIVE_DRIFT` generált narratívánál,
`CONFIG_INVALID`) —, és csak ha mind átment, íródik a nyugta, a node-ok és a narratíva.

A nyugta mezői: `approved_by`, `approved_at`, `approval_basis`, `landed_at`, `approved` (a
listák), és `landed`: minden landolt node azonosítója a landolt fájl hash-ével.

## 3. Újra-jóváhagyás

A landolás után a `model/` same-id másolatai egyeznek az elfogadott node-okkal; a `kotta plan`
ezeket változatlannak tekinti, így egy újratervezett delta csak a valódi különbséget mutatja, és az
újabb `approve` csak azt landolja, a nyugtát lecserélve (az előző igen a Git történetében marad).
Változás nélkül az újabb `approve` semmit nem landol, és kimondja.

**Biztonság:** az újabb `approve` minden felülírandó vagy törlendő elfogadott node-ot összevet a
nyugta `landed` hash-ével; ha az elfogadott fájl azóta más (valaki közvetlenül a specifikációt
szerkesztette), elutasít és megnevezi a node-okat — egyik szerkesztés sem vész el csendben. Egy
`REMOVED.md` tétel, amelynek node-ja már nincs meg, nem hiba: a törlés már megtörtént.

## 4. `kotta archive`

Csak mozgat: `openspec/changes/<név>/` → `openspec/changes/archive/<dátum>-<név>/`. Nem ír a
specifikációba és a narratívába. Elutasít, ha:

- nincs nyugta (`APPROVAL_MISSING`);
- a `model/` hash-e eltér a legutóbbi igen alapjától (`APPROVAL_STALE`): megnevezi, ami nem kapott
  igent, a megoldás új terv és új `approve` — a régi archive elavult-jóváhagyás ellenőrzésének
  megfelelője;
- a `tasks.md`-ben kipipálatlan tétel van (`UNFINISHED_TASKS`, `--json` alatt
  `data.unfinishedTasks`), hacsak nem kapja meg a `--unfinished --by <ki>` kapcsolót. Ekkor archivál,
  és a nyugtába írja: `archived_unfinished: { by, at, items }`. Kipipálatlannak a `- [ ]` sorok
  számítanak, ahogy az OpenSpec is számol;
- a cél már létezik (`ARCHIVE_EXISTS`).

Az operátor 2026-09-29-i igenje: befejezetlen munka lezárása az ember döntése. Az ügynök a
`--unfinished`-et csak azután adhatja át, hogy a chatben feltette a kérdést (melyik change, mely
tételek nyitottak, közérthetően), és kifejezett igent kapott — a szabályfájl 4. szabályának
mércéjével.

## 5. `kotta gap` és a folyamatban lévő munka

A jóváhagyás a kód előtt landolja a modellt, tehát a landolt node-oknak az implementációig nincs
bizonyítékuk. A `gap` ezért végigolvassa az `openspec/changes/*/approval.yaml`-okat (az archívumot
nem), és egy bizonyíték nélküli node-ot, amelyet egy nyitott change `landed` listája tartalmaz,
`in-progress` állapottal jelent, a change nevével; ez nem hiány, és nem teszi nem-nullává a
kilépést. A bizonyítékszint (`none`) ugyanúgy mérődik; az állapot mellette áll. Archiválás után a
node a szokásos szabály alá esik. Ehhez módosul az *Every accepted promise is kept or admitted*
szabály „nincs harmadik állapot" mondata.

## 6. Kockázat: a régi skill

Egy ügynök, amely a régi `plan-change` skillt vagy a régi `.kotta/AGENTS.md`-t követi, az `approve`
után rögtön `archive`-ot futtat. Ezt most a befejezetlen feladatok miatti **elutasítás** fogja
meg: a change nem mozdul, a nyitott tételek megneveződnek, és lezárni csak az ember kifejezett
igenjével lehet. A modell addigra landolt (az `approve` megtette), tehát a specifikáció rendben
van. A szabályfájl és a skill ugyanabban a kiadásban kerül ki, mint a parancsok.

## 7. Az OpenSpec saját archive-ja

Az OpenSpec 1.13.1 `openspec archive`-ja a change `specs/` delta-it alkalmazza az
`openspec/specs/**`-re; egy már létező ADDED követelményt elutasít („ADDED failed … already
exists"). `narrative: generated` mellett a Kotta ezeket a jóváhagyáskor már legenerálta, tehát az
`openspec archive` a legtöbb change-en hibával megáll; ahol lefut (MODIFIED), a change narratív
szövegével írná felül a modellből generáltat. `--skip-specs` mellett csak mozgat — a Kotta
ellenőrzései (nyugta, változott modell, befejezetlen feladatok) nélkül; a dokumentáció így
említi.

## 8. Az egy sorrend

Nem modell-szabály: dokumentációs munka (3. feladatcsoport), és egy teszt, amely ellenőrzi, hogy a
kiadott szabályfájl és a skill a sorrendet nevezi meg.

## 9. Ami nem változik

- Egy kapu van, a tervezés végén; a befejezetlen munka lezárására kért igen nem a delta kapuja,
  hanem egy lezárási kérdés, és csak akkor jön, ha van nyitott tétel.
- A bizonyíték-szűrő: a nyitva maradó change `model/`-je az `openspec-change` osztályba esik.
- A már archivált change-ek a helyükön maradnak.
