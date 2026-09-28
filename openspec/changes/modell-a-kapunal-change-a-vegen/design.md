# Design

## 1. A sorrend: plan → approve → implement → archive

Az operátor döntése (chat, 2026-09-28). A landolás — a delta bevezetése a `.kotta/spec/`-be és a
narratíva újragenerálása — a `kotta approve`-hoz kerül; a `kotta archive` csak lezár. Nincs külön
landoló parancs és nincs `--close` flag. Az implementáció nem Kotta-parancs.

## 2. `kotta approve`

A mai `archiveChange` ellenőrzés-és-írás része (`src/commands/archive.ts`) átkerül egy landoló
függvénybe, amelyet az `approve` hív a nyugta megírása után, egyetlen tranzakcióként: előbb minden
ellenőrzés fut — a mai `approve` feltételei (friss tervezési jelentés, nincs nyitott kérdés, a delta
validál) és a landolás feltételei (`REMOVED_STILL_REFERENCED`, `NARRATIVE_DRIFT` generált
narratívánál, `CONFIG_INVALID`) —, és csak ha mind átment, íródik a nyugta, a node-ok és a
narratíva. Egy elutasítás így a repót változatlanul hagyja, ahogy eddig az archive-é.

A nyugta mezői: `approved_by`, `approved_at`, `approval_basis`, `landed_at`, és az `approved`
lista. Az `APPROVAL_STALE` ellenőrzés az archive-ból kiesik: a jóváhagyás és a landolás között
nincs idő, amikor a delta változhatna.

## 3. Változás jóváhagyás után (Q2 = a)

A landolás után a `model/` same-id másolatai egyeznek az elfogadott node-okkal. A `kotta plan`-nak
ezeket változatlannak kell tekintenie, hogy egy újratervezett delta csak a valódi különbséget
mutassa; az újabb `approve` csak azt landolja, és a nyugtát lecseréli (az előző igen a Git
történetében marad). Ha semmi nem változott, az újabb `approve` semmit nem landol, és ezt ki is
mondja. A `kotta plan` egy landolt change-en a jelentés tetején kimondja, mikor landolt.

## 4. `kotta archive`

Csak mozgat: `openspec/changes/<név>/` → `openspec/changes/archive/<dátum>-<név>/`. Nem ír a
specifikációba és a narratívába. Elutasít, ha nincs nyugta (`APPROVAL_MISSING`) vagy a cél már
létezik (`ARCHIVE_EXISTS`). Figyelmeztet, nem utasít el:

- `UNFINISHED_TASKS`: a `tasks.md` `- [ ]` sorai, ahogy a fájl írja őket (ahogy az OpenSpec is
  számol); `--json` alatt `data.unfinishedTasks: string[]`. Kilépési kód: nulla.
- ha a `model/` a legutóbbi igen óta megváltozott (a hash eltér a nyugta alapjától): megnevezi,
  ami nem landolt. Ez a gép döntése; az operátor csak a soha jóvá nem hagyott change-re mondott
  elutasítást, ezért ez figyelmeztetés.

## 5. Kockázat: a régi skill

Egy ügynök, amely a régi `plan-change` skillt vagy a régi `.kotta/AGENTS.md`-t követi, az `approve`
után rögtön `archive`-ot futtat. Az új viselkedésben ez lezárja a még meg nem valósított change-et
— a modell ekkor már landolt (az `approve` megtette), tehát a specifikáció rendben van, csak a change
kerül korán az archívumba. Ezt az esetet fogja meg a kipipálatlan feladatokra adott figyelmeztetés,
amely tételesen megnevezi őket. A szabályfájl és a skill ugyanabban a kiadásban kerül ki, mint a
parancsok; a `kotta sync` frissíti őket, így az új sorrend és az új viselkedés együtt érkezik.

## 6. Az OpenSpec saját archive-ja

Az OpenSpec 1.13.1 (`dist/core/archive.js`, `specs-apply.js`) `openspec archive`-ja a change
`specs/` delta-it alkalmazza az `openspec/specs/**`-re; egy már létező ADDED követelményt
elutasít („ADDED failed … already exists"). `narrative: generated` mellett a Kotta ezeket a
jóváhagyáskor már legenerálta, tehát az `openspec archive` a legtöbb change-en hibával megáll;
ahol lefut (MODIFIED), a change narratív szövegével írná felül a modellből generáltat. A kipipálatlan
feladatokat interaktívan kérdezi, vagy `--yes` nélkül megtagadja. `--skip-specs` mellett csak
mozgat — ez a `kotta archive` megfelelője, a nyugta ellenőrzése nélkül; a dokumentáció így említi.

## 7. Ami nem változik

- Egy kapu van, a tervezés végén; az archive nem kérdez.
- A bizonyíték-szűrő: a nyitva maradó change `model/`-je az `openspec-change` osztályba esik.
- A már archivált change-ek a helyükön maradnak.
