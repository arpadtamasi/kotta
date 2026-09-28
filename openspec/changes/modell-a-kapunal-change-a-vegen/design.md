# Design

## 1. Melyik parancs mit csinál

A kód (`src/commands/archive.ts`) egy függvényben ellenőriz (nyugta, hash, szerkezet, eltávolított
node-ra mutató hivatkozás, drift), aztán ír: node-ok, narratíva, végül `renameSync` a change
könyvtárára. A két lépés szétválasztása ebben a függvényben a legkisebb vágás: az utolsó sor
(`renameSync`) csak `--close` mellett fut, a landolás pedig a nyugtába írja a `landed_at`-et.

A választás: **`kotta archive` landol, `kotta archive --close` zár.** Indok:

- Minden meglévő utasítás — a korábbi skill, a `.kotta/AGENTS.md` régi példányai más projektekben,
  a `formatApprove` kimenete („'kotta archive <change>' lands exactly this delta") — az igen után
  `kotta archive`-ot futtat. Ezekkel az új viselkedés a helyes dolgot teszi: landol és nyitva hagy.
  Egy új `kotta land` + „az archive zár" felállásban ugyanezek az utasítások zárnák a change-et —
  pontosan a hibát, amit javítunk.
- A CLI minden parancsa egy művelet-deklaráció vetülete; egy flag egy meglévő műveletet bővít, nem
  vezet be újat.
- A szó („archive") továbbra is „kész"-t sugall ott, ahol nincs kész semmi; ez nyitott kérdés a
  kapunál (a szabály node-jának Q1-e), a javaslatom mellette.

A `--close` egy még nem landolt, de jóváhagyott change-en előbb landol, azonos ellenőrzésekkel: így
a `kotta archive <x> --close` pontosan a mai viselkedés, ha valaki azt akarja (pl. egy
dokumentációs change-nél, ahol nincs mit implementálni).

## 2. A `landed_at` és az idempotencia

A nyugta (`approval.yaml`) kap egy `landed_at` mezőt és a landolt `approval_basis`-t (ugyanaz a
hash). A második `kotta archive` futás, ha a `model/` hash-e egyezik a landolt alappal, nem ír
semmit, sikerrel tér vissza, és kiírja, mikor landolt. A `kotta plan` egy landolt change-en a
jelentés tetején mondja ki ugyanezt (`landed_at` a frontmatterben), és a delta
elemzését ugyanúgy elvégzi.

Ha a `model/` a landolás után megváltozik: a nyugta alapja eltér, tehát a mai `APPROVAL_STALE`
szabály érvényes — új terv, új igen. Hogy ez ugyanabban a change-ben történhet-e (és akkor a
második landolás a különbséget viszi be), az a kapu Q2-je; a javaslatom: igen. Megvalósítási
megjegyzés: a landolás után a `model/` same-id másolatai egyeznek az elfogadott node-okkal; a
`plan` ezeket változatlanként kell kezelje, hogy egy második delta csak a valódi különbséget
mutassa.

## 3. Az OpenSpec saját archive-ja

Megnéztem az OpenSpec 1.13.1-et (`dist/core/archive.js`, `specs-apply.js`). Az `openspec archive`:

- a change `specs/` delta-it alkalmazza az `openspec/specs/**`-re; egy ADDED követelményt, amely már
  létezik, **elutasít** („ADDED failed … already exists"). `narrative: generated` mellett a Kotta
  landoláskor már legenerálta ezeket, tehát az OpenSpec archive-ja a legtöbb change-en hibával áll
  meg; ahol mégis lefut (MODIFIED), a change narratív szövegével írná felül a modellből generáltat.
- a kipipálatlan feladatokat interaktívan kérdezi, vagy `--yes` nélkül megtagadja.
- `--skip-specs` mellett csak mozgat.

Ezért a zárás a Kottáé (`--close`): a nyugtát ellenőrzi, a narratívát nem írja újra, és a
feladatokra figyelmeztet, nem kérdez. A dokumentáció megemlíti, hogy az `openspec archive
--skip-specs` ugyanazt a mozgatást végzi, a nyugta ellenőrzése nélkül.

## 4. A figyelmeztetés

A `tasks.md` sorai közül a `- [ ]` kezdetűek számítanak kipipálatlannak (ahogy az OpenSpec is
számolja). A figyelmeztetés kódja `UNFINISHED_TASKS`, a szövege a tételeket úgy sorolja, ahogy a
fájl írja; a `--json` eredményben `data.unfinishedTasks: string[]`. A kilépési kód nulla. Nincs
`tasks.md` → nincs figyelmeztetés. Az operátor elve („ne legyen erőszakos") és az egy-kapu elv
miatt nincs elutasítás és nincs kérdés.

## 5. Ami nem változik

- A kapu: egy, a tervezés végén; sem a landolás, sem a zárás nem kérdez újra.
- A bizonyíték-szűrő: egy nyitva maradt change `model/`-je az `openspec-change` osztályba esik, tehát
  a node-azonosítói ott sem számítanak bizonyítéknak — ahogy eddig sem.
- A már archivált change-ek a helyükön maradnak.
