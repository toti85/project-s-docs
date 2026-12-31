<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Időgép – olvasó API (v1)

`scripts/idogep.py`, függőségei ugyanitt. Az időpont ISO 8601 szöveg vagy datetime, kötelező időzónával. Az ablak (tol, ig], kimenet UTC. Hibás paraméter ValueError, ismeretlen ügy FileNotFoundError.

`osszefoglalo(tol, ig)` mintája a beadás körüli egy percben

```json
{"esemenyek":[{"tipus":"elkeszult","ugy":"lehetoseg-vadasz","cim":"Elkészült","valtozas":"Dark Factory BEADVA (Starfield: Submitted)","ido":"2026-12-20T04:45:23Z","bizonyitek":"ugyek/lehetoseg-vadasz/eredmenyek/dark-factory-eles3-20261219.md","fontossag":2,"seq":24}],"nyers":1,"kiszurt":0,"hibas_ugyek":[]}
```

Legfrissebb elöl. Típus és fontosság: elakadt 3, elkeszult 2, dontes 2 (kifejezett elfogadás vagy elutasítás), haladas 1. A szöveg naplókivonat, megjelenítés textContent-tel. A bizonyíték meglévő repórelatív jelentés vagy null. A seq az ügy naplósorszáma. A hibás naplók kimaradnak a számlálásból is.

`ugy_kulonbseg(ugy, t1, t2)` ugyanaz a négy kulcs csak erre az ügyre, továbbá `elotte` és `utana` (null, ha még nincs napló, különben objektum: allapot, kovetkezo_lepes, utolso_osszefoglalo szöveg vagy null, feladatok darabszám), `valtozott` az eltérő mezőnevek listája, ismeretlen kezdőállapotnál üres.

## Három elfogadási eset

- A fenti beadás a 24. bejegyzés. A jelentés a futást dokumentálja, a beadás forrása a napló.
- kozponti-uzenetsor #21, december 17. 19:10:19 UTC, elakadt. „Stabilitás: egyik rész sem élesedett”, stabilitas-20261217.md. Nem következtetünk későbbi élesítésre.
- lehetoseg-vadasz #2, december 14. 22:45:26 UTC, puszta feladatindítás. A nyers és kiszurt számláló nő, kártya nincs.

## Kézi címkék a mérés előtt

2026-12-13 07:00 → 12-20 07:00 UTC, a 6565695b állapota. Előrelépés = érdemi részeredmény vagy befejezés, akkor is, ha elfogadásra vár. Vegyes kimenetelnél a konkrét akadály elsőbbséget kap. Azonosítók a napló seq mezői.

| ügy | előrelépés | akadály | adminisztráció |
|---|---|---|---|
| lehetoseg-vadasz | 3–4,6,8–13,15–16,18,20,22–24 | 14,17,19,21 | 1,2,5,7 |
| kozponti-uzenetsor | 16–19,22–23 | 20–21 | – |
| fly-for-eggs | 2 | – | – |
| fly-for-lucky-blocks | 2–3 | – | 1 |
| mentes-1204-meretnovekedes-tagok | 23 | – | – |
| metaculus-bot | 11–17 | – | – |
| my-cake-factory | 2–9 | – | 1 |
| roblox-studio-in-this-town | 8–11 | – | – |
| save-eggs-black-hole | 2 | – | 1 |
| snipe-eggs | 2 | – | 1 |

## Eredmény és korlátok

A tíz ügyből 61 naplóbejegyzés → 53 kártya (8 kiszűrve, 13,1%). A kézi csoportokkal 47/47 előrelépés, 6/6 akadály és 8/8 adminisztratív esemény egyezett. A szabályok ugyanazon példák ismeretében születtek, ez illeszkedési próba. A befejezés és a részeredmény közti különbséget külön nem címkéztük. A 24 óra 7 → 7 kártyát adott. A 393 napló beolvasása és a 24 órás összesítés tíz egymást követő hívással 119 ms medián, 141 ms maximum volt a munkafában, hálózat és böngésző nélkül.

A nézet kizárólag az ügynaplókat olvassa. A szöveges címke heurisztika, egy korábbi akadály később megoldódhatott. A döntésről a rögzített elfogadást vagy elutasítást mutatjuk, a későbbi eredménnyel való okozati kapcsolatot nem állítjuk. A pillanatkép rövidített, szűrt mezőket hasonlít össze. A hibajelzés olvasási és naplósorrend-hibákra szolgál, teljes integritásvizsgálatra az ugynaplo.ellenoriz való.

## Ügyenkénti történetek

A fenti összesítőminta mellett az összefoglalóban új kulcs a `tortenetek`. A különbségnézet változatlan. Minden érdemi esemény pontosan egy történethez tartozik. Az ügyek a legutóbbi esemény szerint csökkenő sorrendben jönnek.

- `ugy`, `darab` az azonosító és az ablakbeli érdemi események száma.
- `legutobbi` a teljes legújabb esemény, `lanc` az összes esemény időrendben, a legutóbbival együtt.
- `legsulyosabb` a legmagasabb fontosságú esemény típusa, holtversenyben a frissebbé. Történeti adat. Egy ügyben több munka futhat, ezért későbbi sikerből nem következik a korábbi akadály feloldása.

## Mérföldkövek

A történet `merfoldkovek` listája időrendi. Minden tétel mezői `seq`, `ido`, `cim`, `bizonyitek`, `tol`, `ig`. Itt az utolsó két mező egymástól független időpontok helyett a jelentés első és utolsó kiemelendő sorának száma (1-től, mindkettő beleértve). A panel adaptere a repórelatív bizonyíték mellett a fájlkezelőnek átadható `fajl` útvonalat is elküldi. A fájlnézet a kijelölt sorokat a teljes dokumentum felett ismétli meg.

Új jelentésben az esemény naplósorszámával egy önálló sorban lehet mérföldkövet rögzíteni. Például a 42. esemény saját jelentésében:

```md
**Mérföldkő #42:** Mind a négy szakasz átment az ellenőrzésen.
```

A mondatot a jelentés szerzője igazolja. A motor a szöveg jelenlétét és az esemény kapcsolatát ellenőrzi. Azonos sorszámhoz több jelölés, 140 karakternél hosszabb vagy kitakarást igénylő szöveg esetén nincs állomás. A jelölőt kódpéldában sem szabad az adott sorszámmal megismételni, a felismerés soralapú.

Régi jelentésekhez a `scripts/idogep_merfoldkovek.json` hat kézzel ellenőrzött kivonatot tartalmaz. Kulcsuk ügyazonosító és naplósorszám. A motor ellenőrzi a fájlnevet és a megadott sorok SHA-256 lenyomatát (UTF-8, LF elválasztó, záró sortörés nélkül). Eltérés esetén az állomás eltűnik, a naplóesemény megmarad. A kijelölt sorok változatlansága nem igazolja a teljes jelentés tartalmát. A fájlnézethez igazodva csak legfeljebb 400 000 bájtos UTF-8 szöveg jöhet szóba. A megnyitáskor a fájl akkori tartalma látszik.

A 2026-12-20 07:00 UTC előtti 72 órában a lehetoseg-vadasz 11 eseményéből a 17., 19., 23. és 24. kapott állomást. Az első futásban az egyetlen elkészült szakasz sem ment át a gyár kapuján. A harmadik futás eredménye és a beadás ugyanazon jelentés két külön részével igazolható.

## Közben a rendszerben (az ügynaplón kívüli források)

A `/cc/api/idogep` válaszának `kozben` listája (`mcp/cc_adat._idogep_kozben`) az ügynapló-történetektől független, a motorhoz nem nyúl. Minden sor: `forras`, `forras_id`, `ido`, `cim`, `valtozas`, `hiv` (hová visz a koppintás). Az ablak itt is (tol, ig]. Forrásonként külön hibatűrés.

| `forras` | `forras_id` | Mi kerül be | `hiv` |
|---|---|---|---|
| `elesites` | címke vagy commit | a kapu naplója (`elesites.jsonl`) és az `elozo-kozvetlen-*` címkék | `#/elesites` |
| `uzenetsor` | szálazonosító | a szál utolsó üzenete az ablakban | `#/beszelgetesek` |
| `szoba` | szobanév | a szoba utolsó tevékenysége (létrehozás, kör kezdete vagy vége) az ablakban; `allapot`, `megallt`, `korok`, `korplafon`; a cím a cél eleje | `#/szobajelentes/<név>` – a `scripts/szoba_jelentes.py` zárójelentése (`/cc/api/szoba_jelentes?nev=`) |
| `psx` | feladatazonosító | az **ügyhöz nem kötött** feladat (a kulcsa nem `ugy:<ügy>:…`), ha az utolsó eseménye az ablakban van; az ügyhöz kötött feladat az ügynaplóban már szerepel | `#/feladat/<id>` |

### Gyorsítótár és érvényesség

Időalapú (TTL) gyorsítótár ebben a blokkban nincs. Minden tárolt érték **lenyomathoz** kötött (`cc_adat.fajl_jel`: a forrásfájl `mtime_ns`, mérete, inode-ja és ctime_ns értéke; `jel_tar`): a tárolt érték pontosan addig él, amíg a lenyomat azonos, a lenyomatot minden kérés újra lekéri.

| Mit | Érvényességi feltétel (ami változáskor azonnal érvénytelenít) |
|---|---|
| ügynevek (`_ugy_cimek`) | ügyenként az `ugyek/<ügy>/allapot.json` lenyomata |
| üzenetsor-szálak (`_idogep_szalak`) | az `uzenetsor.sqlite3` és a `-wal` napló lenyomata (minden véglegesített írás legalább az egyiket módosítja) |
| élesítési címkék (`_idogep_cimkek`) | a közös git-könyvtár `refs/tags` mappájának és `packed-refs` fájljának lenyomata; ha a git-könyvtár nem oldható fel, minden kérés közvetlenül olvas |
| szobák (`cc_szoba.idogep_sorok`) | szobánként az `allapot.json` lenyomata (a Szoba atomikusan cseréli → új inode) |
| psx-feladatok (`_idogep_feladatok`) | feladatonként az `events.jsonl` (mtime, ctime, méret, inode) – a meglévő feladatindex; előszűrés: az ablak kezdete (−2 mp) előtti mtime és ctime esetén kimarad a fájl |

Biztonsági szabály (`jel_friss`): az utóbbi 2 másodpercben módosult forrás értéke **nem tárolódik**, mert egy azonos órajelre eső, azonos méretű helyben-írás nem látszana a lenyomaton. Az `elesites.jsonl` gyorsítótár nélkül, minden kérésnél olvasódik. A futó psx-feladat kivonata minden kérésnél újraszámolódik.

Az átmeneti SQLite-hibát és az üres git-eredményt nem tároljuk. A „Közben” blokkban a három legfrissebb sor után az összes többi lenyitható. Az üzenetsor legutóbbi 100 szála és a legutóbbi 40 `elo-*` vagy `elozo-*` címke kerülhet be. A psx előszűrése a szerver órájával írt eseményeket feltételezi. A szoba futtatózárját itt nem vizsgáljuk. Nyitott körnél csak az indulását jelezzük, a zárójelentés ellenőrzi a megszakadást.

### Régi ügynaplók kihagyása

Az összesítés legfeljebb 4096 teljesen végigolvasott és ellenőrzött napló utolsó eseményidejét jegyzi meg. Ha ez az idő legfeljebb az ablak kezdete, a következő kérés átugorhatja a naplót. Ehhez az eszköz, inode, méret, mtime_ns és ctime_ns értékének olvasás előtt, után és újrafelhasználáskor egyeznie kell. Két másodpercen belüli módosítás, hiányos olvasás vagy egyetlen ügy különbségnézete esetén mindig a naplóból dolgozunk. A történetek, bizonyítékok és mérföldkövek minden kérésnél újra elkészülnek.
