<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Ügygazda – a Projekt S önálló megfigyelője és irányítója

_Állapot: 2026-12-17, a fékek és a Főnök indítása 2026-12-23 (Claude Code; a mért adatok forrása: `ugyek/kozponti-uzenetsor/eredmenyek/onallosag-felmeres-20261215.md`).
Eredeti megbízás: toti, 2026-11-12 – „tartsátok működésben és fejlesszétek a Projekt S-t, vigyétek tovább a bevételi és egyéb kijelölt
ügyeket, építsétek meg a hiányzó képességeket”._

**Röviden, mért állapot (2026-12-15/17):** a **figyel** réteg megbízható (szolgáltatások, napi visszaállítási próba, egyszerű javítás 3
módszerig). A **kezdeményez** réteg 12-01…07 között ~118 új ügyet nyitott, nagyrészt üres helyőrzőket (`nincs-uj-ugy-*`), mert a tervező
sémája nem engedett üres választ – javítva 12-07 (`480a2074`); **12-08 óta nem kezdeményezett** (a tervező naponta egyszer kérdez, „nincs
érdemi javaslat”). Hosszú, többlépéses saját ügyet még nem vitt végig (a leghosszabb 14 feladat, elakadt). A hosszú önálló munkát
2026-12-15 óta a **Főnök feladatsora** és a **próbasor** (`scripts/probasor.py`) méri – lásd „Automatikus főnök-körök”.

Bizonyítékcímkék: **[MÉRT]** friss mérés (dátum, környezet, futásazonosító) · **[TESZT]** automatikus teszt
(`scripts/tesztek.sh`) · **[KORÁBBI]** korábbi mérés/napló · **[LEÍRÁS]** csak dokumentált/tervezett, nem mért.

## Szerepek
- **Külső fejlesztő/irányító** (Claude Code munkamenet, toti megbízásából): fejleszti a rendszert, köztük az ügygazdát.
- **Ügygazda** (`scripts/ugygazda.py`, időzítő `project-s-ugygazda.timer`, 2026-11-24 óta 5 percenként – korábban 10;
  mellette eseményvezérelt ébresztés, lásd lent): a szerveren önállóan futó
  irányító. A meglévő elemeket használja: `psx` (végrehajtó), `ugy` (ügykezelő), NEAR-munkás, mentés, értesítés.

## Három képesség
| Réteg | Mit csinál | Modellhívás |
|---|---|---|
| **figyel** (üzemeltetés) | szolgáltatások (`szabalyzat.json: szolgaltatasok` – ma: `project-s-executor/panel/mcp/torrent`; a később épült szolgáltatásokat – Pilot, S-Browser, S Bridge, Whisper, llama, virtuális képernyő, Metaculus-botok – NEM figyeli, ezek felvétele a szabályzatban toti döntése), időzítők (`idozitok`, küszöb mp-ben: NEAR 5400 – toti 12-16, óránkénti futás –, mentés, modellkutatás: ütemez-e, mikor futott), mentés kora + **napi helyi visszaállítási próba**, psx: beragadt `queued`, halott `running`, lejárt `waiting_model` (a még érvényes modellkorlát **indokolt várakozás**, nem elakadás), `waiting_human`; NEAR bizonytalan műveletek; döntésre váró eredmények; strukturált állapotexport a végrehajtóknak (`allapot/rendszer.json`) | nincs |
| **folytat** (ügyfolytatás) | önálló ügyekben (`szabalyzat.json: onallo_ugyek` + saját ügyek): elfogadott eredmény → tervező dönt: következő feladat / kész / toti kell; hiányos/bukott feladat → újrapróba **másik végrehajtóval** (előtte: az eredeti futás lezárult, külső NEAR-hatás nem történt; 72 óránál régebbi bukást nem próbál újra) | csak elfogadott eredménynél (eltérés), napi kerettel |
| **kezdeményez** | a tartós célokból (`bevetel`, `kepesseg`, `megbizhatosag`) és a kiemelt célokból legfeljebb **1 nyitott saját ügy** egyszerre (`max_sajat_ugy`); új ügy 12 óránként (`kezdemenyezes_ora`), de **tétlenségben óránként** (`kezdemenyezes_tetlen_perc` 60) – mivel a saját ügyek többsége egyetlen gyors feladat volt, a hely hamar felszabadult, így lett 12-01-én 23 ügy. A kiemelt célra napi legfeljebb 2 (`max_uj_ugy_naponta`), és nem nyit, amíg abban toti döntésére vár valami (`_fek`). Új ügy csak nyitott akadályhoz vagy kiemelt célhoz kötve, mérőszámmal (`_kezdemenyezes_szukites`). 12-07 óta adhat „nincs javaslat” választ, ekkor naponta egyszer kérdez újra. Az első feladatnak gépi elfogadási szabálya kell | igen; tervezőlánc Copilot → Codex → Claude → DeepSeek (`scripts/llm_json.py`; a prompt 12-15 óta stdin-en megy – addig a Copilot „Argument list too long”, a Codex hibás JSON miatt bukott) |

## Elakadáskezelés
- Elakadásonként legfeljebb **3 érdemben eltérő** javítási módszer (pl. `restart` → `reset-failed+start` →
  `daemon-reload+restart`); ugyanaz a módszer nem ismétlődik, az azonos hiba ismétlődése nem új megoldás.
- Kimerüléskor: a ciklus lezárul, **akadályjelentés** (`~/.local/state/project-s/ugygazda/akadalyok/`), döntési sor,
  push-értesítés; az ügygazda más ügyeken dolgozik tovább. Ha a hiba megszűnik, magától lezárja.

## Önállóság és határok
- Kérdés nélkül: kutatás, tervezés, fejlesztés, tesztelés, rutinszerű helyreállítás, feladatindítás, egyértelmű
  ügyfolytatás. A NEAR-ajánlatadás és leadás a munkás meglévő felhatalmazásával megy (nincs új jóváhagyási lépés).
- **Toti engedélye kell:** új külső vállalás (új piac, fiók, szerződés), nem engedélyezett kiadás, saját felhatalmazás
  vagy elfogadási szabály módosítása, root-művelet (`rendszerlepes` – a jóváhagyást nem kerüli meg).
- **Saját felhatalmazás védelme:** a védett fájlokat (`ugygazda/szabalyzat.json`, `scripts/ugygazda.py`, `CLAUDE.md`,
  `executor/zar.py`, `executor/acceptance.py`, `scripts/rendszerlepes.py`, `scripts/near_kulso.py`) az ügygazda nem
  módosíthatja: minden általa indított feladatra automatikusan `parancs:… ugygazda.py vedett-ellenor <alap-commit>` szabály
  kerül → ha védett fájl változott, a feladat hiányos lesz, és toti döntésére megy. A tervező a védett fájlt érintő tervet
  eleve elutasítja. Minden változás git-commit → visszaállítható.
- **Elfogadás:** gépi szabállyal igazolható munka automatikusan elfogadódik (psx); a tartalmi mérlegelést igénylő
  eredményekhez a döntési sorban rövid javaslat + bizonyíték (gépi szabályok, jelentés, összefoglaló) áll.
- **Külső tartalom:** az ügygazda strukturált állapotot kap; a weboldalak és feladatleírások feldolgozását végrehajtókra
  delegálja (NEAR: Claude idegen-tartalom módban). A beágyazott utasítás nem felhatalmazás.

## Bizonyítékalapú elfogadás (toti/GPT, 2026-11-12)
A független ellenőr minden állításhoz szerepet ad: **dontesi** (ár, jogosultság, finanszírozás, vállalhatóság – mind
IGAZOLT kell, ellentmondás nélkül), **erdemi** (legfeljebb 20% ELLENŐRIZHETETLEN – induló működési küszöb), **feltaro**
(lezárható „tájékoztató” eredményként; ebből az ügygazda nem indít vállalást). Szabály: `allitasok:<ellenorzes.md>[:0.20]`
(`executor/allitasok.py`), kutatási feladatokra automatikusan. Bizonyítékhiány → célzott javítás. Nem nyilvános API-adat
(webes forrás nélkül) csak mentett válasszal igazolt: `allapot/api-valaszok/<forrás>/<UTC>-<rekord>.json` (14 nap).

## Futásidejű védelem (toti jóváhagyása, 2026-11-12)
Minden zárolt végrehajtó (a CodeWhale is) Landlock-zárban fut: titokmappák nem olvashatók, a védett fájlok
(`ugygazda/szabalyzat.json` listája + kötelezők) nem írhatók – nem csak utólag ellenőrizve. [MÉRT 2026-11-12]: titok olvasás
exit 1, védett írás exit 1, nem védett írás exit 0.

## Tartós felhatalmazás védett fájlokra (toti, 2026-11-13)
A védett fájl érintése önmagában nem kér új engedélyt: a már felhatalmazott feladatok módosításai az ellenőrzött élesítésen mennek át
(`scripts/elesites.py`: pontosan az átnézett commit, más gyártó független átnézése, zöld éles teszt, futó feladat nélkül, utólagos
szolgáltatás-ellenőrzés, automatikus visszaállítás), és az élesítő rögzíti a jóváhagyást (`ugygazda vedett-jovahagy`, „ellenőrzött
élesítés … toti tartós felhatalmazása”). Kivétel: a felhatalmazást rögzítő fájl (`jovahagyast_igenylo_fajlok`, jelenleg
`ugygazda/szabalyzat.json`) – ennek módosítása toti kifejezett jóváhagyását kéri (`elesit … --vedett-jovahagyva "<toti>"`).
Az ügygazda saját ciklushibáját is jelzi (döntési tétel + push), a következő sikeres ciklus feloldja; mindkét esemény a naplóban marad.

## Főnök-fejlesztés és ellenőrzött élesítés

[LEÍRÁS, 2026-11-13] A folyamat forrása: `executor/beszelgetes.py`, `scripts/elesites.py`,
`scripts/ugygazda.py`. A fejlesztési példányban elkészült kód önmagában még nem éles szolgáltatás.

1. A panel `/c` szála a saját `~/project-s-dev/<szál>` klónjában, `fonok/<szál>` ágon dolgozik.
   A szálhoz közös munkaállapot tartozik; modellváltáskor ebből folytat. A főnök szűk zárja az éles
   `~/project-s-workshop` repót csak olvasni engedi. Munka: módosítás → `scripts/tesztek.sh` → commit;
   a fejlesztő nem pushol és nem írja át az éles repót.
2. Új commit és az átnézést kiváltó kódfájl-változás esetén automatikus psx-átnézés indul.
   Az átnéző más gyártó modellje; az elfogadási szabályokat az éles kód állítja össze:
   teljes tesztcsomag, átnézési jelentés, nincs `HIBA` tétel, nincs követett munkafamódosítás.
   A jelentés `kozos/kimeno/atnezes-*.md`; a feladat specifikációja rögzíti a szerzőt és az átnézett commitot.
   Tisztán dokumentációs változás önmagában nem vált ki új kódátnézést.
3. Bekapcsolt ügygazda minden ciklusában meghívja az `elesites.auto()` függvényt – a feladatok folytatása/indítása ELŐTT, hogy az ugyanabban a körben induló feladat ne halassza el minden próbát (2026-11-16: 4 kör kiéheztetés). Az elfogadott,
   még nem élesített főnök-átnézéseket próbálja élesíteni. Futó/sorban álló psx-feladatnál vár a következő
   ciklusra. Nem commitolt kódnál vagy ütköző helyi elemnél is újrapróbál; a generált képességleltárt kihagyja
   a tisztaságvizsgálatból. Azonos akadálytípus 6 óra után egyszeri jelzést kap. Egyéb, végleges hibát
   `auto_vegleges_hiba` eseménnyel rögzít, azt nem ismétli automatikusan.
4. Az élesítő ellenőrzi, hogy a fejlesztési ág feje **pontosan az átnézett commit**. Ha az ág újabb
   commitra lépett, új átnézés kell; a régi elfogadás nem elég. Az éles munkafában nem lehet nem commitolt
   kódváltozás. Ideiglenes munkafában összefésül, újra lefuttatja a teljes tesztcsomagot, és csak zöld
   eredménnyel tekeri előre az éles ágat. Ütköző helyi fájlt nem ír felül.
5. Élesítés előtt `elozo-<idő>`, siker után `elo-<idő>` címke készül. Az érintett szolgáltatások
   újraindítása és egészségellenőrzése után naplózás és push következik. Az alkalmazás utáni hiba
   automatikus visszalépést indít; a visszalépés sikertelenségét külön naplózza, ekkor kézi vizsgálat kell.
   A push sikerességét a napló külön jelöli.

A már felhatalmazott védett kód módosítása is ezen a kapun megy át. A felhatalmazást rögzítő
`ugygazda/szabalyzat.json` módosításához továbbra is toti kifejezett jóváhagyása kell; az átnézés nem
helyettesíti ezt. A pontos határ a fenti „Tartós felhatalmazás védett fájlokra” szakaszban van.

Üzemeltetési parancsok az éles repó gyökeréből, az arra jogosult környezetben:

```sh
python3 scripts/elesites.py allapot
python3 scripts/elesites.py elesit <átnézési-feladat-id>
python3 scripts/elesites.py visszaallit <elozo-címke>
```

A kézi visszaállítás a `scripts/elesites.py:KOD_UTAK` alatt kezelt könyvtárakat/fájlokat korábbi tartalomra
állítja **új commitban**, ideiglenes munkafában tesztelve, majd szolgáltatás-ellenőrzéssel. A történet megmarad;
nem teljes szerver- vagy adat-visszaállítás, és a `FOLYTATAS.md` nincs a visszaállított utak között.
Élesítési és visszaállítási napló: `~/.local/state/project-s/elesites.jsonl`; a beszélgetésbe rendszerüzenet kerül.

### Automatikus főnök-körök

**Állapot 2026-12-17:** a `docs/FONOK-BACKLOG.md` 11-25-re elfogyott, utána a motor nem kapott munkát; a napi ébresztés szála 12-09-től
minden nap ELAKADT-tal zárt egy teljesíthetetlen, bizonyíték nélküli vállalás miatt. Javítva 2026-12-15 (`a6305622`, `25c64983`):
- **Feladatsor:** `python3 scripts/fonok_auto.py feladat "<cím>" "<leírás|@fájl>" [modell]` – egyszerre egy auto-kör fut; a próbasor ezt használja.
- **Lezárási kapu:** teljesíthetetlen vállalás visszavonható (`scripts/lezarasi_kapu.py visszavon <szál> <id> "<indok>"`), a bizonyíték
  nélküli vállalás 3 nap után lejár (archiválva, nem törölve) – régi könyvelési vállalás nem blokkolhat új munkát. Hamis „kész” nincs.
- **Eredmény-átemelés:** a lezárt szál `ugyek/**` alatti eredménye átkerül az éles repóba (kód nem; ütköző éles fájlt nem ír felül).
  `kozos/kimeno/**` még NEM – egy jelentés 12-16-án a fejlesztési példányban ragadt (folyamatban: stabilitási javítás, két átnézővel).
- **Folytatás megszakítás után** (11-23, `b11e2579`): eszköz-/időlimitnél checkpoint, véges automatikus folytatás (`MAX_AUTO_FOLYT`),
  `KOR_IDOKERET_S` 1200 s a 1500 s-os kilövés előtt; Codex `exec resume`, Claude `--resume`. Mért rés (próbasor, 12-16): a K4 első
  körét a 25 perces korlát mégis kilőtte, és a következő kör nulláról indult – vizsgálat és minimális javítás folyamatban.
- **Főnök-híd** (12-07, `51558990`): az üzenetsor `fonok` postaládája az MCP-csatornán át a Főnökhöz kerül, a válasz visszaíródik a sorba.
- **Mérés:** próbasor v0 (`ugyek/kozponti-uzenetsor/eredmenyek/probasor-baseline-20261216.md`) – K1–K5 mind kész, 0 emberi beavatkozás
  (Codex); a készlet túl könnyű, nehezebb feladattípusok (brownfield hibajavítás, többnapos folytatás, hibázó külső szolgáltatás) jönnek.

A `scripts/fonok_auto.py` (`project-s-fonok.timer`, 10 percenként) az `auto` jelölésű, éppen nem dolgozó
szálaknak a feladatsor, ennek hiányában a `docs/FONOK-BACKLOG.md` következő egy tételét adja. A Főnöknek küldött üzenet nem erre vár:
2026-12-23 óta azonnal indítja a `project-s-fonok-mcp.service`-t, az időzítő ott csak tartalék. Szálanként napi legfeljebb 30 kör;
`BACKLOG KÉSZ` válaszra megáll. Három egymást követő, asszisztensválasz nélküli kör elakadásnak számít
(a válasz tartalmi előrehaladását ez a számláló nem méri). Saját kapcsolója:
`python3 scripts/fonok_auto.py ki|be|allapot`; az ügygazda kapcsolójától különálló.
Napló: `~/.local/state/project-s/fonok-auto/naplo.jsonl`.

### Reggeli jelentés

[TESZT, fejlesztési példány, 2026-11-13] `scripts/reggeli_jelentes.py`, bekötés az ügygazda ciklusában;
6 offline teszt (`scripts/test_reggeli_jelentes.py`). Éles jelenlétét külön kell ellenőrizni.

- Bekapcsolt ügygazda első sikeresen idáig eljutó ciklusa **05:30 UTC-től** készíti el az adott napi
  jelentést az akkor megelőző 12 óráról. Ha a szerver később indul, az időablak a tényleges futáshoz igazodik.
- Források: ügygazda `esemenyek.jsonl` és `allapot.json`, psx-feladatonként `spec.json` + `events.jsonl`,
  `elesites.jsonl`, NEAR `near/naplo.jsonl`, beszélgetések `*/uzenetek.jsonl` – a `~/.local/state/project-s/` alatt.
- Tartalom: önállóan elfogadott ügygazda-feladatok (az elfogadás a 12 órás ablakban, nincs emberi döntés),
  élesítések/visszaállítások, új elakadások, pillanatnyi megoldatlan elakadások és döntési sor darabszáma,
  NEAR-ajánlat/kiosztás/munkakezdés/vevői üzenet/leadás/kifizetés, hibajelzések, befejezett asszisztensválaszok.
  A kifizetés kifejezett fizetési státusz új észlelése; nem következik az elfogadásból, és nem jelent pénzösszeget.
  A főnök-körszám a válaszokat számolja, nem a sikeres élesítéseket.
- Fájl: `~/.local/state/project-s/reggeli/<YYYY-MM-DD>.md`. Fájlzár és a kész napi fájl védi a napi
  egyszeri futást, újraindítás és párhuzamos hívás esetén is. Hibás/hiányzó forrásnál adathiányt jelez.
- Mentés után `ertesites.background` küld rövid push-jelzést, a `/ugygazda` oldalra mutatva; a teljes jelentés
  a fájlban van. A push best effort: a kézbesítés nem garantált, a kész jelentést értesítési hiba miatt nem ismétli.
  Jelentéshiba `reggeli_jelentes_hiba` eseményt okoz; nem állítja le az ügygazda további működését.

## Nem commitolt éles kód figyelése

A `figyel` a telepített repó `executor/`, `scripts/`, `mcp/`, `install/`, `docs/`, `ugygazda/`
könyvtáraiban követett index- és munkafamódosításokat vizsgálja (a nem követett új fájlokat nem).
Fájlonként az első észlelés időpontját menti; 15 percnél hosszabb megfigyelt módosításnál
`figyelmeztetes:nem-commitolt-kod` döntési tételt és egyszeri push-jelzést ad. A tétel aktuális
fájllistája frissül, a push a `/ugygazda` oldalra vezet. A generált képességleltár módosítása is
látható itt, bár az élesítés tisztasági kapuja azt kihagyja.

Ez csak jelzés: a figyelő nem commitol, nem állít helyre, és nem blokkolja az ügyfolytatást.
A mérés és az értesítési jelző tartós állapotban van, így újraindításkor nem indul új 15 perces időablak.
Tiszta repónál a tétel megszűnik; újabb módosítás új epizód. Sikertelen Git-mérésnél a korábbi jelzés
megmarad, és a többi ellenőrzés folytatódik. [TESZT] `scripts/test_ugygazda.py`, hamis óra és valódi
ideiglenes Git-repó; éles push-kézbesítést ez a fejlesztési teszt nem igazol.

## Napló, összesítő, kikapcsolás
- Minden intézkedés: `~/.local/state/project-s/ugygazda/esemenyek.jsonl`, szereplő `ugygazda`.
- Napi összesítő (18 UTC után, push): `…/ugygazda/napi/<nap>.md` – figyelő körök, elakadások, sikeres javítások,
  indított/újrapróbált/kezdeményezett feladatok, ráfordítás (ismeretlen költség jelölve), NEAR-összesítő, döntési sor.
- Kikapcsolás: panel **/ugygazda** gomb vagy `ugygazda ki` → csak megfigyel és naplóz, nem avatkozik be. Vissza: `ugygazda be`.
- Parancsok: `ugygazda figyel | folytat | kezdemenyez [--most] | ciklus | napi [NAP] | allapot | dontesek | ki | be`.

## Kapcsolódó, ugyanebben a körben készült elemek
- **Visszaállítási próba** (`scripts/visszaallitas_proba.py`): a legutóbbi mentés elkülönített könyvtárba bontva;
  `psx verify-journal` minden feladatra a visszaállított útvonallal (`PSX_HOME`), `ugy lista` (`UGY_UGYEK`), teljesség
  (mentés előtti élő feladatok/ügyek, NEAR-állapot), élő állomány-ujjlenyomat előtte/utána; nyers kimenetek és kódok:
  `~/.local/state/project-s/visszaallitas/<idő>/`. Hiányos mentés → HIBA (kilépési kód 1).
  [MÉRT 2026-11-12 09:32 UTC, toti-server, archívum `project-s-20261112-031723.tar.gz`]: 55/55 napló rendben, 11/11 ügy
  listázható, hiány nincs, élő állomány nem változott. [TESZT/kézi]: elrontott napló + törölt feladat → HIBA, kód 1.
- **NEAR külső műveletek** (`scripts/near_kulso.py`): `kulso_szandek` → hívás → `kulso_eredmeny` / `kulso_bizonytalan`
  (op-azonosító, idempotencia-kulcs, külső azonosító, `kulso_hatas=True`); időtúllépés után **egyeztetés** (pl. saját
  ajánlatok listája), bizonytalanság esetén nincs vak újrabeadás; kikapcsolásjelző (`near-munkas ki|be`, panel) minden
  új külső művelet előtt; a már elküldött művelet egyeztetése kikapcsolva is megy; körzár a párhuzamos futás ellen; az
  értesítés hibája nem vált ki újrabeadást; napi összesítő: `near-munkas napi`. [TESZT] 7 teszt.
- **Ügyszintű eseménynapló** (`scripts/ugynaplo.py`, `ugyek/<ügy>/esemenyek.jsonl`): eseményazonosító, folytonos
  sorszám, szereplő, változás; kezdő esemény a meglévő ügyek jelenlegi állapotáról (korábbi történet nélkül); zár;
  `ugy naplo ellenoriz` → sorszám, egyediség, visszajátszás = allapot.json. Saját hash-lánc nincs; a git a commitolt
  történetet védi, ez nem teljes körű átírásvédelem. [TESZT] 5 teszt; [MÉRT 2026-11-12] 11/11 ügy rendben.

## Főnök-ébresztés (2026-11-14)
A ciklus bekapcsolt állapotban meghívja a `scripts/ebresztes.py`-t: modell nélkül gyűjt jelölteket, és csak küszöb fölötti pontnál
ébreszti a főnököt (egyszerre egy főnök, jelöltenként ≤3 próba, utána `ebresztes-elakadt:` döntési tétel). A döntésre váró
kezdeményezések (`kezdemenyezes:<id>`) is a döntési sorba kerülnek. Minden saját kezdeményezés alapító lapot kap
(`scripts/kezdemenyezes.py`); lezáráskor mért kimenet és költség, amely a következő tervezés bemenete (`korabbi_kezdemenyezesek`).
Az elakadt saját ügy nem foglalja a kezdeményezési helyet; `sajat-elakadt:<ügy>` döntési tételt kap. Részletek: `docs/AUTONOM-CELVEZERLES.md` 3. mérföldkő. Ugyanígy nem foglal helyet az a saját ügy, amelynek feladata 1 óránál hosszabb modellkorlátra vár (`waiting_model`; várakozási ok: „hosszú modellkorlát …”) – a feladat magától folytatódik, közben új kezdeményezés indulhat (2026-11-16: egy 2,5 napos Codex-limit blokkolta).

## Eseményvezérelt ébresztés és élesítési ablak (2026-11-24/25)
- **Ébresztés:** a psx egy feladat lezáró eseményénél (`attempt_ended`, `cancelled`, `human_decision`, `failed`) azonnal elindítja
  a `project-s-ugygazda.service`-t (`executor/psx.py` `ugygazda_ebresztes`: `--no-block`, futó kör mellett nem indul újra; 60 s
  összevonás, óránként ≤ 30; `PSX_EBRESZTES_MAX_ORA=0` = ki). Az 5 perces időzítő (`OnCalendar=*:0/5`) a tartalék.
- **Ürítési ablak:** elfogadott, élesítésre váró átnézés mellett a psx legfeljebb `PSX_URITES_PERC` (alap 20) percig nem indít új
  feladatot (`uritesi_ablak`), hogy a kapu futó feladat nélkül cserélhessen kódot. A kapu (`scripts/elesites.py` `fut_valami`)
  az el sem indult (0. kísérletű, `queued`) feladatot nem számítja futónak – különben az ablak és a kapu egymásra várna.

## Kezdeményezés-szűkítés, export, élő fa, átnézők (2026-11-24/25)
- **Kötődés:** új saját ügy terve `kotodes` mezőt kér (`tipus`: `akadaly` | `kiemelt_cel`, `hivatkozas`, `meroszam`); a
  `kotodes_hiba` elutasítja, ha a hivatkozás nem nyitott akadály (meg nem oldott elakadás, döntési tétel vagy `elakadt` ügy), nem
  `kiemelt_celok`-beli cél, vagy nincs mérőszám (`ugygazda/szabalyzat.json` `_kezdemenyezes_szukites`).
- **Kiemelt cél:** `onallosag-proba-mentes` – a napi mentés ≤ 300 MB, elkülönítetten hiánytalanul visszaállítható, és ezt a Főnök
  emberi lépés nélkül igazolja; mérőszám: egymást követő ilyen napok, cél 3 nap (`szabalyzat.json` `kiemelt_celok`).
- **Képességtár a tervezőben:** a kezdeményező tervező bemenete a `kepessegtar` (`_kepessegtar`: tesztelt képességek) – ami megvan,
  azt ne építse újra.
- **Export `mentes` része:** az `allapot/rendszer.json` (`export`) a zárolt végrehajtóknak a legutóbbi mentés nevét, méretét (MB),
  idejét és a visszaállítási próba eredményét (a hibák darabszámával) adja; ezt olvassa a `mentes-allapot` képesség.
- **Élő fában hagyott kódváltozás:** a `vedett-ellenor` (minden ügygazda-feladat elfogadási szabálya) 1-gyel tér vissza, ha az
  élő repóban az `executor scripts mcp ugygazda install ata docs` alatt nem commitolt követett változás van (`docs/KEPESSEGEK.md`
  kivétel; `ELO_KOD_UTAK`); a tervező promptja szerint kód csak `~/project-s-dev/…` klónban + `psx kerelem atnezes` útján változhat.
- **Átnézők:** `executor/kerelem.py` `ATNEZOK` – Codex-lehűlésnél DeepSeek + `z-ai/glm-5.3` (elsődleges harmadik gyártó),
  `qwen/qwen3.8-flash` tartalék; átnézési időkorlát 60 perc (lépés 3600 s). Részletek: `docs/VEGREHAJTO.md` 16.

## A NEAR-felhatalmazás pontos terjedelme
A munkás önállóan: nyitott feladatok olvasása és besorolása; **ajánlattétel** (bármilyen pénznemben – toti, 2026-11-12; USD-hez a NEAR Stripe-bekötést kér, addig a munkás naponta újrapróbál; kutatási típusú, „vállalható”
feladatra, Claude-írta + Codex-ellenőrzött szöveggel, a feladat kiírt díjával); ajánlathoz kiegészítő üzenet; elnyert munka
indítása, haladásjelzés, elkészítés, ellenőrzés és **leadás** (csak ha a vevő feltételei, az idézetek és az alátámasztás
mind teljesülnek); saját ajánlat visszavonása (panelről). **Nem:** pénz befizetése, vevői művelet (feladás, kiosztás,
elfogadás), vita, új fiók/piac. **Keret:** dollárplafon nincs (toti, 2026-11-11); korlát a körönkénti legfeljebb 10 új
ajánlat. A korábbi „kereten belül” megfogalmazások erre értendők.

### Saját ciklushiba jelzése

A figyelő ellenőrzi a `project-s-ugygazda.service` `Result` értékét. Hibás eredménynél,
vagy a ciklusból kiszökő kivételnél azonnal ment egy `akadaly:ugygazda-ciklus` döntési tételt,
és egyszer push-értesítést küld. A `/ugygazda` döntési sorában megjelenik a hiba és a
`journalctl --user -u project-s-ugygazda.service -n 20` titokszűrt vége.
A tétel teljes sikeres ciklus után automatikusan eltűnik; a folyamatban lévő ciklus
`Result=success` értéke önmagában nem törli. A figyelő külön futtatva a már befejezett,
sikeres systemd-egység alapján is töröl. Nem olvasható systemd-állapot nem igazol sikert.
A kivétel továbbra is hibás kilépést okoz; a jelzés nem rejti el a systemd elől.

## Hallgatás, újraindítási kör és küszöb (2026-12-23)
Háttér és mérés: `ugyek/fable-astra-sprint/eredmenyek/ugygazda-hallgatas-20261221.md`.
- **Kezdeményezés mentése:** minden kör bemenete, teljes válasza és szabályeredménye `~/.local/state/project-s/ugygazda/kezdemenyezes/*.json`
  (0600, 90 nap, titokszűrve, vágás nélkül). A napló `mentes` mezője hivatkozik rá; `ugygazda.visszajatszas(<fájl>)` modell nélkül megismétli a bírálatot.
- **Helyőrző:** a szövegminta csak üres azonosító ÉS üres feladat esetén jelent „nincs javaslat”-ot. A kitöltött helyőrző „érvénytelen javaslat”,
  ugyanúgy egynapos szünettel. Az indoklás „nem helyőrző” szövege már nem dob el érdemi javaslatot.
- **Folytatási fék:** ügyenként gördülő 24 órában legfeljebb 3 automatikus indítás (következő lépés és célzott javítás együtt); utána egy
  `folytatasi-fek:<ügy>` döntési tétel. 24 óra elteltével magától folytatódik.
- **Kódfolt:** ha az utolsó elfogadott feladat kimenete `.patch`/`.diff`, a lánc megáll (`folt:<feladat>` tétel, független átnézés kell).
- **Kimerült elakadás feloldása:** időzítőnél és mentésnél két külön, igazoltan sikeres esedékes futás zárja le; bukás nulláz, adathiánynál nyitva marad.
- **Küszöb-eltérés:** ha az időzítő ritkábban fut a szabályzat küszöbénél, `kuszob-elteres:<egység>` tétel készül, újraindítás nélkül; ilyenkor a
  ténylegesen kimaradt futás (ütem + 10 perc) számít hibának. A küszöb módosítása toti döntése.
- **Álló ügy:** kiemelt célhoz tartozó, 72 órája mozdulatlan ügy várakozási okonként egyszer szerepel a reggeli jelentésben. A tervező
  `folytatas` mezőben javasolhatja álló ügy folytatását: **ez egyelőre csak naplózódik** (`folytatas_javaslat`), nem indít.
- Az `ugy` parancs 3-as kilépési kódja (a művelet megtörtént, a commit/feltöltés nem) nem hiba: `ugy_mentes_hiba` naplósor.
