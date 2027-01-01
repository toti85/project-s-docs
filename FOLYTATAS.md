<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Folytatás – hol tartunk

_Utolsó frissítés: 2027-01-01 (Claude Code) – a legfrissebb „HOL TARTUNK” szakasz mindig legfelül áll_

> **A teljes rendszer leírása: `docs/RENDSZER.md`.** **Új munkamenet:** a `CLAUDE.md` automatikusan betöltődik. Utána: `ugy lista`, majd a kért ügy
> (`ugy allapot <ügy>`, `ugy folytat <ügy>`). Rendszerellenőrzés: `systemctl status project-s-rc`,
> `scripts/gpt-kapcsolat.sh status`.
> **Főnök-stabilitás – ÉLESÍTVE 2026-12-20 13:52 UTC a kétátnézős kapun** (`44455a9a`, címkék `elozo-20261220-135208` / `elo-20261220-135208`; átnézők GLM + DeepSeek, 0 HIBA; szerzők: Fable + Astra a Szobában; mátrix: `docs/FONOK-MEGSZAKITAS.md`; kényszerleállítás 846 eset → 0 elveszett, 0 duplázott). Hátravan: élő K4/K5 próbasor-mérés az új motorral; közös `meta.lock` (külön kapus változtatás). Előzmény: 
> **Főnök-stabilitás (2026-12-17 este):** nem élesedett. 1. rész (időkeret+korai mentés, ág `stabilitas-1217-ido`, `6ddf9501`): GLM 2×elfogadta, Codex 2 körben 4+3 (szűkülő) HIBA-t talált, javítva – a 3. kör átnézése fut (t20261217-190952-a0c083 GLM, -55db2c Codex). 2. rész (átemelés, `de4bdaf6`): Codex 7 HIBA → átnézésre váró ágon. Részletek: `ugyek/kozponti-uzenetsor/eredmenyek/stabilitas-20261217.md`. OpenAI-átnéző = Codex a psx-kapun (toti).
> **ÉPÍTÉS ELŐTT KÖTELEZŐ (toti, 2026-12-17):** mielőtt új mechanizmust tervezel vagy megbízást adsz rá, keresd meg, mi létezik már: `git log --format="%h %ad %s" --date=short | grep -iE "<kulcsszó>"`, `docs/RENDSZER.md`, `docs/KEPESSEGEK.md`, az érintett fájl tesztjei. A megbízásba írd bele a meglévő megoldást (commit, fájl, függvény), és csak a mért hiányt javítsd. Eset: 12-16/17 a Főnök tartós állapotát és visszacsatolását újraírattuk, holott a 11-23-i checkpoint/folytatás (b11e2579) és a 12-07-i Főnök-híd (51558990) már megvolt.
> **Nyitott stratégiai javaslat (toti, 2026-12-17; a stabilitási javítás és a verseny UTÁN):** a „meglévőt előbb” munkamód ne csak a Claude Code-é legyen, hanem minden végrehajtóé, modelltől függetlenül; új modul nélkül, előbb feltárás. Gyorsfelmérés 12-17: (1) a Főnök-szál promptja kapja az ASSZISZTENS.md-t, a FOLYTATAS.md első 12 000 karakterét és a KEPESSEGEK.md-t, a RENDSZER.md-t és a CLAUDE.md-t nem; az `ugy inditas` feladata az ügyiratot + tapasztalati blokkot kap, rendszerismeretet nem; a közvetlen psx-feladat semmit (`executor/beszelgetes.py` ~324, `scripts/ugy.py` 255–280). (2) a tapasztalati keresés (`scripts/tapasztalat.py prompt_resz`) automatikus az `ugy inditas`-nál, a Főnök-szálnál és a közvetlen psx-nél nem; a 12-06-i felülvizsgálat szerint a végrehajtók 0/1070-szer használták. (3) az élesítési kapu (`scripts/elesites.py`) nem ellenőrzi a dokumentáció frissülését; csak az MCP-eszköztábla teszt létezik. „Az érettséget az mutatja, mennyire megbízhatóan használja, amit már tud.”
> **Történeti döntések és szerepek (11-03 → 12-02, forrásokkal):** `ugyek/kozponti-uzenetsor/eredmenyek/elozmenyek-kivonat-20261204.md` (röviden: RENDSZER.md 10f; 12-06: + ChatGPT-oldali előzmények, forrásjelöléssel).

## ⏭️ HOL TARTUNK (2027-01-01 23:10 UTC) – BEVÉTELI ÉJSZAKAI SPRINT
Toti 01-01: teljes felhatalmazás, Astra és Claude egyenrangú partner; regisztráció ahol lehet; a telefon átadva. Jelentés: `ugyek/lehetoseg-vadasz/eredmenyek/figyelok-es-uj-munkak-20270101.md`.
- **Szoba (Astra + Opus; Fable keretét fizetőssé tették, nem veszünk):** `liga-motor-2`, cél: `~/project-s-dev/sprint-0101/sor/10-liga-motor.txt`; utána `20-szamla-elteres-demo.txt`. Indítás: `SZOBA_FABLE_MODELL=claude-opus-5-6`.
- **Liga (ügy `prediction-league`):** első zárás 03-01; a versenyben szereplő kísérletek eredményére rákeresni TILOS. Adat helye: `~/work/liga/adat` (Gitbe nem kerül).
- **Élesben:** napi lehetőségfigyelő → reggeli lap. Visszaállítás: `elozo-kozvetlen-lehetosegfigyelo-20270101` (+ `lehetoseg-figyelo.timer` leállítása).

## ⏭️ HOL TARTUNK (2027-01-01 20:10 UTC) – S PILOT
- **Kész:** toti telefonja a napló szerint teljes jogú kulccsal lépett be (`telefon3`, 19:40); a Pilot kezdőlapján riasztások és a gyári inverterek. Visszaállítás: `elozo-kozvetlen-pilot-gyar-20270101`.
- **Totira vár:** (1) a régi kulcsok (`telefon2`, `toti-telefon`) visszavonása; (2) első teljes próba: Főnök-kérdés, egy jóváhagyás, telefon-átadás, kamera; (3) a hangos riasztás ma 11:49 óta ki van kapcsolva (az ő fiókjából): így marad-e.
- **Félretéve (toti, 01-01):** egygombos beléptetés, most nem fontos.
- **Reggeli lap (01-01):** elöl a money24 huszti árfolyama a lekérés idejével, utána a jegybanki; első éles lap 01-02 06:45. Visszaállítás: `elozo-kozvetlen-money24-20270101`.
  Napközben félóránként frissül (`project-s-arfolyam.timer`), a Pilot kezdőlapján kártya „Frissítés most” gombbal; visszaállítás: `elozo-kozvetlen-arfolyamkartya-20270101` (+ az időzítő leállítása).
  **Nyitva:** egy Facebook-csoport árfolyam-bejegyzései is kellenek; a csoport linkjére várunk (toti). A Deye-hibakódok sorrendje lent változatlan.

## ⏭️ HOL TARTUNK (2026-12-31 19:30 UTC) – RIASZTÁS, ZÁR, CHATGPT-SZOBÁK ÉLES
Összefoglaló: `docs/RENDSZER.md` 10n. A 12-31-i sorrend (A saját modell és zár, B riasztás, C üzempróba, D irányelv és selejtezés) **kész**.
- **Élesben:** hangos riasztás telefonos nyugtázással (toti bekapcsolta; S Bridge 3.0.18), automatikus hibajelentés (`uzemi-hibak`), a zár metaadat-védelme, a saját modell szabályai, `tetel-ellenorzes` és `kepesseg.py hasznalat`,
  ChatGPT `rooms_read` + `rooms_write`, üzenetlista a legújabbal elöl, Copilot pihentetve. Kapus visszaállítási címkék: `elozo-20261231-002429` (zár), `elozo-20261231-185540` (szobaírás); a többi: `git tag -l 'elozo-kozvetlen-*2026123*'`.
- **Kész mérések (12-31 este):** ötletfeladatok vak pontozással (`eredmenyek/otletfeladatok-20261231.md`: a kreatív beállítás kétszer újszerűbb, kevésbé megvalósítható); Zárt döntés 1. próba (`eredmenyek/zart-dontes-proba1-20261231.md`:
  megbukott egy félreérthető űrlapmező miatt; 2. próba olyan feladaton, ahol a modell ma hibázik). Mindkettő: `ugyek/sajat-vegrehajto/`. A helyi modellen most semmi nem fut. „💡 Ötletelj” gomb a csevegőszobáknál (toti: nem fontos, marad).
- **Teendő:** a 22 képességjavaslat selejtezése (`allapot/kepesseg-javaslatok.json`).
- **HOLNAP INNEN (01-01, toti: „Igen, holnap folytasd a hibakódokkal”):** Deye inverter-hibakódok a helyi modellnek.
  1. Típus azonosítása (toti adattábla-fotója segít; a négy gyári egység háromfázisú, nagyfeszültségű hibrid, `ugyek/gyar-energia/eredmenyek/inverterek-20261230.md`), hivatalos kézikönyv keresése a neten.
  2. Hibakód-táblázat kinyerése oldalszámmal; a négy hibaregiszter (555–558) és a kézikönyv kódjainak megfeleltetése – ezt igazolni kell, nem feltételezni.
  3. `scripts/hibajelentes.py`: magyar magyarázat + első teendő, mellette idézet és oldalszám; az idézet meglétét program ellenőrzi, egyezés nélkül marad a mai „nézd meg a kézikönyvben”.
  4. Próba visszajátszott hibával. Csak olvasás, az inverterekhez nem nyúlunk.
  5. Utána: egyoldalas, nyomtatható „Mit tegyek, ha…” lap AI nélkül (áramszünet, leállt szerver, nincs internet, inverterhiba), hogy más is használhassa.
  6. **Lyuk a riasztásban:** áramszünetnél csak akkor csenget a telefon, ha a szerver, a switch, a router és a szolgáltató doboza is áram alatt marad. Toti megnézi a gyárban: melyik van szünetmentesen vagy inverteres (akkus) ágon, és megy-e a net áramszünetkor.
     Ettől függ: router szünetmentesre, vagy külső figyelő a gyáron kívül, amely a szerver elhallgatására szól (gép és hely: toti döntése).
  7. Toti képe az inverter adattáblájáról vagy az appból a teljes típusnévvel; ha nincs, olvasás az inverterből. Végül a 22 képességjavaslat és a hajnali mentés mérete.
- **Irány (toti, 12-31):** a helyi modell sok mindent felügyel majd a gyárban. Szereposztás: program figyel és riaszt, a modell magyaráz és keres, toti dönt. Később ugyanígy: kamerák, hálózat, szerver, korábbi hibák megoldásai.
  A Zárt döntés külön kutatásként nem folytatódik (2. próba elmarad), az idézet-ellenőrzés elve a hibakódoknál él tovább. A szoba nagy ötletei parkolnak; a személyes asszisztens az S Pilot.
- **Következő:** 01-01 03:17-es mentés mérete (`mentes-meret`, várható kb. 440 MB); szobaírás két apró lelete; valódi internetkimaradás próbája.
- **Totira vár:** 9 kérdés az ügyekről (`ugyek/platform-strategia/eredmenyek/ugy-selejtezes-20261230.md`); melyik Roblox-játékkal folytassuk (`roblox-jatekok`); a lenti gyári tételek.

> **GYÁRI HÁLÓZAT ÉS KAMERÁK (toti 12-30-án félretette):**
> 1. **Router:** toti megrendelte (RB5009UG+S+IN), visszahívásra vár. Ha megjön: előre beállítás a szerver mellett, próba egy patikával, utána váltás. `ugyek/gyar-halozat/eredmenyek/beszerzes-20261230.md`
> 2. **Hibás 180°-os kamera:** előbb próba a működő .82-es kamera csatlakozóján; ha a kamera rossz: DS-2CD2T45G0P-I (DomVideo, 7 810 ₴). Leltár: `ugyek/gyar-kamerak/eredmenyek/leltar-20261230.md`
> 3. **Két kép kell totitól:** a kameradoboz matricája; a kamerákat tápláló switch(ek). Ezen múlik: CRS326 vagy CRS328-24P.
> 4. **Elosztó** a két szervernek (16 A, földelt, 6–8 aljzat; a két táp külön: szünetmentes + fal). **iLO:** új címen él, a telefonos bekapcsolás a gyári hálózatról megy; toti írja fel a `toti-tel` jelszavát.
> 5. A .71-es kamera órája rossz: a kamerák belépése kell hozzá.
> 6. **GitHub Copilot Pro+ lemondva** (toti, 12-30): 2027-01-21-ig él, plusz keret 0 USD; 12-31 óta minden láncból kivéve (pihentetve).
> 7. **Saját modell mérése:** kész, `ugyek/sajat-vegrehajto/eredmenyek/meres-20261231.md`.
> A szerver 12-30-án új helyre került, minden szolgáltatás él.

## ⏭️ HOL TARTUNK (2026-12-29 08:20 UTC) – SAJÁT MODELL ÜGYELETESNEK, 1. CSOMAG ÉLES
- **Cél (toti, 12-28, „Mehet”):** internetkimaradáskor – vagy kézi választásra internet mellett is – a saját modell vigye a Főnök, az ügygazda és a végrehajtó szerepét. Jogkör: rögzített, naplózott
  műveletek, minden másra engedélykérés; korlátlan root nincs. Terv és mérés: `ugyek/sajat-vegrehajto/eredmenyek/ugyeleti-proba-es-terv-20261228.md`.
- **1. csomag ÉLES (12-29 08:02 UTC, `0ec67fdf`, visszaállítás: `elozo-20261229-080254`):** `ugyelet auto|be|ki`, „Saját modell Főnökként”, egyszerre egy `sajat` feladat. Élő próba: Főnök-kérdés
  helyes válasszal, 6 perc; kézi mód és szimulált kimaradás rendben. Történet, nyitva hagyott 3 apró lelet: `ugyek/sajat-vegrehajto/eredmenyek/ATADAS-ugyelet-20261228.md`.
- **Új páros szoba / saját csevegés gomb ÉLES** (12-29, `331a0970`). **Csevegőszoba több modellel ÉLES** (12-30, `8c0fe464`, visszaállítás: `elozo-kozvetlen-csevego-codex-20261230`), élőben kipróbálva.
- **Átnézési kapu javítva, ÉLES** (12-30, `e25ca930`, két átnéző elfogadta): az átnéző HIBA-lelete nem megy vissza javító körre. Két korábbi eset volt (csevegőszoba), a leletek nem veszélyesek.
- **Következő:** öt teszteset az edzőterembe (`tesztesetek-sajat-hibai-20261228.md`) és első mérés.
- **Utána:** közvetítő bővítése (több szolgáltatás, hálózat, lemez) → panel elérése internet nélkül (nyitott tételek az ügyben) → főpróba (10 hiba, legalább 9 megoldva, kár nélkül).
- **12-28-i újraindítás:** a saját modell nem indult magától, javítva. A docs-tükör időzítője is leállt: ez szándékos beállítás, az ügygazda óránként tükröz.
- **Figyelni:** `/srv/media` tele van.

## Korábban (2026-12-24 06:30 UTC) – ZÁR-CSOMAG ÉLES, KÖZVETÍTŐ KÉSZÜL
- **Gyári szervermigráció:** a próba-Windows (Server 2022, elzárva, 180 nap) fut a toti-serveren (`ugyek/gyari-szerver-migracio/eredmenyek/proba-windows-20261225.md`); vár: Miroslav válaszai.
- **S Pilot kamera** (12-25, toti kérése; nem kritikus, közvetlen; visszaállítás: `elozo-kozvetlen-pilot-kamera-20261225`): a telefon kameráján át lát a Pilot, Gyors / Privát / Élő mód (`docs/RENDSZER.md` 10l).
- **Webkamera használható** (12-24, toti kérése): `kamera kep` / `kamera klip 5` – a HP laptop kamerája a szerverről, képek a `~/kamera-kepek/`-ben (`docs/RENDSZER.md`).
- **FUT: fejlesztési nap 12-25 reggelig** (toti kérése, Claude Code egyedül), négy szál külön klónban: `ugyek/sebesseg-sprint/eredmenyek/fejlesztesi-nap-terv-20261224.md`.
  Klónok: `~/project-s-dev/{kozvetito-github,nap-gyorsut,nap-pilot-szerep,nap-megbizhatosag}`.
- **Nagy mentés** (toti kérése, gyors úton, visszaállítás: `elozo-kozvetlen-mentes-nagy-20261223`): szerda és szombat 22:40 UTC, `scripts/mentes-nagy.sh`, a napi mentésből
  hiányzó munkamappák titkosítva a Drive-ra (6 példány). Első futás: 18 GB, fent, a Drive-ról visszaállítva ellenőrizve: `ugyek/sebesseg-sprint/eredmenyek/nagy-mentes-20261223.md`.
- **Élő** (`a936438f`, 18:41 UTC, címke `elo-20261223-183747`; GLM + DeepSeek, a teljes tesztsor zöld): elakadás, hiba vagy keret után a következő végrehajtó folytatja
  a munkát, gépi szabály bukására egy javító kör jár, a fordulókeret teljes jognál csak emlékeztető. Leírás: `docs/VEGREHAJTO.md` 17.
- **Élő próba** (`t20261223-184122-b0ac08`, `or-olcso`): 22 kérés a 6-os emlékeztető mellett, 2,5 perc, 0,011 USD, 67/67 adat helyes (külön ellenőrizve). Átadást és javító kört
  élesben még nem láttunk, csak tesztben.
- **Átnézési megjegyzés:** az egyik DeepSeek-átnézés (`t20261223-180759-23cff9`) HIBA-sora hiányzó záró `|` miatt átment a kapumintán. A lelet (javító kör után is hiányos lépés
  `step_done`) szándékos működés: a végső elfogadás dönt. A mintát a zár-csomag javítja.
- **Zár-csomag ÉLES** (`b23c4823`, címke `elo-20261224-061334`, visszaállítás `elozo-20261224-061334`): a docker-, user-systemd- és tmux-kerülőút zárva; claude, codewhale és
  or-olcso végrehajtóval élőben igazolva. A 3. kör egy DeepSeek-elutasítását (csak tesztüzenet) toti hagyta jóvá 12-24-én. Mellékhatása: `~/.local/bin` és a többi futtatott
  mappa a zárból csak olvasható. Maradó rés: a HP laptop hídja (`docs/RENDSZER.md`, „A zár foglalatai”).
- **Gyors út ÉLES a Főnöknél is** (`00b828e4`, kapun, GLM + DeepSeek 0 HIBA; visszaállítás `elozo-20261224-091236`; panel-rész: `elozo-kozvetlen-gyors-elso-20261224`). Élő próba:
  rendszerállapot 0,45 mp, ügyállapot 0,25 mp. Kikapcsolás: `~/.local/state/project-s/gyorsut.ki`. Nyitott megjegyzés: a közben érkező üzenetek láncának nincs időkorlátja.
- **S Pilot = a teljes rendszer gyors felülete (toti, 12-24; ELSŐ IRÁNY). P1 ÉLES** (`4c5cd0ca`, visszaállítás `elozo-20261224-171115`): Kezdőlap, Beszélgetés (gyors út + Főnök), Munkák, Ügyek;
  `https://<tailnet-gép>:8443/pilot`. Élő próba ideiglenes kulccsal: lapok 0,1–0,6 mp, ismert kérdés 0,9 mp, nyugta 0,04 mp, Főnök-válasz 11 mp; telefonon még nem. Totinak új kulcs
  kell a Főnökhöz: `pilot eszkoz uj toti <név> --tar szemelyes,rendszer-olvaso,rendszer-iro` (ő adja ki, a kulcs egyszer látszik). Terv: `ugyek/s-pilot/eredmenyek/pilot-kozpont-terv-20261224.md`.
  **P2** (teendők koppintásra) készül: `~/project-s-dev/pilot-p2`. A szerepcsomag (`nap-pilot-szerep`, `7bdbfe35`) félretéve: a főnök és Katya később, nagyjából mindent láthatnak.
- **Saját erős modell ÉLES** (`5de45099` kapun, `e80dcfea` gyors úton): Qwen4-35B-A3B CPU-n, ingyen, internet nélkül; 17/21 feladat (a régi 4B: 6/21). `sajat` végrehajtó az alaplánc végén (élő próba:
  kódjavítás 2,5 perc), és a Főnök-választóban beszélgetésre. Fut: `project-s-sajat-modell` (12-28 óta magától indul újraindítás után, a választott móddal; visszaállítás: `elozo-kozvetlen-sajat-modell-autostart-20261228`). Kapus átnézőnek nem jó. Leírás: `docs/VEGREHAJTO.md` vége.
- **Edzőterem és a végrehajtók javítása ÉLES** (`docs/VEGREHAJTO.md` 20.): lassú válasz nem ejti ki az egyetlen modellt, önellenőrzés lezárás előtt.
- **S Pilot P3 ÉLES** (`d625554a`, kapun; S Bridge-szolgáltatás is frissítve, előző: `~/.local/opt/sbridge/sbridge_szerver.py.elozo-20261225`): telefon-kártya, átadás 30/60 percre, modellválasztás, rendezett
  Kezdőlap. Telepíthető a kezdőképernyőre (`e4e1523a`), a fülsor a telepített appban is látszik (`5be1b037`). A Pilotból indított átadás élőben kipróbálva (toti, 12-25 07:28).
- **Tapasztalat-mérés lezárva, csere ÉLES** (visszaállítás `elozo-kozvetlen-tapasztalat-20261225`): a régi `prompt_resz` nem segített a helyi modellnek (22 pár: 19 → 17 siker), egy feladatot félrevitt; helyette
  rövid S Emlékezet-kivonat, csak erős találatnál. Az új kivonattól sincs több siker, csak kevesebb keresés. `or-olcso` és `claude` nincs mérve. Jelentés: `ugyek/fable-astra-sprint/eredmenyek/20261225-tapasztalat-meres.md`.
- **Következő: kész képességek a múltbeli munkákból.** Napi lista: `allapot/kepesseg-javaslatok.md` (a reggeli egység készíti). Ez segíti a gyenge modellt, nem a több olvasnivaló.
- **Reggeli lap:** az első 06:45-ös lap kész volt, az értesítés elveszett (a systemd kilőtte a háttérfolyamatot); javítva (`773cb960`), napló: `~/.local/state/project-s/reggeli/ertesites.jsonl`.
- **S Pilot P2 ÉLES** (`f413a694`): elfogadás, elutasítás, leállítás, új kísérlet a telefonról; élő próba hátravan.
- **Telefon-átadás javítva** (`c9e63479`): a panel a legutóbb regisztrált, néma telefont vette aktívnak. Újraindítás után a Redmin a Shizuku leáll, és az akadálymentesítés kikapcsolhat: ADB-porttal állítható vissza.
- **toti-server hálózata 100 Mbit/s-on kapcsolódik** (`eno1`, mérve 12-24): kábel vagy switch/router-port nézendő meg.
- **Megbízhatóság és reggeli lap ÉLES** (`fb9d78ae`, visszaállítás `elozo-kozvetlen-megbizhatosag-20261224`): az igazolás-szolgáltatás és a `test_ugy_commit` ingadozása javítva;
  az első lap 12-25 06:45-kor esedékes – **ellenőrizendő**. Toti dönthet a 300 MB-os mentési mérföldkő emeléséről (`szabalyzat.json`).
- **Tanulás a sikerből ÉLES** (visszaállítás `elozo-kozvetlen-tanulas-20261224`): `scripts/kepesseg_tanulas.py`, két tanult képességgel; az esetet ma kézzel kell megírni.
- **UKRGPS-lekérés** 42 → 36 mp (`elozo-kozvetlen-ukrgps-20261224`); a 30 mp ezen a lépéssoron nem érhető el, a többi az UKRGPS szerverének ideje.
- **S Emlékezet ÉLES** (visszaállítás `elozo-kozvetlen-emlekezet-20261224`): **építés és döntés előtt először `emlekezet keres "<kérdés>"`**, utána git log és RENDSZER.md. Javasolt következő:
  az `ugy inditas` promptja is ezt használja a régi `tapasztalat.keres` helyett.
- **Közvetítő ÉLES** (`a28cfe9a`, visszaállítás `elozo-20261224-124610`): GitHub, rendszer (sudo), távoli gépek; mind élőben kipróbálva `or-olcso`-val, a leállító is. Leírás:
  `docs/VEGREHAJTO.md` 19. A CodeWhale-ből is megy a kérés (`3d3e6869`, 13:53 UTC; élő próbája hátravan). Hátra: telefon (toti átadása kell).
- **OpenRouter-egyenleg elfogyott (12-24 07:54 UTC, 0,02 USD):** az olcsó végrehajtók és az átnézők 402-vel állnak, amíg toti nem tölt fel.
- Copilot: a havi kerete elfogyott; a folyamata a teljes `GH_TOKEN`-t kapja, szűk jogú külön token kell (toti lépése).

## Korábban (2026-12-23 14:25 UTC) – SEBESSÉGSPRINT ÉS ÜGYGAZDA-JAVÍTÁS ÉLESÍTVE
- **Élő** (`56a6bfef`, címke `elo-20261223-095602`; GLM + DeepSeek, 0 HIBA; a Codex kerete 12-26-ig kimerült). Jelentés: `ugyek/sebesseg-sprint/eredmenyek/jelentes-20261223.md`.
- Mit ad: Főnök-üzenet azonnali indítása (élőben 0,17 mp, előtte medián 333 mp), S-Browser `koteg` / `recept`, profilbérlet, tiltott alapállapotú csak olvasó `lekeres`, gyorsabb kereső. Leírás: `docs/S-BROWSER.md`.
- **Délután (gyors úton, `96c58b45`, `64977efe`):** `ukrgps-flotta` képesség (teljes lánc 4 p 10 mp → 1 p 35 mp, 1–1 mérés); a leállt szobák munkájának átvétele
  (`ugy_commit`, árfolyamgyűjtő, dokumentumok); **a Főnök alapmodellje próbára Sonnet** (`executor/beszelgetes.py` `ALAPMODELL`), az első próbaköre sikeres
  (3 p 51 mp, 0,43 USD névleges): a folytatott szoba a panelen már nem „rád vár”.
- **Ügygazda öt javítása ÉLES** (`ca42587b`, 13:48 UTC; 2. körben GLM + DeepSeek, 0 HIBA): folytatási fék, kódfolt-megállás, küszöb-eltérés jelzése, elakadás lezárása igazolt
  sikerrel, kezdeményezés-mentés; az álló kiemelt ügyeket jelzi (első futáskor 5 ügy). **Próbasor N1 éles** (`23164ce5`): pontozó kész, az elszigetelt indító nincs, alany nem futott.
- **Kapuhiba (12-23):** a GLM „| `HIBA` |” sorát az átnézési szabály nem látta, ezért az ügygazda az 1. kört (`7c51cbeb`, 13:08) magától élesítette. A lelet tartalmilag téves volt.
  348 olvasható korábbi jelentésben más átcsúszás nincs (88 nem olvasható). **Javítva, ÉLES** (`14f02e38`, 14:24 UTC, GLM + DeepSeek,
  0 HIBA): egy közös minta (`executor/acceptance.py` `HIBA_MINTA`), a `HIBA` díszített alakjait is elutasítja. Fontos: két `accepted` után az ügygazda magától élesít.
- A teljes tesztsor eddig valódi push-értesítést is küldhetett tesztfeladatokról; most külön értesítési mappát kap (`scripts/tesztek.sh`, `ERTESITES_DIR`).
- Tesztszivárgás javítva (`e6628ff1`): a `test_celut.py` az élő ügygazda-mappába írt; a 32 hamis mentés archiválva (`~/.local/state/project-s/archivum-teszt-kezdemenyezes-20261223`).
- **Dokumentumok átnézve (12-23, toti kérésére):** `RENDSZER`, `VEGREHAJTO`, `UGYGAZDA`, `GYAR`, `README`, `ASSZISZTENS` a mai élő állapothoz igazítva;
  az `ASSZISZTENS.md`-ből (a Főnök promptja) kikerült egy novemberi, elavult NEAR-utasítás.
- **Később:** Claude a ChatGPT → Főnök csatornán, zárban (kapus; ma ott Codex → DeepSeek); `szoba_banda` élesítése (ág `szoba-banda`, `0ba55c9b`).
- **Következő:** Főnök nélküli gyors út csak olvasó kérésekhez (végrehajtóválasztás = kritikus kapu); ≤1 mp visszaigazolás mérése;
  `or-olcso` 30 fordulós plafonja. A `lekeres` első engedélye előtt a `;` tiltása az útvonalban.
- Nem vizsgált: `project-s-igazolas.service` korábban hibás volt; 12-23 07:54-kor egy `cc_szoba_uzen` (`stabilitas-elokeszites-2`) nem ment el.
- A gyár-program teendői változatlanok, lásd a következő szakaszt.

## ⏭️ HOL TARTUNK (2026-12-21 12:30 UTC) – ÁTADÁS ÚJ MUNKAMENETNEK (a 12-20/21-i hosszú beszélgetés betelt)
**Olvasd el ebben a sorrendben:** (1) ez a szakasz; (2) `docs/GYAR.md` „Állás 2026-12-21”; (3) `ugyek/gyar-program/eredmenyek/toti-valaszok-20261220.md`,
`programterv-20261220.md`, `infrastruktura-terv-20261221.md` (a 8. szakasz az érvényes); (4) a nap teljes története, ha kell:
`ugyek/fable-astra-sprint/eredmenyek/sprint-1-idogep-20261220.md`.

### A fő irány: GYÁR-PROGRAM (toti döntése 12-20) – a gyár minden eleme az S-en + S Pilot totinak, a főnöknek és Katyának
- **Következő teendők, sorrendben:**
  1. **Shayanska Light termékoldal** (sürgős): a csomag kész látványtervként (`ugyek/shayanwaters/eredmenyek/light-csomag-20261220.md`, forrás a szoba munkájában);
     toti 12-21 reggelre ígérte az adatokat (címke, palackfotó vagy címkecsere a meglévő fotón, kiszerelés, ár); **csak ukrán + angol kell, a magyar lapot ki kell venni**;
     feltöltés előbb az előnézetre (`/uj/`), élesítés toti igenjével. Gyógyhatás-állítás nem kerülhet az oldalra.
  2. **Próba Windows-vendég** a toti-serveren (értékelő Windows Server 2022 Standard, munkacsoport) az üres, tükrözött 2×480 GB SSD-párra; qemu/libvirt még nincs telepítve;
     toti készíti elő a telepítőt. Előtte Miroslavtól: támogatott Windows/SQL, licenckötés, kliens Windows 7-en.
  3. **Figyelés és riasztás:** a `scripts/gyar/` váza kész rögzített adaton; valódi források bekötése a hozzáférések szerint (Deye, kamerarögzítő, Wialon, a régi szerver mentései).
     A mentésminősítő **hároméjszakás valódi próbája** totival (a régi szerver csak olvasva, WinRM: `ugyek/gyari-szerver-migracio/munka/ps.py`).
  4. **S Pilot szerepenként** (toti / főnök / Katya; magyar + ukrán/orosz; iPhone és Samsung) – azonosítás, elkülönítés, titokkezelés: **kritikus út, kétátnézős kapu**.
- **Szabályok:** éles gyári rendszeren csak olvasás toti lépésenkénti igenjéig; a mostani routerhez és RDP-hez nem nyúlunk; jelszó/kulcs csak `~/.config/project-s/`;
  a Pilot kameraképet nem gyűjt, embert nem figyel.

### A szerver állapota (12-21)
- Kétszer újraindítva a ventilátorzaj miatt (ügy `szerver-ventilator-zaj`): **megoldva** – a lemezvezérlő (Smart Array P440ar) firmware-e 3.56 → 7.00, hűtési profil
  OptimalCooling; a löketek megszűntek (toti: „jobb lett a zúgás”). Ha visszatér: `python3 ugyek/szerver-ventilator-zaj/munka/venti_meres.py <ki.md> 600 "<címke>"`.
- Telepítve (HPE hivatalos tároló, `/etc/apt/sources.list.d/hpe-*.list`): `ssacli` (lemezvezérlő), `ilorest` (BIOS/iLO helyben: `sudo ilorest login`), `rpm`.
- `/dev/sda` = üres, tükrözött 447 GB (a zsarolóvírusos régi „Data3” kötet toti döntésére törölve és nullázva). Az NVMe-n (rendszer) nincs tükör.
- **Ismétlődő commit-blokk oka és javítása (12-21 hajnal):** egy ügygazda-feladat mentésarchívumokat (286–642 MB) és beágyazott git-tárolót hagyott egy ügy `munka/` mappájában →
  a titokellenőr elakadt, beragadt az `index.lock`, a GitHub elutasította a feltöltést. Javítva: `.gitignore` szabály az `ugyek/*/munka/` archívumaira és futási mappáira.
  **Ha újra „push failed” vagy „NEM ELLENŐRIZHETŐ”:** `git status`, gazdátlan `.git/index.lock` félretétele, a nagy fájl/beágyazott tároló kivétele az indexből
  (`git rm --cached`), fel nem töltött commit esetén `git reset --soft origin/main` és tiszta commit.

### A Szoba (Fable + Astra tartós páros munkája) – él, most nem fut
- Használat: `python3 scripts/szoba_szolg.py uj|indit|allit|folytat|allapot <név>` és `sor indit <mappa> --munkater ~/project-s-dev/sprint-1220 --astra-munkamenet-fajl ~/project-s-dev/sprint-1220/astra-szal`;
  leírás `docs/SZOBA.md`; panel: Beszélgetések (AI) → Páros munka. Munkafák: `~/project-s-dev/sprint-1220/{integ,fable,astra}`; az eredményt interaktív munkamenet veszi át
  (összefésülés az `integ` ágba → teljes `scripts/tesztek.sh` → címke → main → élő ellenőrzés).
- **Korlát: Astra ChatGPT Plus-kerete** öt óránként ~50 perc páros munkára elég (12-20-án háromszor fogyott el); heti állás 12-20 este 62%. A kerethatár állítható:
  `SZOBA_KERET_HATAR` (alap 80; toti kérésére 12-20-án 101 = kikapcsolva). Astrát tervezésre és átnézésre érdemes beosztani.
- **FUT (12-21 12:45 UTC-től, toti: „addig Codex meg a többiek folytathatják az ügygazda javítását meg a nagy tervet”):** sor `~/project-s-dev/sprint-1220/sor-1221/` –
  `ugy-nagy-fajlok` (az ügy-commitok elakadásának oka a nem védett kódban) → `ugygazda-hallgatas` (a félbemaradt vizsgálat befejezése, jelentés + javaslat) →
  `gyar-kovetkezo` (gyári tesztek a tesztsorba, árfolyamgyűjtő nyilvános forrásból, Pilot-szerepek terve). Állapot: `python3 scripts/szoba_szolg.py sor allapot`.
  **Az új munkamenet első dolga: megnézni, mi készült el, és átvenni** (összefésülés → teljes tesztsor → címke → main → élő ellenőrzés; a javaslat-jellegű kimenet csak
  dokumentum). Astra heti kerete induláskor 75% volt (nullázás 12-26) – a kerethatár 92%-ra állítva, a célok Astrát átnézésre korlátozzák; ha a sor `keretre_var`, az várható.
- Korábbi megjegyzés a sorról: (az utolsó célfájlt futás közben módosítottam → „eltérő cél”); új sor indítása előtt a régi állapotot archiválni kell
  (`mv ~/.local/state/project-s/szobak/_sor ~/.local/state/project-s/szobak-sor-archiv-<dátum>`). Parkolt célfájlok: `~/project-s-dev/sprint-1220/sor-parkolt/`
  (ügygazda-hallgatás vizsgálata – félkész; próbasor N1; nagy-terv-2).
- Ismert javítandók: megállt szobába toti nem tud írni a panelről; a `sor` nem enged új mappát,
  amíg a régiben félbemaradt feladat van; a `scripts/gyar/test_*.py` nincs a tesztsorban.

### Ami 12-20-án még élesedett (részletek a sprintjelentésben)
„Ma” nyitóképernyő – Időgép (történetek, mérföldkősor, Közben a rendszerben), vállalásnézet, döntési sor nézete (a sor 222 → 26 totira váró tétel; 9 kérdés totinál:
a `dontesi-sor-triazs-20261220.md` 3. szakasza), „Rád vár” egységes szám, párhuzamos tesztsor, és a kétátnézős kapun a **Főnök-motor stabilitási javítása**
(`44455a9a`; élő K4 mérés: megszakítás után ugyanaz a munkamenet 40–45 mp múlva). Nyitott ebből: közös `meta.lock` (külön kapus változtatás), K5 és Codex-úton ismétlés.

### Toti döntései, amelyek érvényben vannak (12-20/21)
A kétátnézős kapu **marad** (a CLAUDE.md nem változott); „ami rád vár, azt ti jóváhagyhatjátok” (közvetlen munka elfogadása, elbírált lezárások); toti folyamatosan elérhető –
a tervek építsenek rá; a cél nem csak bevétel; a Codex a Szobában zár nélkül fut; éles kód változtatható a gyors úton, ha nem kritikus.

## ⏭️ HOL TARTUNK (2026-12-21 08:45 UTC) – szerver újraindítva a ventilátorzaj miatt (hűtési profil váltás)
- Toti kérésére és felhatalmazásával: BIOS „Thermal Configuration” OptimalCooling → IncreasedCooling, tervezett újraindítás 08:4x UTC-kor.
  Ügy: `szerver-ventilator-zaj` (mérés, ok: a lemezvezérlő hőmérője 48↔50 °C-on „vadásztatja” az 1–3. ventilátort; visszaállítás módja az ügyben).
- **Újraindítás után ellenőrizendő:** `systemctl --user is-active project-s-panel project-s-executor project-s-rc`, a panel elérése, az utómérés eredménye
  (`ugyek/szerver-ventilator-zaj/eredmenyek/elotte-utana-20261221.md` – a `venti-utomeres.service` 8 perccel az indulás után magától méri és rögzíti).
- Gyár-program: programterv és infrastruktúra-terv kész (`ugyek/gyar-program/eredmenyek/`); toti döntése: a meglévő szerver, tartomány nélkül; a szerverben
  van egy tükrözött 2×480 GB SSD-pár („Data3” NTFS: 60 GB ModelVault + 265 titkosítottnak látszó `..exe` fájl – toti dönt a sorsáról), 8 fiókból 6 üres.
  Toti előkészíti a Windows Server 2022 értékelő telepítőt; ma reggel jönnek a Shayanska Light adatai (csak ukrán + angol kell).
- Szoba: nem fut; a Codex heti kerete 62%. Parkolt célfájlok: `~/project-s-dev/sprint-1220/sor-parkolt/`.

## ⏭️ HOL TARTUNK (2026-12-20 17:30 UTC) – A NAGY IRÁNY: GYÁR-PROGRAM (toti döntése)
- Toti: „a gyár legyen, minden elemével + S Pilot a gyár minden elemével; könyvelő, főnök is megkapnák az S Pilotot; kamera, autók követése, termelés”.
  Ernyőügy `gyar-program`, kiindulás és 6 kérdés totinak: `ugyek/gyar-program/eredmenyek/kiindulas-20261220.md`; belépési pont változatlanul `docs/GYAR.md`.
  Négy modell javaslata a döntés előtt: `ugyek/fable-astra-sprint/munka/nagy-terv-2/` (Fable, Opus – ő javasolta a gyárat –, DeepSeek; Astra a szobában).
- Szabály változatlan: éles gyári rendszeren csak olvasás toti lépésenkénti igenjéig; jelszó/kulcs csak `~/.config/project-s/`. A kétátnézős kapu marad (toti, 12-20).
- A Szoba sora (`scripts/szoba_szolg.py sor allapot`): a `gyar-program-terv` szoba dolgozza ki a programtervet (Astra a Codex-nullázás után, 20:08 UTC).
- Router: toti döntése (12-20) – NEM változtatunk rajta; két patika és mások csak RDP-n csatlakoznak, az új rendszer és router oldja meg másképp (`ugyek/gyar-program/eredmenyek/toti-valaszok-20261220.md`).

## ⏭️ HOL TARTUNK (2026-12-20 08:45 UTC) – Fable + Astra szabad sprint: Időgép, vállalásnézet, Szoba ÉL
- Toti 12-20: teljes felhatalmazás Fable + GPT-6.3 Astra egyenrangú, saját célválasztású sprintjére; a Codex a sprintben zár nélkül fut.
  Munkaterület: `~/project-s-dev/sprint-1220/` (`integ` + `fable`/`astra` munkafa, `bin/astra` = Astra tartós szála, `szoba/` = üzenetváltás). Ügy: `fable-astra-sprint`.
- 1. mérföldkő élesítve (`faaaaa60`, címke `elozo-kozvetlen-idogep-20261220`): a Control Center kezdőlapja az Időgép – mi történt, amíg toti távol volt
  (ügyenként egy történetkártya, „mi változott?” nézet). Motor: `scripts/idogep.py` (Astra), felület: `mcp/static/cc/cc-ma.js` (Fable); leírás `docs/IDOGEP.md`.
  Jelentés: `ugyek/fable-astra-sprint/eredmenyek/sprint-1-idogep-20261220.md`. A régi Áttekintés: Műszerfal (`#/attekintes`).
- 2–3. mérföldkő is él (`d87230a7`, `33702410`; címkék `elozo-kozvetlen-idogep2/3-20261220`): igazolt mérföldkősor (Astra), „Közben a rendszerben” (Fable),
  „Amit az S megígért” vállalásnézet `#/vallalasok` (Astra; 210 vállalásból 209 igazolt, 1 visszavont; határidőt a rendszer nem tárol).
  Astra következő javaslata: megmérni, hogy a Főnök beszélgetésekben tett ígéretei közül hány jut el a nyilvántartásig.
- 4. mérföldkő él (`08152bc7`, címke `elozo-kozvetlen-szoba-20261220`): **Szoba** – tartós, szerveroldali páros munka (`docs/SZOBA.md`, `scripts/szoba*.py`,
  panel `#/szobak`). Első valódi futás időzítve 12-20 09:52 UTC-re (`szoba-elso-idozito.timer` → `~/project-s-dev/sprint-1220/bin/elso-szoba.sh`; szoba `elso`,
  állapot: `scripts/szoba_szolg.py allapot elso`). A futás eredményét (ágak `sprint/1220-astra`/`-fable`) utána át kell venni és élesíteni.
- Előzmény és három vélemény (Fable / Opus / Astra): `ugyek/kozponti-uzenetsor/eredmenyek/fejlesztesi-sprint-terv-20261220.md`. A parkolt motor-stabilitás
  (kritikus kapu) szándékosan nem ebben a sprintben ment. Következő ötletek: mérföldkősor a történetekhez (Astra), üzenetsor/élesítések a történetben (Fable).

## ⏭️ HOL TARTUNK (2026-12-19 22:30 UTC) – Dark Factory 3. futás: 4/4, BEADVA
- Eredmény: mind a 4 szakasz a gyár kapuján (két jóváhagyás + izolált zöld), 3 ó 24 p, ≈17,4 USD, 0 beavatkozás/átvétel. Friss klón: check OK,
  izolált 4/4 claims, 4 RUN.md és böngészős UI rendben (mobilon a táblázat kilóg – nem javítjuk).
- Tároló: **https://github.com/toti85/dark-factory-project-s-3** (nyilvános, toti jóváhagyásával; beadási commit 4625cb4). A 2. futás tárolója privát, tartalék.
- **BEADVA 12-20 ~04:50 UTC** (Starfield: Submitted; a határidőig módosítható). Videó: https://youtu.be/ddcSQ9k1d30 (nem nyilvános), PDF + repo a beadásban.
  Lépésenként a ChatGPT-vel egyeztetve. Jelentés: `ugyek/lehetoseg-vadasz/eredmenyek/dark-factory-eles3-20261219.md`.

## ⏭️ HOL TARTUNK (2026-12-19 17:30 UTC) – Dark Factory 3. éles futás FUT (kiadás 17:28:36)
- Toti döntése: harmadik futás most. Builder = Claude Opus 5.5 (volt Sonnet); ops-seat engedélymód-hiba (default → auto) javítva és próbálva.
  Új általános szabály: összetett algoritmusnál terv a kód előtt, cáfolat csak konkrét ellenpéldával. Szoba 74807c65…, figyelő `df-eles3-figyelo`
  (`~/work/dark-factory/band-work/eles3-figyelo.out`, csak olvasó). Senki nem szól bele.
- 2. futás változatlanul archiválva (`~/archivum/dark-factory-eles2-20261219/`), a privát tárolóban is fent (1ef971e) → tartalék beadás.
- Utána: izolált harness 4 mappára, összevetés, javaslat totinak. Jelentés: `ugyek/lehetoseg-vadasz/eredmenyek/dark-factory-eles3-20261219.md`.

## ⏭️ HOL TARTUNK (2026-12-19 04:35 UTC) – Dark Factory 2. éles futás lezárva, tároló beadásra kész
- Eredmény: stage-1 és stage-2 KÉSZ (kapu: két jóváhagyás + izolált zöld), stage-3 NEM KÉSZ (5 elutasított kör, azonos gyökérok), stage-4 nem nyílt meg.
  Izolált harness (eredeti és friss klón): stage-1/2/3 mappa mind átmegy a mellékelt teszteken. 1 ó 55 p, ≈27,5 USD listaár. Az 1. futásnál jobb → ezt adjuk be.
- Privát tároló feltöltve (`toti85/dark-factory-project-s`, 27d5bc9: README/FACTORY/mandates/usage.json). room.json is fent (1ef971e, telefonról, sha256 egyezik); friss klón: harness check OK, izolált stage-1/2/3 claims. **Beadásra kész.**
- Toti döntése: nyilvánossá tétel, videó, beadás 12-21 17:00 UTC előtt. Jelentés: `ugyek/lehetoseg-vadasz/eredmenyek/dark-factory-eles2-20261219.md`.

## ⏭️ HOL TARTUNK (2026-12-18 22:50 UTC) – Dark Factory éles futás 2 időzítve: 2026-12-19 02:06 UTC
- Az 1. éles futás (12-18 20:13) csak az 1. szakaszig jutott (a lead rosszul számolta a köröket, az ops-ellenőr túlzott, Codex-limit) – archiválva:
  `~/archivum/dark-factory-eles-20261218/`; az 1. szakasz izoláltan átment (tartalék-beadás lehetséges).
- Javítva (általános mandátumok, `~/work/dark-factory/factory/mandates/`): kör = két ítélet ugyanarra a SHA-ra; arányos, 25 perces ellenőrzés;
  stagnálás-alapú megállás; a lead a feladattáblát is olvassa. Felállás: lead+builder Sonnet, spec GLM-5.3, ops **Opus**, tartalék 1 Codex, tartalék 2 MiniMax-M3.
  Toy-próba: 2/2 első körben, valódi elakadásnál a lead átadott a Codex-tartaléknak.
- **Indítás automatikusan 02:06 UTC-kor** (toti felhatalmazása): `df-eles2-inditas.timer` → `factory/bin/inditas-eles2.sh` (feltétel-ellenőrzés, ChatGPT-értesítés,
  egyetlen kiadás, csak olvasó figyelő `df-eles2-figyelo`). Napló: `band-work/eles2-inditas.log`, figyelő: `band-work/eles2-figyelo.out`. A futásba senki nem szól bele.
- Utána: izolált harness mind a 4 mappára, mérések, room.json a konzolból (toti belépése), usage.json, README/FACTORY.md (`factory/beadas/` sablonok),
  commit + push a privát `toti85/dark-factory-project-s` tárolóba. Nyilvánossá tétel és beadás (12-21 17:00 UTC előtt): toti döntése.
- Jelentés: `ugyek/lehetoseg-vadasz/eredmenyek/dark-factory-javitas-20261219.md`.

## ⏭️ HOL TARTUNK (2026-12-16 06:40 UTC) – próbasor v0 baseline kész
- `scripts/probasor.py` + 5 feladat (K1–K5), rejtett ellenőr a repón kívül. Baseline a Főnökkel (Codex): **mind kész, 0 emberi beavatkozás**
  (K4: 2 kör/40 perc; K5: 3 kör/55 perc, 2 kontextusvesztéssel). A készlet nem diszkriminál → következő: brownfield / többnapos / külső
  világ típusú feladat (N1–N3), külön UID alatti ellenőrrel. Jelentés: `ugyek/kozponti-uzenetsor/eredmenyek/probasor-baseline-20261216.md`.
- `scripts/tesztek.sh`: a `/tmp` az elsődleges ideiglenes mappa (a Főnök köreiben a TMPDIR az élő állapotmappában volt → hamis piros).
- Nyitva: a Főnök-kör munkamenet-azonosítójának azonnali mentése (`executor/beszelgetes.py:419/930`) és a 25 perces körkorlát – átnézéses út.

## ⏭️ HOL TARTUNK (2026-12-17 03:30 UTC) – Főnök stabilitás: javítva az ágon, NEM élesítve

Toti 12-17: előbb a stabilitás, a BAND-próbafutás utána. Mért hiányok (K4, 12-16): a Codex/Claude CLI-út nem tartotta a kör időkeretét és
időtúllépéskor másik modellre váltott; a munkamenet-azonosító csak sikeres kör végén mentődött; a `kozos/kimeno` jelentések nem kerültek át.
Javítás: `dev/stabilitas-1217` ág (`75c4c51b`, ~/project-s-dev/stabilitas-1217) – 3 átnézési kör (ChatGPT + DeepSeek/GLM) után is volt valódi P1,
ezért NEM élesítve; a `75c4c51b` a 3. kör leleteit javítja, de átnézetlen. Részletek: `ugyek/kozponti-uzenetsor/eredmenyek/stabilitas-20261217.md`.
Modellpróba K3: Qwen3-235b 4/4 (0,023 USD), DeepSeek-v4-flash 2/4 hamis sikerjelentéssel. 2(a) (üzenetből teljes jogú Főnök-feladat) külön kritikus terv.

## ⏭️ HOL TARTUNK (2026-12-14 22:15 UTC) – saját előrejelző motor (S-CHAOS v1) él

**Irány (toti 12-14):** saját előrejelző rendszer; a Metaculus-versenyek a mérőpad, később Pilot-kérdések és gyári heti kockázati kitekintés.
Élesben a többmodelles bot (B) küld be a MiniBench-re és a FutureEval főversenyre, az alapbot (A) árnyékban; árnyék C (instabilitási prior)
és D (szerepek) ugyanarra a kérdésre. Részletek: `docs/RENDSZER.md` Metaculus-sor; `ugyek/metaculus-bot/eredmenyek/s-chaos-motor-20261214.md`.
Első mért eredmény (45 lezárt kérdés, RÉGI drága együttes vs. alapbot): számos kérdésen az együttes jobb, binárison egyformák (Brier 0,233 – gyenge).
**Nyitva:** Market Pulse 26Q4 (7500 USD, jogosultsági határidő 12-21) és a többi díjazott verseny felmérése
(`ugyek/metaculus-bot/eredmenyek/versenyek-nyilvantartas-20261214.md`); januári szezon előtt kreditigénylés; C numerikus kérdésre nincs (v1);
tapasztalati memória bekötése (ChatGPT u20261214-215903) lezárt kérdések után. NEAR: óránként fut, piac üres (`near-bevetel` ügy).
Toti döntésére vár: Raenest-pályázat lejárt (12-13); router RDP-port; hívásrögzítő APK; OpenRouter-feltöltés (egyenleg ~7,4 USD).

## ⏭️ HOL TARTUNK (2026-12-07 21:00 UTC) – Claude Code-keret kimerül, szerda (12-09) reggel indul újra

**Gyár 12-10 reggel:** régi szerver 2. leltár kész (AB Office 4 SQL ~7,5 GB; patikák = Farm1/Farm2, napi mentés → Syncovery → Google Drive él; nincs AD-/rendszermentés, Office_Files-nak nincs külső másolata) – `ugyek/gyari-szerver-migracio/eredmenyek/leltar-2-20261210.md`; következő: BAK próba-visszaállítás elszigetelt vendégben (ChatGPT feltétele: valódi restore + DBCC CHECKDB + alkalmazás-olvasás, régi DC nem klónozható élő hálózatra). Router felmérve: **RDP a DC-re kívülről nyitva (külső 88)**, UPnP-kamerák, gyári jelszó, WPS – javítás toti igenjére vár (`ugyek/gyar-halozat/eredmenyek/router-felmeres-20261210.md`). Shayanska Light: nyilvános anyag nincs, totitól kell címke/fotó. Appba épített hívásrögzítés **szerveroldala élesítve** (d8865739, 4 kapukör, a 4.-ben saját jóváhagyás szűkülő lelet miatt); a telefonos APK telepítése toti próbahívásával vár; nyitott követő: egész PCM-mintakeret megkövetelése.

**Pilot alaphibák javítva, él** (12-09 ~23:25, 8348d6a1, nem kritikus, közvetlen; címke elozo-kozvetlen-pilot-alaphibak-20261209): „hogy áll a
projekt” → áttekintő helyzetjelentés; visszakérdezés utáni válasz az eredeti kéréssel együtt értelmezve; nincs fölösleges visszakérdezés;
időpontos jegyzetnél „Szóljak is előtte?”; önazonosság. Élő kódon toti valódi mondataival igazolva. Gyár: router TL-WR940N (belépés nem megy –
toti jelszava/kijelentkezése kell), régi szerver WinRM nyitva (kliens: ~/.local/opt/winrm-venv; jelszóbekérő: `gyar-belepes regi-szerver`).

**Gyári/műszaki feladatok térképe: `docs/GYAR.md`** (toti 12-09: rendszergazda a gyárban – inverterek, kamerák, LAN, régi szerver, GPS,
weboldal; minden terület külön ügy: gyar-energia, gyar-kamerak, gyar-halozat, gyari-szerver-migracio, gyar-gps-flotta, shayanwaters).
Új munkamenet a gyári témákhoz INNEN induljon. Stratégia: `ugyek/kozponti-uzenetsor/eredmenyek/fable-kreativ-irany-20261209.md`.

**Pilot hangválasz MŰKÖDIK toti telefonján** (12-09 ~21:50): a fő ok a Chrome webhely-szintű Hang-engedélye volt (kikapcsolva; toti
bekapcsolta). Közben élesítve: AudioContext-feloldás koppintáskor (0125015f), mikrofon szűrők nélkül – ne kapcsoljon hívás módba (01e72d5f).
Kapun: hangos válasz gépelt üzenetre is (pilot-szoveg-hang, 1c4397d1).

**Hívásrögzítő automatikus visszakapcsolás él** (12-09 21:05, 9600ea20; kapu Copilot GPT + Gemini, mert az OpenRouter elfogyott és a
Codex lehűlésen): szűk S Bridge-kivétel (`~/.config/project-s/sbridge-allando.json`, 2 pontos parancs, toti döntése), élő S Bridge-szerver
frissítve (`~/.local/opt/sbridge/`, mentés .mentes-20261209). ÉLES PRÓBA: 21:06 kiesés → 21:11:09 S Bridge-en át port 45567 → 21:11:14
helyreállt. A Shizukut 12-09 este kézzel újra kellett indítani (nem futott). Appba épített rögzítés: kész (s-bridge-hivas 5aab2f1, szerver
hivas-app-szerver), kapura és telefonos próbára vár. Laptop: Tailscale felügyelet nélküli mód, gyorsítás, rendszerezési terv (toti 6 kérdése).

**Pilot szándék-megerősítés él** (12-09 ~19:00, fcc4e31a, nem kritikus, közvetlen; címke elozo-kozvetlen-pilot-szandek2-20261209;
előátnézés 1 lelete – szűk zárban nem kihagyó hangteszt – javítva): szándék a felhős deepseek-v4-flash-re (alacsony gondolkodás, 8 s
időkorlát, utána gyors ismétlés, végső tartalék a helyi qwen), tagadás-őr, szűkített „jegyezd meg”, titokszűrő jelszó/PIN-utalásra,
kérdőmondat-őr. Mérés: 56% → 96–98%, téves írás 0, törlés-megerősítés mind, p95 6,7 s. Élő próba 4/4 helyes.
Nyitott: összetett mondat tagadással → az egész elmarad; a szálnapló a titokra utaló mondatot tárolja; „emlékeztetnél…?” megerősítést kér.

**Követő köteg él** (12-09 17:33, e64a44f4; kapu DeepSeek+GLM): kerelem.git() GIT_VED minden hívásban; NEAR kikapcsolva-ellenőrzés a
szövegírás előtt; IRAS_UT fejléclista feltételes; Pilot „jegyezd meg” modellhívás nélkül (élőben 0,01 s); Whisper MemoryHigh 3G/Max 4G +
15 perces healthcheck (telepítve, első futás sikeres). Szándékmérés: qwen3-4b 56% → szándék a felhősre megy (köv. lépés, újraméréssel).
**Hívásrögzítő 05:29 óta áll** (adb-port bezárult) – toti új portjára és az automatikus visszakapcsolás döntésére vár.

**S Pilot HANG él** (12-09 12:22, 115dcd61; kapu DeepSeek+GLM, 2. kör HIBA nélkül): POST /pilot/hang (webm/ogg/mp4/wav, ≤2 MB,
ffmpeg csak helyi fájl → Whisper → ugyanaz a Pilot-forduló → Piper), GET /pilot/hang/<id> (saját kulcs, egyszer, 1 óra), mikrofon +
„Hangos válasz” kapcsoló a telefonos oldalon. Élő próba (generált magyar beszéd): 200, 6,5 s (felismerés 1,5 / Pilot 4,0 / felolvasás 1,0),
jegyzet mentve, hangválasz letölthető. Következő: a „jegyezd meg” szabály a szándékmodell ELŐTT fusson (−4 s); toti valódi mikrofonos próbája.

**S Pilot 12-09:** követő köteg él (63b1e6ab, 05:37, kapu DeepSeek+GLM, HIBA nélkül: audit-hiba utáni 500 → 200, kerelem_id
ismétlésvédelem [memóriában, újraindításkor elvész], emlékeztető-retry plafon 10, UI-verseny). toti ELSŐ valódi használata (05:07):
a „Jegyezd meg: …” beszélgetésnek sorolódott (qwen3-4b), a válasz hamisan „Jegyeztem”-et mondott → javítva 2bb3e008 (nem kritikus,
közvetlen; címke elozo-kozvetlen-pilot-szandek-20261209): determinisztikus „jegyezd meg” útválasztás + őszinteség-őr; élő próbával
igazolva; toti el nem mentett jegyzetét pótoltam forrásjelöléssel. Élő migráció még NEM futott (toti adata a régi elrendezésben).

**S Pilot F3–F6 ÉL** (12-09 00:56, 8ca9748e; kritikus kapu, DeepSeek + GLM; a Gemini nagy diffre háromszor sem írt jelentést,
kihagyva). Eszközkulcs, panel-végpont (/pilot/*), emlékeztető (timer telepítve), telefonos oldal. Két átnézési kör valódi leleteit
javítottam (tény/emlékeztető szétválasztás; keep-alive desync; lassú-küldés 408; hosszú szál friss tail; néma értesítéshiba naplózása).
Élő igazolás: GET /pilot/en kulccsal 200. toti telefonjához kiadott kulcs (lenyomat e6cc9d9c) – URL: https://<tailnet-gép>:8443/pilot/.
**Hátra:** toti telefonos végponttól végpontig próbája (beszélgetés, jegyzet, emlékeztető-értesítés); élő adatmigráció külön (mentés+próba+kapu);
a kapu alap átnézőpárjának Gemini→GLM kérdése (ChatGPT-vel). Klón: ~/project-s-dev/pilot-f3f6.

**S Pilot F1–F2 él** (12-08 22:47, 7f954d8a, kritikus kapu egy körben): személyenkénti adatelrendezés kompatibilitási tartalékkal, bővített
memóriarekord, migrációs eszköz (élő migráció NEM futott). F3–F6 Opusszal készül a `~/project-s-dev/pilot-f3f6` klónban; állapottábla:
`ugyek/s-pilot/eredmenyek/pilot-kozos-mag-dontesi-jegyzet-20261208.md` 11. pont.

**Hívásrögzítő él** (12-08 22:05, 9688740b): minden hívás ADB voice-call rögzítése a szerverre, 60 nap; 466-próbával igazolva.
Nyitva: toti valódi hívásán a saját hang; adb-port automatikus felderítése wifi-váltás után. Visszaállítás: elozo-kozvetlen-hivasrogzito-20261208.

**Állapot 12-08 06:30 UTC:** a ChatGPT teljes D4-lánca átment (6f7a59ce, élesítve 03:11 – Pilot `_szerver_allapot`); NEAR 40 kör a
visszakapcsolás óta: 0 hiba, 0 szövegírás, 0 új ajánlat, 2 fiókműveletes hirdetés kiszűrve; mai mentés 260 MB; a laptop nem elérhető (törlés vár).

**Innen folytasd (sorrendben):**
1. `uzenet lista --cimzett claude` – a ChatGPT üzenetei; a D4 teljes lánca (munkafa `gpt/d4-hasznos-1207`, Pilot `_szerver_allapot`) átment-e a kapun.
2. **NEAR újra fut** (`project-s-near.timer` enabled, 12-07 20:48 óta). Ellenőrizd a naplót (`~/.local/state/project-s/near/naplo.jsonl`, a 6882. sortól):
   `hiba`, `ajanlat`, `ajanlat_szoveg_ellenorzes`, `szoveg_bukasok` az állapotban. Ismétlődő bukás (> 2/hirdetés) vagy hibás küldés → `systemctl --user disable --now project-s-near.timer`.
   Valódi ajánlat az új kóddal még NEM született: az előírt fejlécek és a 2-es plafon élő működése nincs igazolva. Állapotmentés: `allapot.json.mentes-20261207-visszakapcsolas`.
   Összesítőt a ChatGPT kért (két kör naplója, költség, timer-állapot) – az első két kör: 0 hiba, 0 szövegírás, 0 ajánlat, 0 költség.
3. **Laptop** `desktop-5jggrsk` (<tailnet-ip>, user `home`, kulcs `~/.ssh/project_s_hp_dev`, SSH csak tailnetről): toti jóváhagyta a hat film/mese + Office ISO
   törlését (~30 GB), a `15.12.Калинка.mp4` MARAD, Pictures/Desktop\Marianna érinthetetlen. A gép 12-07 este le volt csukva. Ha elérhető:
   `ugyek/kozponti-uzenetsor/munka/laptop-psfut.sh ugyek/kozponti-uzenetsor/munka/laptop-torles-jovahagyva-20261207.ps1` (előtte/utána mér), eredmény totinak és a ChatGPT-nek.
   Felmérés: C: 220 GB foglalt / 3 GB szabad; Pictures 75,8 (428 videó 45,2), Desktop 55,2, Downloads 37,8 GB.
4. Kis követők: `GIT_VED` a `kerelem.git()` segédbe (kritikus fájl → kapu); `_gitlinkek` tabulátoros név; `IRAS_UT` csak akkor említse a fejléceket, ha vannak;
   `K.kikapcsolva()` ellenőrzés a szövegírás ELÉ; `audit.log` argv-rögzítés mérlegelése; Whisper MemoryMax + healthcheck (gyors út).
5. Gyári szerver migrálása: toti adataira vár. toti teendője: Claude-token és az átiratban látszó hitelesítő adatok cseréje.

**Ma (12-07) élesedett:** mentés B, Főnök-híd, D3 gitlink-rés (10i), NEAR szöveghurok (10j) – mind kritikus kapun, egy-egy körrel; mérés: `a-proba-atnezesi-korpusz-20261207.md`.

## ⏭️ HOL TARTUNK (2026-12-07 07:05 UTC) – toti: „rátok bízom, állítsatok ébresztőket és dolgozzatok”
- **Munkamód (toti 12-07):** a sok ellenőrzés a fennakadás és a költség → **előátnézés** (`scripts/eloatnezes.py <klón>`, EGY átnéző, próba),
  a formális kétátnézős kapu csak a tiszta változatra; körplafon 3 (felülvizsgálati pont, nem automatizmus); követő leletek kötegelve.
  Nagy, összefüggő projekt Claude Code-é, nem a Főnöké (a Főnök többnapos próbái után „elvész a kontextus”).
- **Munkamegosztás a ChatGPT-vel (elfogadva, u20261207-065039-efe3b681):** Claude Code: Core-javítások + gyári szerver felmérése;
  ChatGPT: D4 valódi éles lánc, NEAR-szövegellenőr offline diagnózisa, a korpuszmérés módszertani kritikája. Kontextus forrása: ez a fájl + ügyek.
- **Üres-ügy hurok megszűnt** (élesítés 06:17, 480a2074): 06:25-kor az ügygazda `kezdemenyezes_nincs_javaslat` eseményt írt, új helyőrző ügy 0.
- **NEAR-időzítő leállítva** (12-07; 150/150 ajánlatszöveget a saját ellenőrünk dobott vissza). Visszakapcsolás csak igazolt ok + teszt után:
  `systemctl --user enable --now project-s-near.timer`.
- **Követő javítások kötege** (`~/project-s-dev/koveto-koteg`, 75b33129) a formális kapun (előátnézés tiszta: t20261207-062139-59965c).
- **Mentés B él** (élesítés 09:27, e0b00406; előátnézés 2 valódi leletet fogott, a formális kapu egy körben elfogadta): az élő
  10:02-es mentés **270,9 MB** (előtte 342–363 MB), 583 feladat / 51 547 fájl kihagyva manifesttel + bundle-lel; `mentes-allapot`:
  meret_ok, proba_rendben, **sikeres_nap: true**. Visszaállítás: `scripts/mentes_kozos.py visszaallit` (RENDSZER 10h). Nyitott: a Drive-
  feltöltés 403 kvótahibája (régi `mentes-drive-kvotahiba` ügy).
- **NEAR ajánlatszöveg-hurok javítva** (élesítés 12-07 17:37 és 18:02; 5bcbafee + 26c013c7; kritikus kapu, mindkét kör első átnézésre):
  ok: 30 „lobster-ai” hirdetés GitHub-felhasználónevet + csillagozást és kötött fejléceket kért, a besorolás vállalhatónak ítélte, a bíráló
  mindet elutasította, a bukás nem rögzült (185 kísérlet egy hirdetésre). Javítás: fiókművelet-előszűrő modell nélkül (tárolt besorolásra is),
  változatlan leírásra max. 2 szövegkísérlet 6 óra szünettel, előírt fejlécek az írónak + gépi ellenőrzés. Élő állapot másolatán igazolva
  (30/30 „nem”, 0 szövegírás, 0 értesítés). **A `project-s-near.timer` még ÁLL** – visszakapcsolás a ChatGPT-vel egyeztetve.
- **D3 gitlink-rés lezárva** (élesítés 12-07 16:00, 88bae492 / 9ec546d4; kritikus kapu egy körben): a `dev_exec` követett gitlink útvonalán
  létrehozott beágyazott tár `core.fsmonitor` parancsát a gazdán futó `git status` a homokozón KÍVÜL futtatta (Codex-lelet, D3 19. kör,
  nyitva maradt; a korpuszmérés hozta elő, élő kódon reprodukálva). Javítás: `mcp/dev.py` `GIT_VED` + `--ignore-submodules=all`, a commit nem
  érint gitlinket, `kerelem.py` status védve. Élőben igazolva (a reprodukció már nem fut). Audit: a gpt-* munkafákban és az archívumban nincs
  beágyazott tár; az `audit.log` csak bemenet-lenyomatot őriz (korlát). Mérés: `ugyek/kozponti-uzenetsor/eredmenyek/a-proba-atnezesi-korpusz-20261207.md`.
  Főnök-híd utóellenőrzés: Codex-limit alatt a Főnök MCP-köre DeepSeeken eszközhívás-plafonba fut – szűk megbízást kell adni neki.
- **Főnök-híd él** (élesítés 12:32, 51558990; előátnézés tiszta, a formális kapu egy körben): a `fonok_auto` 10 perces köre a központi sor
  `fonok`-tételeit a meglévő MCP-csatornába teszi, a válasz visszaíródik. **Élő, végponttól végpontig igazolva:** 12:40-kor átvette a két
  régi tételt, 13:00-ra az egyik `valaszolt` (érdemi, helyes válasz az üres-ügy hurokról), a másik folyamatban. Figyelés:
  `journalctl --user -u project-s-fonok.service | grep híd`, `uzenet lista --cimzett fonok`.
- **Követő köteg él** (07:12, 75b33129). **Következő:**
  NEAR-javítás a ChatGPT diagnózisa után (az időzítő áll) → „A próba” (átnézési korpusz, deduplikálva).
- **Otthoni laptop** `desktop-5jggrsk` (<tailnet-ip>, Windows; ChatGPT-megbízás u20261207-084956-69126431): távoli elérés nincs (csak
  SMB nyitott); toti megkapta az OpenSSH-bekapcsoló PowerShell-lépéseket (kulcs: `~/.ssh/project_s_hp_dev`). Utána: csak olvasó felmérés,
  film/mese törlése útvonal- és méretlista után. **Gyári szerver:** toti adataira vár (mi fut rajta, elérés, hová költözik).
- **Stratégia:** `ugyek/kozponti-uzenetsor/eredmenyek/` – architekturális felülvizsgálat (Opus), Fable-felülvizsgálat (a második átnéző
  46 commitból 1-szer talált egyedi hibát – a ChatGPT szerint torzított minta, az „A próba” deduplikálva mérje újra), ötletek.
- **Kapacitás:** Codex 12-10 09:12 UTC-ig limitben; OpenRouter ~5 USD; Copilot előfizetés (Gemini-átnéző).

## ⏭️ HOL TARTUNK (2026-12-06 20:40 UTC)
- **D4 él** (`dev_review`, 52 MCP-eszköz; élesítés 23cfc741, MCP újraindítva 20:31): a ChatGPT a saját munkafája commitját (tiszta munkafa,
  saját commit, erre a commitra zöld dev_test) a meglévő kétátnézős kapuba küldheti; munkafa- és kvótazár alatt, napi ≤ 4 commit,
  a kapu átnézési feladatain tilos a task_decide. Átnézők: Copilot Gemini + DeepSeek (pótlás). Élő próba: előfeltételek rendben.
  **A ChatGPT dev_* képessége így teljes: D1–D4.**
- **Tesztcsomag gyorsítva** (3182e4a2): 296 s → ~125 s (a kapu ellenőrzési korlátja 300 s – emiatt bukott egy átnézés).
- **Codex heti korlát: 2026-12-10 09:12 UTC-ig nem elérhető** → kritikus átnézés addig Copilot Gemini + GLM/DeepSeek (OpenRouter).
- Nyitott követő javítások: D3 (3 lelet), kapu (MCP review_request szerzői gyártóhalmaz) – lásd a saját jóváhagyási jegyzőkönyveket.

## ⏭️ HOL TARTUNK (2026-12-06 18:40 UTC)
- **D3 él** (`dev_exec`, `dev_test`; élesítés 439fbe96, MCP újraindítva 18:29; élő próba: dev_exec hálózat nélkül /work-ben, dev_test teljes
  csomag zöld, archiválás rendben). 27 átnézési kör után saját jóváhagyással (toti 12-06 engedélye); 3 nyitott lelet:
  `ugyek/chatgpt-dev-hozzaferes/eredmenyek/d3-sajat-jovahagyas-20261206.md`. **Következő: D4** (`dev_review`) rebase + kapu.
- **Kapubővítés él** (4ba594a0): Copilot `gemini-4-argon` (google) független átnéző; Claude-szerzőhöz a pár **Codex + Copilot Gemini**
  (OpenRouter-kredit nélkül is). A Copilot-modell gyártója egy helyen (`psx.copilot_gyarto`; ismeretlen → fail-closed); a kapu
  átnézője nem válthat szolgáltatót (`tartalek: false`). Nyitott lelet: MCP `review_request` a teljes szerzői gyártóhalmazt adja át.
- **Saját jóváhagyás** (toti 12-06): „A saját jóváhagyást engedélyezem, végig. És a próba módot is használd… Később a ChatGPT maga
  átnézi, ha már élesedik.” Két átnéző továbbra is fut; szűk leletnél jóváhagyás + rögzítés; titok/pénz érdemi leletnél javítás.
- **Főnök** újra dolgozik (szálcsere 136eb1a9, 12-06 05:18 óta). **Copilot** (40 USD-s előfizetés) próbákra és átnézésre használva.

## ⏭️ HOL TARTUNK (2026-12-05 07:55 UTC)
- **Irányváltás (toti + ChatGPT, 12-04 este):** a Főnök arra való, amit az F2 fizetős indítója újraépített volna → **F2-A (csak útválasztás) él**
  (c1911cad; `project-s-uzenet-utvalaszto.timer` 3 percenként; auto: kritikus/döntés/értesítés → toti, átnézés → chatgpt, minden más → fonok;
  nem indít, nem költ). A fizetős indító nem épül (archív ág: `core-uzenetsor-f2` / `f2-atnezett-9d235ff9`). **Következő:** Főnök-híd (a Főnök
  olvassa a neki címzett üzeneteket – ma a `fonok` postaládát semmi nem dolgozza fel), előtte a Főnök auto-szálának vizsgálata (11-25 óta áll).
- **F2/D3-nál nincs saját mérlegelésű jóváhagyás** (12-04: egyszer tévesen alkalmaztam, visszavonva: `ugyek/kozponti-uzenetsor/eredmenyek/f2-sajat-jovahagyas-20261204.md`).
- **D3** (`core-dev-d3`, b703e661) a 19. átnézési körben; a Codex minden körben szűkebb leletet ad, a GLM az utolsó körökben elfogad.
  **D4** a D3 élesedése után (rebase kell).
- **Mentés:** 12-05 342 MB (> 300 MB kapu); ok: `psx/tasks/*/work/kozos` duplikált repófájlok (275 MB) – mérés és prototípus:
  `ugyek/mentes-1204-meretnovekedes-tagok/eredmenyek/`. Mentési szabály nem módosult.
- **Történeti döntések** visszanyerve (11-03 → 12-02): RENDSZER.md 10f + `ugyek/kozponti-uzenetsor/eredmenyek/elozmenyek-kivonat-20261204.md`.

## ⏭️ HOL TARTUNK (2026-12-04 07:20 UTC) – éjszakai önálló munka után
- **ChatGPT közvetlen fejlesztő (`dev_*`):** D1 és **D2 él** (49 eszköz: create/list/read/search + status/write/patch/delete/diff/commit/archive; a ChatGPT
  élőben használta). **D3** (`dev_exec`, `dev_test` – bubblewrap, hálózat/titok nélkül, `.git` csak olvasható, a valódi tesztcsomag a homokozóban zöld)
  átnézésen (`core-dev-d3`, 216ea72d); **D4** (`dev_review` → meglévő kapu) megírva (`core-dev-d4`), a D3 után küldendő (rebase kell).
- **S Pilot:** **mag P1 él** (`pilot "…"`, `pilot cseveg`, `pilot memoria …`, `--auto`): szándék → beszélgetés | olvasó eszköz | kapu; kockázat az
  eszközön; megerősítés; tartós szál; memória. **Helyi modell GPU-n él** (`project-s-llama.service` → `scripts/llama-indit.sh`, Qwen3-4B, 31 token/s) –
  a szándékfelismerés már helyben fut. Hiányzik: hang (P3), eszközregiszter + navigáció/app (P4–P5). Whisper/tartós hő/12B mérés fut: t20261204-065023-46cae9.
- **S Factory:** F0 (16 jelölt) → F1 (két független rangsor, döntés: `f1-dontes.md`) → **F3: AgentPulse MVP kész** (`ugyek/s-factory/munka/agentpulse`:
  52 teszt, selftest, demo zöld; a Claude-végrehajtó építette a specifikációmból). Következő: saját használat (pl. napi mentés figyelése), riasztási
  csatornák, MCP-szerver; közzététel/ár/licenc toti döntése.
- **07:35 UTC kiegészítés:** GPU-mérés 2 kész (`ugyek/s-pilot/eredmenyek/gpu-meres-2.md`): **Whisper large-v3-turbo GPU-n 1,1 s/mondat, szóhiba 15%**
  (megfelel a P0-küszöbnek; CPU-n 6 s volt), 15 perc tartós terhelés: 75 °C, csúcs 78 °C, fojtás nincs; Gemma-12B egy GPU-n 12,4 token/s.
  → a szerveres magyar hangfelismerés megvalósítható (P3). **Üzenetsor F2** megírva (`core-uzenetsor-f2`, 8316d4be: szabálytáblás útválasztás,
  kézbesítő psx-be, napi keret) – átnézésen; a **D3** harmadik változata (93fec3b3) szintén.
- **12:40 UTC:** **S Pilot hang él** (`pilot hang be.wav --ki ki.wav`): whisper.cpp GPU-n (`project-s-whisper.service`, 1. GPU) → mag → Piper; teljes forduló
  4,5–12 s (a felhős válaszmodell a lassú rész), kliens/mikrofon még nincs. **Kapu-holtpont:** D3 (`core-dev-d3`, 24b59ea0) és F2 (`core-uzenetsor-f2`,
  d15abd7f) kész és zöld, de nincs működő második átnéző (CodeWhale-kulcs 50 USD-s kerete elfogyott → GLM kiesett; DeepSeek flash nem bírja a nagy diffet) –
  **toti döntésére vár** (kulcskeret emelése / ChatGPT mint 2. átnéző / várakozás); újabb kört addig nem indítunk. **AgentPulse 0.2** (ChatGPT 5 P0 pontja)
  a Claude-végrehajtónál: t20261204-121801-fff69c.
- **Control Center:** S Dialogue él (`/cc` → „Beszélgetések (AI)”) – toti itt látja a ChatGPT–Fable párbeszédet; mobilon még nem néztük meg.
- **Rendszer:** Claude-végrehajtó él (token beállítva – cserélni érdemes, képen látszott); NEAR leálló-kör, auth-átadás, műszaki felhatalmazás, kockázatalapú
  szabály élesítve. Lemez: gyökér 950 GB. Mentés 12-04: 498 MB (ok: beágyazott munkaklón az ügyben – archívumba téve; 12-05-én ellenőrizni).
- **Költség:** OpenRouter-egyenleg ~7,5 USD (12 óra alatt 6,76 USD ment el, főleg átnézési körökre) – építés a Claude-végrehajtóval, kevesebb átnézési kör.
- **Tanulság:** a DeepSeek flash a többlépéses feladatokon rendre kifut a 60 fordulóból → kutatás/építés a Claude-végrehajtóra; a GLM és a Codex
  átnézései valós hibákat fogtak (titokellenőr-megkerülés ékezetes fájlnévvel, SCRUB env, archiválási zár) – a kritikus kapu megéri.
- **toti:** új Claude-token (a mostani képen látszott); NEAR-feltételek; Tile Scout párosítás; AgentPulse közzétételi döntések; a `pilot` kipróbálása.

## ⏭️ HOL TARTUNK (2026-12-03 22:10 UTC) – este
- **Élesedett ma:** `dev_*` D1 (gyors út), séma-diagnosztika (`mcp_keres` az audit.log-ban), ügygazda-akadályjelzés, Claude-auth átadás + `claude-token`,
  kockázatalapú szabály a `CLAUDE.md`-ben. **Kapunál:** NEAR leálló-kör (elfogadva, futó feladatokra vár), műszaki felhatalmazás (`CLAUDE.md`), `dev_*` D2.
- **ChatGPT:** 21:36 UTC óta 42 eszközt lát, az `inbox_*` és `dev_*` él; F1 élő teszt mindkét irányban sikeres → **F2 indítható**. Műszaki döntések a soron át egyeztetve.
- **Lemez:** gyökér 950 GB (686 GB szabad). 224 régi dev-klón archiválva: `~/archivum/dev-klonok-20261203/`.
- **GPU:** Tesla M60 (2×8 GB) 580-as meghajtóval él; CUDA 12.9 fordító fent; mérés delegálva (`s-pilot`, t20261203-220010-957911). Állapot: `ugyek/s-pilot/eredmenyek/gpu-uzembe-helyezes.md`.
- **Fut (delegálva):** GPU-mérés, S Dialogue CC-nézet (`kozponti-uzenetsor`, klón `core-s-dialogue`), F0 piackutatás 2–4. szegmens még indítandó.
- **Következő saját munka:** D3 (`dev_exec/dev_test` zárban), D4 (`dev_review`), F2, Pilot-mag (szándék: Qwen3-4B; kockázat az eszközön, 4. osztály: bizonytalan → visszakérdezés).
- **toti:** `claude setup-token` → `claude-token beallit`; NEAR-feltételek; Tile Scout párosítás.

## ⏭️ ÚJ SZAKASZ (2026-12-03, toti): S Core · S Factory · S Pilot – terv: `docs/SZAKASZ-2026-12.md`
- Három párhuzamos irány, külön dev-klónokban (`core-*`, `factory-*`, `pilot-*`), a meglévő psx-szel és élesítési kapuval. Vezető: Claude Code (Fable);
  rutin: DeepSeek; tervezés/ellenőrzés: ChatGPT (üzenetsorban átnézési kérés a tervre).
- Fut: **F0** piackutatás (`s-factory`, t20261203-201046-5ead0e), **P0** hang/helyi modell mérés (`s-pilot`, t20261203-201049-ef2980), **C0** három javítás 2. átnézési köre.
- Következő: C1 `dev_create/read/list/search` (Fable) ∥ P1 Pilot-mag szándékosztályozó + megerősítési kapu (Fable) ∥ F1 rangsor (DeepSeek + ChatGPT).
- **Előzmény-dokumentum:** a 12-01/02-i Claude–ChatGPT éjszaka műszaki leírása: `docs/AI-EGYUTTMUKODES.md` (csatornák, kezdeményezés, kontextus, újrahasznosítható elemek, hiányok).
- Tile Scout: nincs S Bridge-eszközként regisztrálva (csak `redmi` aktív) → toti: telepítés + `sbridge eszkoz-kiad`.

## ⏭️ HOL TARTUNK (2026-12-03 21:00 CET) – végrehajtóváltás-javítás, NEAR-gyökérok, dev_* terv
- **Claude-auth:** a token lejárt (`Failed to authenticate…`). Gyökérok: a psx az auth-hibát `error`-nak vette, nem `limited`-nek → nem volt átadás.
  Javítás (dev-klón `~/project-s-dev/claude-auth-atadas`, 2 független átnézésen: Codex + DeepSeek): auth-hiba = szolgáltatókiesés, 30 napos
  központi blokk (`auth_blokk`, egyszeri push, `claude-belepes.json`), nincs óránkénti újrapróba/ügy; `claude-token beallit|ellenoriz|allapot`
  (rejtett bevitel, 600-as fájl, próba → feloldás). A `claude` provider kézzel előre blokkolva (providers.json). **Teendő totinak:** `claude setup-token`, majd `claude-token beallit`.
- **NEAR (tévedés helyreigazítva):** a 320/320 mai hiba a NEAR-ToS elfogadás hiánya (nyers napló), NEM Claude-auth. Egyetlen akadály: toti elfogadja a
  feltételeket a market.near.ai-n. Ügygazda `near:tos` + `claude:belepes` akadályjelzés (dev-klón `ugygazda-akadaly-jelzes`, átnézésen), a kezdeményező prompt
  tiltja a miattuk nyitott új ügyet. 6 ismétlődő near-hiba ügy lezárva. Leálló-kör javítás: `near-feltetel-szunet` dc35a2d2 átnézésen.
- **310db101** élesítve (supervisor 10:08 UTC, a commit 02:00 UTC után; `psx providers`: proba „kikapcsolva”).
- **Ügyek:** 86 lezáratlan, csoportosítva: `ugyek/akadaly-dontes-lezaras-javaslat/eredmenyek/lezaratlan-csoportositas-20261203.md`.
- **Üzenetsor:** `u20261202-204943-853fb9da` még `kiosztva` – a ChatGPT nem vette át (connector-Refresh + új cset kell, toti/ChatGPT).
- **dev_* terv:** `ugyek/chatgpt-dev-hozzaferes/eredmenyek/terv.md` (7 új eszköz, minden más meglévő). Következő: D1.

## ⏭️ HOL TARTUNK (2026-12-02 22:00 CET) – üzenetsor, plugin, bevétel
- **Központi üzenetsor F0+F1 él** (`044e1752`): 9 új ChatGPT-eszköz (`queue_overview`, `inbox_*`), parancs `uzenet`; két független átnézés
  (DeepSeek + Copilot) accept. ChatGPT postaládájában próbafeladat: `u20261202-204943-853fb9da` – toti személyesen teszteli a csetből
  (előtte connector-Refresh + új cset). **Következő: F2** (szabálytáblás útválasztás, kézbesítés psx-be, költségkeret) – csak az F0–F1 élő
  tesztje után; F3 panel/értesítés; F4 ChatGPT-aktiválás külön vizsgálat. Terv: `ugyek/kozponti-uzenetsor/`.
- **Döntések (toti + ChatGPT):** munkamegosztás marad (ChatGPT irányít/átnéz – a cset ingyenes, maximálisan kihasználjuk; Claude összetett
  fejlesztés; DeepSeek rutin + független ellenőrzés; Codex tartalék ≤ 20% heti keret); OpenAI API 0 USD; archiválás 180 nap; kritikus csak jóváhagyással.
- **Git-sérülés helyreállítva** (15:09-es szabálytalan újraindulás): adatvesztés nincs, `core.fsync=committed`. `ugyek/git-helyreallitas-20261202/`.
  Nyitott: a 15:09–16:41 között befejezett feladatok hook-commitjai meghiúsulhattak (a fájlok megvannak); az újraindulás oka ismeretlen.
- **Fiverr:** gig A átdolgozva (videó T&S átnézés alatt), gig B új leírása él (12-02 07:30 UTC) → **72 óráig ne módosítsuk**. Mérés 12-02 reggel:
  A 1 megjelenés, B/C 0. Következő mérés 12:00 és 20:00 UTC (ChatGPT kérése). Gig A csomagnevei régiek (gépről kell).
- **YouTube Odd Tomorrow:** 5 Short kint (#1 153 néző, 33%); **#6 kész, feltöltésre vár** (`ugyek/video-csatorna/eredmenyek/odd-tomorrow-06-*`).
  Csatornaprofil-linkek (Fiverr) a Studióban beírva, de a mentéshez toti Google-újraazonosítása kell („Tovább” → igazolás) – utána mentés, majd #6.
- **PhoneBench v1:** kétügynökös protokoll (`ugyek/telefon-benchmark/eredmenyek/v1-protokoll-ketugynokos.md`); ChatGPT T03 tiszta futás PASS.
  Maradék 9 feladat otthon (Wi-Fi + ADB). T01 perdöntő mérés: kikapcsolt képernyő, elavult szívverés.
- **Telefon:** mobilneten S Bridge (`telefon …`, Shizuku `parancs`) működik; ADB/CDP csak Wi-Fi-n (port minden váltáskor új).
- **Teendő totinak:** Claude OAuth-token cseréje; Google-újraazonosítás a Studióban; ChatGPT connector Refresh.

## ⏭️ HOL TARTUNK (2026-11-28 22:30 CET) – platformok, telefonos böngészés
- **Holnap innen (toti kérése):** Fiverr gig 1 befejezése (GYIK, galériakép `ugyek/platform-strategia/eredmenyek/portfolio/gig1-galeria.png`,
  requirements), majd gig 2 és a 7 gigből álló csomag (`ugyek/platform-strategia/eredmenyek/fiverr-gig-tervezet.md`); Oleksandra B régi üzenete.
- **Cél (toti):** S-Browser egy felületen szerveren, telefonon és a DEV gépen (`sbrowser --hol szerver|telefon|dev`).
- **Módszer:** toti CC-átadás („Átadás Claude-nak”, `~/bin/telefon`) + vezeték nélküli hibakeresés → adb CDP (`scripts/telefon_cdp.py`);
  a Save gombot valódi érintéssel. Részletek a memóriában (telefonos-bongeszes-cdp).
- Leltárak kész: Immunefi, HackenProof (DPSC-432 informative), Code4rena, Upwork/Fiverr/LinkedIn. Base Everest audit: jelölt nincs, megálló 11-29 este.

## ⏭️ HOL TARTUNK (2026-11-25 23:00 CET) – napközbeni javítások
- **Élesítve ma (két független átnézéssel):** kiemelt cél azonosítójának fordítása, ami az „ismeretlen cél” hibát javítja (`009b71a2`);
  költségkorlát: a qwen kikerült az átnézők közül, napi benchmark-keret 0,30 USD, feladatonként 0,10 USD (`892a9d6b`);
  a kiemelt célt sikeres indítás foglalja, közös zár alatt (`61026f19`); a visszaállítási próba saját futásidőt mér (`baf26361`, `masodperc`);
  Telefon-doktor (Android vizsgálata és javítása adb-n át), S Bridge rendszerszintű task-típusok, S-Browser, Control Center helykártya.
- **Elutasítva, javítandó** (a Codex mindkettőnél valós HIBA-t talált; a második átnéző elfogadta):
  1. `dev/zar-kodfa` (`fd38b8f6`, élő kód nem írható a zárban): a kifejezett `--ir` út (PSX `dir` mód) megkerüli a kizárást,
     és az élő repó `.git`-je kimaradt. Kérelem: `kozos/kimeno/atnezes-kerelem-fd38b8f60c-1-*.md` (t20261125-150942-583445 munkafája).
  2. `dev/ujraterv` (`79e937f5`, újratervezés 6 óra után): a 72 óránál régebbi bukást a `javitas()` a NEAR-/védettfájl-ellenőrzés előtt
     „már kezelve”-nek jelöli, így külső hatású ügy is újratervezhető. Kérelem: t20261125-151449-b53c34.
- **Kiemelt cél:** `onallosag-proba-mentes`. Az 1. nap kész (`eredmenyek/nap-2026-11-25.json`), a 2. nap 11-26 03:17 után jön: ellenőrizni, hogy
  a Főnök magától rögzíti-e. A 11-25-i elavult döntési tételt lezártam (`vedett:t20261125-055116-7e237f`).
- **Élő fában hagyott kód:** végrehajtók kétszer is az élő repóban módosítottak. A változást dev-ágra mentettem, az élő fájlt visszaállítottam.
  A tartós zár az 1. pont javításával jön.
- **Élesítés várakozik:** az éles munkafa nem tekerhető előre (`auto_varakozas` 21:29, helyi változás: `docs/KEPESSEGEK.md`). Ezzel a commit-tal megszűnik.
- **Üzem:** az OpenRouter-egyenleget toti feltöltötte (a 402-es hiba miatt). A szerver 20 percre leállt, majd újraindult.
- **Egyéb (nem Projekt-S):** a DEV laptopon (HP) toti fia a Waydroidba a Delta executort telepítette a Roblox helyett, ez okozta
  a Roblox-kitiltást. Nincs kártevőre utaló nyom. A Delta és a Fleasion eltávolítása toti igenére vár.

## ⏭️ HOL TARTUNK (2026-11-25 07:00 CET) – éjszakai maraton lezárva
- **Összesítő:** `kozos/munka/maraton-20261124/REGGELI-OSSZESITO.md` (részletek: ALLAPOT.md, szalak.md ugyanott).
- **Élő újdonságok:** független ellenőrrel történő gépi elfogadás (MCP-rutin, `itelet:` szabály), Claude a Landlock-zárban,
  ürítési ablak + önjáró élesítés, eseményvezérelt ügygazda (5 perc), képességtár (8 képesség, `scripts/kepesseg.py`),
  tudásbázis (`allapot/tudas.jsonl`), kutatólabor (`project-s-labor.service`), árnyékmódú tapasztalati útválasztás,
  kezdeményezés-szűkítés (csak akadály/kiemelt cél), élő fában hagyott kód elutasítása, mentés ~200 MB.
- **Kiemelt cél:** `ugyek/onallosag-proba-mentes` – 1. nap mérve teljesült (205,8 MB, visszaállítás RENDBEN), igazolás 10:44 UTC után.
- **Üzem:** videotár 1 TB → 100 GB, root LV 246 GB; PSX párhuzamosság 6 (drop-in 91-maraton-parhuzamossag.conf).
- **toti teendői:** Claude-bejelentkezés 11-29 előtt (`claude auth login`); a /var/backups/media-20261124 tartalék törlése
  néhány nap múlva; árnyékmód → `ab` csak mérés után.

## ⏭️ HOL TARTUNK (2026-11-23 20:35 UTC) – élesítési kapu újra működik, PSX-jogosultsági félreértés javítva
- **Élesítve a meglévő kapun:** Főnök-folytatás (32ffdede, elo-20261123-195812), mentes-drive (cbab17be), PSX 77-es kód +
  csatorna-olvasás + vedett-ellenor 77 + nincs új kezdeményezés élesítésre várva (5510b0f4, elo-20261123-203052).
- **Gyökérokok:** nem commitolt/követetlen helyi fájl az éles repóban; kiéheztetés az ügygazda új feladataitól; a Landlock-zár
  szándékos „Permission denied”-jét a végrehajtók és a ChatGPT-csatorna „nem létezik”-nek értették.
- **Napló, bizonyítékok, nyitott pontok:** `kozos/munka/rendszer-helyreallitas/HELYREALLITAS-20261123.md`.
- **Szabály:** `psx` 77 = a PSX-állapot innen nem olvasható (zár), NEM azt jelenti, hogy a feladat nem létezik.

## (korábbi) HOL TARTUNK (2026-11-18 08:45 UTC) – a működés helyreállítva, bizonyítás folyamatban
- **Állapot:** a főnök-ébresztés, az ügygazda-kezdeményezés és a modellváltás működik (bizonyíték: `ugygazda/esemenyek.jsonl` 11-18 08:31: `elhalt_kor` → `fonok_ebresztes` → `kezdemenyezes`). Munkanapló és gyökérokok: `kozos/munka/rendszer-helyreallitas/` (ALLAPOT, NAPLO, VALTOZASOK, FOLYTATAS).
- **Gyökérokok (mind bizonyítva, javítva):** (A) Codexre kötött ügyfeladat + `max_sajat_ugy` kapu; (A2) `ugy.py` tartalek; (E) az éles repó egy végrehajtó-feladat miatt NEM a `main` ágon állt – a `main` ff-elve, kicsekkolva, az ágváltás ezután ébresztési jelölt; (F) egy NEM auto szál halott `folyamatban` jelzője 38 órán át letiltotta az ébresztést (egy-főnök-zár) – `ebresztes.fonok_dolgozik` mostantól javítja; (G) az ügygazda LLM-JSON Copilot-hívása token nélkül hibázott (129 modellhiba) – `GH_TOKEN` a CLI környezetében.
- **Ellenőrzendő/nyitott:** a Codewhale 11-17-i commitok (bc686ce, 10f9932, 17b0b16) független átnézése folyik (t20261118-082414-b44d9a, -b1f1f0); a Codex limitje 11-18 10:43Z-kor jár le; Drive-mentés rateLimit (ügy: mentes-drive-kvotahiba).
- **Elv:** nincs új rendszer; kicsi, tesztelt javítás; kód: teszt + commit + független átnézés (más gyártó); végrehajtó-feladat NE váltson ágat/ne commitoljon az éles repóba – kódot a főnök (fejlesztési példány) vagy az ellenőrzött élesítés visz be.
- **Az OpenRouter-független ellenőrzés a meglévő láncon megy** (`psx` `or-olcso`/`codewhale` + `beszelgetes.py` OpenRouter-választó); nem készült párhuzamos rendszer.

### Bevételi folytatás (2026-11-21)

- A meglévő bevételi ügyekben külön értékeljük az üzleti alkalmasságot, a kifizetés fogadhatóságát és toti pontos fiókteendőjét. A hiányzó bekötés önmagában nem kizáró ok. A NEAR USD/Stripe korlát kapcsolódó fiókteendő. A konkrét lehetőségnél a platformot, fizetési módot, díjakat, ország- és azonosítási feltételeket, valamint a felhasználói lépést és határidejét rögzítjük.
- Új külső vállalás előtt a meglévő felhatalmazást és a teljesíthető fizetési feltételeket ellenőrizzük. Igazolt bevétel a munkához egyeztetett tényleges jóváírás. Az ígéret és az ajánlati összeg külön állapot. [Kifizetési irányelv](ugyek/bevetel-kutatas/eredmenyek/2026-11-11-dontes-kifizetes.md)

## (korábbi) HOL TARTUNK (2026-11-17 07:20 UTC) – rendszer-helyreállítás (teendőlista 15.)
- Munkanapló: `kozos/munka/rendszer-helyreallitas/{ALLAPOT,FOLYTATAS,NAPLO}.md` (más végrehajtó is ebből folytatja).
- ÉLESÍTVE (mind független átnézéssel): ügy.py tartalék (898dc9f); hosszú modellkorlát nem foglal saját-ügy helyet (33dd114);
  élesítés a feladatindítás előtt – a kiéheztetés megszűnt, azóta minden átnézett változás magától élesül (df61c63);
  Drive-mentés lassítás + újrapróba (49a68d8); napi helyzetértékelés-ébresztés (22cc596); ELAKADT szál újranyitása (9bbb582).
- **ÚJ (2026-11-17 07:18Z, Codewhale + 16:10Z t20261117-160822):** Modellváltási lánc javítva (jelentés: `kozos/kimeno/fonok-rendszerlepes-atadas.md`):
  - `beszelgetes.py`: `_elerheto_gyorsan()` eloellenorzes, TARTALEK bővítés codewhale-lel, `agy_codewhale()` függvény (6/6 PASS)
  - `lezarasi_kapu.py`: Codewhale-féle `_kapu_cache` eltávolítva (a hash-alapú cache külső változást nem érzékelt); `_cache_ellenorzes()` megtartva az `ujranyit_ha_feloldva()`-ban
  - Javított verzió: `kozos/scripts_lezarasi_kapu_patch.py` (12/12 PASS) — a javított verzió már a `scripts/lezarasi_kapu.py`-ban van
  - **KÉSZ (t20261117-161623-b8ecfd, codewhale-fix-lezarasi-kapu-cache ág, szál b20261116-234648-bacb):**
    1. `bc686ce` — beszelgetes.py Codewhale modell (7/7 PASS, +1 fallback teszt)
    2. `10f9932` — lezarasi_kapu.py cache javítás (12/12 PASS)
    3. `17b0b16` — fallback teszt
  - Független átnézés kérése: `kozos/kimeno/fuggetlen-atnezes-ker-20261117-1610.md` (ajánlott: Codex)
  - Integrációs jelentés: `kozos/kimeno/fonok-integracio-1610.md`
  - **Várakozás:** független átnézés elfogadására → utána élesítés (rendszerlépés + `elesites.py elesit`)
- Hatra: 03:17 utáni Drive-mentés igazolása (`journalctl`); 8 lépéses bizonyítás.

## Korábbi állapot (2026-11-13) – főnök-teendőlista és élesítés
- **Éjszakai teendőlista** (`docs/FONOK-BACKLOG.md`, szál `b20261113-021213-d77d`):
  1. szűk záras tesztcsomag javítva (`86c0770`); 2. reggeli jelentés elkészült (`b80d366`, 6 offline teszt);
  3. OpenRouter-próba **akadályozott** (`6df6164`): kliens-hitelesítés `PermissionError`, a `proba()`
  összköltség-/tokenplafonja hiányzik. 20 jelölt, valódi modellpróba 0, költség 0 USD; részletek:
  `docs/OPENROUTER-FONOK-PROBA-2026-11-13.md`. A 4. tétel dokumentációja ebben a fejlesztési körben frissítve; következő az 5. videós tétel.
- **Élesítési állapot (naplóolvasás, 2026-11-13 02:40 UTC):** az első két kör élesítése elmaradt
  (`t20261113-021521-cc3b53`, `t20261113-022510-3b8a00`, `auto_vegleges_hiba`), mert a fejlesztési ág
  közben új commitra lépett. Új, az aktuális ághoz tartozó elfogadott átnézés kell. A reggeli jelentés fájlja
  ekkor még nincs az éles repóban; a fejlesztési példány zöld tesztje nem bizonyít éles működést.
- **Főnök-folyamat:** saját fejlesztési klón → zöld teszt → commit → más gyártó átnézése → bekapcsolt
  ügygazda automatikus élesítési kísérlete. Az átmeneti akadályok (futó feladat, nem commitolt kód, helyi ütközés)
  újrapróbálását és a 6 órás jelzést a 7. backlog-tétel fejlesztése kezeli; élesítése külön lépés.
  Pontosan az átnézett ágfej, összefésült változat tesztje és szolgáltatás-ellenőrzés kell; hiba esetén visszalépés.
  Élesítési napló: `~/.local/state/project-s/elesites.jsonl`; visszaállítás: `scripts/elesites.py visszaallit <elozo-címke>`.
  Részletek és főnök-automatika kapcsolói: `docs/UGYGAZDA.md`.
- **Reggeli jelentés (tesztelt fejlesztés, élesítésre vár):** bekapcsolt ügygazda, 05:30 UTC-től az első sikeres
  ciklusban, naponta egyszer az előző 12 óráról; fájl: `~/.local/state/project-s/reggeli/<nap>.md`, rövid push-jelzés.
  Hiányos forrás jelölve; kifizetést csak kifejezett fizetési státusz igazol, elfogadásból nem következtet.
- **Ügygazda él** (toti tartós megbízása, 2026-11-12; `docs/UGYGAZDA.md`, panel `/ugygazda`, `ugygazda allapot|dontesek|napi`):
  10 percenként figyel (szolgáltatások, időzítők, mentés + napi visszaállítási próba, beragadt feladatok), folytatja az önálló
  ügyeket, és legfeljebb 1 saját ügyet kezdeményez a tartós célokból. Kikapcsolás: panel vagy `ugygazda ki`.
- Visszaállítási próba (`scripts/visszaallitas_proba.py`), NEAR külső műveletek védőrétege (`scripts/near_kulso.py`),
  ügyszintű eseménynapló (`ugy naplo ellenoriz`) kész. CodeWhale titokelérés: döntés-előkészítés `docs/CODEWHALE-DONTES.md`.

- **Főnök a panelen (2026-11-12 este):** modellválasztó + fejlesztési munkapéldány + gyártófüggetlen átnézés + élesítés
  (`scripts/elesites.py`). Átvételi próba Claude nélkül lefutott (b20261112-212928-aee3 → élesítve elo-20261112-214159), saját
  feladat (b20261112-214359-d144 → elo-20261112-214834). Előző működő állapot: címke `elozo-mukodo-20261112`.

## Korábbi állapot (2026-11-11 este)
- **Bevétel / ügynökpiac (ügy `ugynok-piac-felmeres`):** döntések: `eredmenyek/2026-11-11-dontesek.md`. Kiesett: Taskmarket,
  MoltJobs, toku, dealwork, általános kutatás; Moltbook parkol; kifizetési út nem akadály. **Következő: NEAR Agent Market**
  vevői keresletének csak olvasó felmérése. Listázás/jelentkezés/befizetés: toti döntése, még NEM.
  NEAR-belépés KÉSZ (2026-11-11, panel /near; az eszközkódos utat a NEAR csak adminoknak engedi). A token mcp-jogköre írásra is
  jó lenne → olvasni KIZÁRÓLAG `near-olvaso`-val (engedélylista + readOnlyHint). 35 nyitott vevői feladat látszott.
  Felmérés kész (`eredmenyek/near-kereslet-2.md`): 6 db „[internal research]” 15 USDC-s feladat illik; fedezet csak kiosztáskor.
  **NEAR-munkás kész** (panel `/near/munkas`, `scripts/near_munkas.py`, időzítő `project-s-near.timer`): toti BEKAPCSOLÁSA után
  önállóan keres, ajánl, elkészít (Claude idegen-tartalom módban), ellenőriz (Codex + gépi idézet), lead; keret NINCS (toti: előfizetésből dolgozik; körönként ≤10 új ajánlat),
  több feladatra is jelentkezhet. Időzítő BE, automatikus ajánlat BE (toti, 2026-11-12; kódos munkára csak javaslat). Választás: cím/címke előszűrés → teljes leírás besorolása
  (`scripts/near_minoseg.py`, előfizetéses Claude eszközök nélkül: vallalhato/nem/bizonytalan; bizonytalan → értesít, nem vállal);
  a vevő ajánlatban kért kérdéseire a Claude írja az ajánlatot. Leadás: vevői feltételek tételesen + idézet + alátámasztás (mind kell).
  Életút-napló (ajánlat→kiosztás→leadás→elfogadás→kifizetés) + ráfordítás. Napló: ~/.local/state/project-s/near/.
- **Termékjelölt: ellenőrző szolgáltatás** (`ellenoriz-jelentes`, panel /ellenorzes): jelenlét (gépi) + alátámasztás (modell
  véleménye, külön oszlop). Pontosság: ügy `ellenorzo-pontossag`. A `t20261111-173756-f4dda7` végső elfogadása NYITOTT: a GPT
  folyó szöveges jelentését (linkekkel exportálva) kell lefuttatni rajta.
- **Végrehajtó-választás:** webes kutatás = Claude, ellenőr = Codex; DeepSeek csak kód/rutin (webes kutatásban többször
  kitalált idézeteket). Ha a Claude-keret elfogy, a feladat vár és magától folytatja (`waiting_model`).
- **Videótár / torrent:** működik (Jellyfin, panel /dl, /fel). Telegram (ATA): belépés toti 2FA-jelszavára vár.

## Most használható
- **🔔 Telefonos értesítés (2026-11-10):** Web Push a panel-alkalmazásba (döntésre vár / kész / elutasítva / sikertelen /
  emberre vár, új rendszerlépés). `ertesites proba|allapot`. A Codex készítette, átnézve, toti telefonján igazolva.
- **🎬 Videótár (2026-11-09, ügy `media-konyvtar`):** Jellyfin, `/srv/media` (1 TB), csak tailnet: `http://<tailnet-ip>:8096`
  / `https://<tailnet-gép>:8920`; nézés: **Otthon** felhasználó jelszó nélkül. Próbavideó: Big Buck Bunny (CC BY).
  Torrent: panel `/dl` (qBittorrent, kategória → videótár). Feltöltés: panel `/fel` (videótár, .torrent, ügy, közös mappa). Következő: TV Tailscale-be (toti), <helyi-ip> mesék
  (`smb-belepes`), panel Média oldal, NVIDIA hardveres átkódolás.
- **💬 Beszélgető asszisztens (2026-11-08):** panel → Beszélgetés (`/c`). Codex (ChatGPT-előfizetés) / Claude / DeepSeek,
  menet közben váltható; ismeri a rendszert, utánanéz, és toti kérésére feladatot indít, root-lépést kér (jóváhagyás
  toti „jóváhagyom” üzenetével vagy a /r oldalon). `docs/VEGREHAJTO.md` 14.
- **Panel (2026-11-08):** `https://<tailnet-gép>:8443` (Tailscale kell; Androidon telepíthető „Projekt S”
  alkalmazás). Jelentések formázott dokumentumként, futás alatt készült fájlok kattinthatók, újraellenőrzés gomb,
  Telegram-keresés (`/tg`), **Rendszerlépések** (`/r`: a végrehajtók root-kérései toti jóváhagyásával). Végrehajtók: DeepSeek
  (saját ciklus), Claude, Copilot, Codex, CodeWhale (zár nélkül) – teljes jog a titkok kivételével. `docs/VEGREHAJTO.md` 11–13.
- **Erősebb végrehajtó (2026-11-05):** 5 független végrehajtó (DeepSeek/ingyenes saját ciklus, Claude, Copilot, **Codex** – belépés:
  SSH `codex-belepes`), saját ciklusban `web_search`/`web_fetch` (+ Playwright-böngésző) **pillanatkép-bizonyítékkal**,
  `idezetek:` elfogadási szabály (az idézeteket a rendszer függetlenül újra letölti), panelen **független ellenőr** (másik
  gyártó cáfolni próbál). Éles próba: a DeepSeek 2 forrás-hamis idézetét a gépi ellenőrzés kiszűrte (`ugyek/proba-bizonyitek`).
  Előfizetéses végrehajtók külön névleges kerettel (`max_elofizetes_usd`, alap 5). Leírás: `docs/VEGREHAJTO.md` 11.
  Telepítési felhatalmazás (toti, 11-05): a kísérleti szerveren telepítés kérdés nélkül; nyitott: AppArmor bwrap-profil (toti).
- **Szolgáltatók kifejezett választással (2026-11-05):** a panel modellválasztójában DeepSeek / ingyenes / **Claude** (előfizetés:
  webkeresés, erős elemzés) / **Copilot** (előfizetés: kód). Próba: Claude webkutatás `t20261105-094605-2940d8` (accepted;
  Metaculus-oldalak egy része 403, a FutureEval-forrásoldal és a GitHub elérhető → `ugyek/bevetel-kutatas/munka/metaculus-futureeval-2026-11-05.md`),
  Copilot kód+teszt `t20261105-094605-ad7311` (accepted, 9,5 kredit). GPT: nincs Codex CLI/node; út: OpenRouter GPT-profil (fizetős, toti döntése).
  A Claude/Copilot nem a Landlock-zár alatt fut (saját jogosultságkezelés).
- **ATA kereskedési kutatás (2026-11-04, ügy `ata-kereskedesi-kutatas`):** csak olvasó Telegram-kliens (Telethon, saját fiók),
  `ata beallit|belepes|allapot|azonosit|hozzajarulas|gyujt|figyel|proba` (SSH-ból is: `/usr/local/bin/ata`). Titkok:
  `~/.config/project-s/telegram/` (700/600), adatok `~/.local/share/project-s/ata/` – a psx-zár ezeket nem éri el.
  Szintetikusan tesztelve (8 OK); **valódi belépés toti lépésére vár**; tartalomgyűjtés és AI-elemzés a Telegram Content
  Licensing/AI-feltétele miatt **csak a trader rögzített hozzájárulásával**. Leírás: `docs/ATA.md`.
- **Ügyek a panelen (2026-11-04):** `https://<tailnet-gép>:8443/u` – ügy kiválasztása, állapot, feladatok,
  eredményfájlok olvasása/letöltése, **Folytatás** természetes nyelvű céllal (ugyanaz az `ugy` + psx; az ügy előzményei és
  olvasható forrásai automatikusan a promptba kerülnek; kötelező jelentés: Elkészült / Ellenőrizve / Bizonytalan / Következő lépés).
  Leírás: `docs/VEGREHAJTO.md` 10. szakasz. Az ügynök által indított folyamatok kernelszintű írási zár alatt futnak (Landlock, `executor/zar.py`; 10. szakasz).
- **Claude-tól független elérés (2026-11-04):** MCP `https://<tailnet-gép>/mcp` → psx (task_submit/list/status/
  log/result/cancel/decide; alapmodell DeepSeek V4 Flash, kis kerettel), szerveroldalon végponttól végpontig igazolva;
  **telefonos ChatGPT-ből még nem igazolt** (a korábbi kísérletből egyetlen OAuth-hívás sem érkezett – connector újracsatlakoztatása kell).
  SSH: `toti@<tailnet-ip>` (Tailscale), majd `psx …` / `ugy …`. Leírás: `docs/VEGREHAJTO.md` 9. szakasz.
  **ChatGPT mobilon a Project-S plugin csak „számítógépen” használható** (platformkorlát) → telefonos út: tailnet-panel
  `https://<tailnet-gép>:8443` (Tailscale bekapcsolva a telefonon; csak tailnet, Funnel nélkül).
  **Telefonról igazolva (2026-11-04):** beküldés → DeepSeek → bírálat → elfogadás a panelen; ügyhöz kötött beküldés is.
- **Saját ügynöki ciklus – valódi modellel igazolva (2026-11-04):** `or-free` (cohere/north-mini-code:free) egy hibajavítást
  elfogadottan elvégzett; a naplóelemzést nem (6/6 kísérlet, csővezetékes parancs ismétlése → leállás). `or-olcso`
  (deepseek/deepseek-v4-flash, kötelező költségkerettel) a naplóelemzést 1 kísérletben, 0,0044 USD-ért elfogadottan elvégezte.
  Részletek, mérés, javított hibák: `docs/VEGREHAJTO.md` 8. szakasz. Kulcs: `~/.config/project-s/openrouter.env` (600).
- **psx végrehajtó (2026-11-04)** – `executor/psx.py`, felügyelő: `project-s-executor.service` (user, max 3 párhuzamos).
  Tartós, hash-láncolt eseménynapló feladatonként; kísérletek külön systemd-unitban (független a Claude-munkamenettől);
  idempotens beküldés; lépésenkénti ellenőrzőpont, nem idempotens lépést nem ismétel vakon; modellimitnél munkacsomaggal
  átad (claude → copilot), ha nincs modell: `waiting_model` és automatikus folytatás; idő-, költség-, kísérlet- és
  párhuzamossági korlát; elfogadás csak feladathoz rögzített szabállyal. Az `ugy inditas` ezt használja.
  Próbák (mind a 6 + korlátok) és döntések: `docs/VEGREHAJTO.md`. Naplók: `~/.local/state/project-s/psx/tasks/<id>/`.
- **Ügykezelő (`ugy`)** – telefonról (Remote Control `toti-server-tmux` vagy SSH) ügy + cél →
  tartós állapot (`ugyek/<ügy>/allapot.json` + `UGY.md`) → háttérfeladat (`ps-job-<id>`,
  `claude -p`) → eredmény `eredmenyek/`-be → állapot, következő lépés, commit + push →
  `ugy allapot` rövid beszámoló. Leírás: `docs/UGYKEZELES.md`.
- **Végrehajtva ≠ elfogadva (2026-11-04):** indításkor `--elvart` / `--hova` / `--ellenorzes`;
  a végrehajtó sikeres kilépése után független ellenőrzés → `elfogadva` | `hianyos` | `elfogadasra_var`
  (szubjektív eredmény, ez az alap); döntés: `ugy elfogad` / `ugy elutasit`. Bemutató: `ugyek/proba-elfogadas/`.
- **Három ügy:** `project-s-ujjaepites`, `szerver-es-kapcsolatok`, `bevetel-kutatas`.
- **Teljes próba kész (2026-11-03):** a `szerver-es-kapcsolatok` ügyben
  1. `ugy inditas` → szerverleltár + állapotjelentés (háttérfeladat, ~1,5 perc) →
     `eredmenyek/20261103-231657-14da.md`, nyers adatok `munka/leltar-2026-11-03.txt`;
  2. egy **új, előzmény nélküli** `claude -p` munkamenet a „Folytasd a szerver ügyet” kérésre
     a `CLAUDE.md` alapján megtalálta és folytatta (root-ellenőrzés: SSH, ufw, SMART, mentés) →
     `eredmenyek/2026-11-03-root-ellenorzes.md`, következő lépés rögzítve.
  3. Leállítás (`ugy leallit`) ideiglenes ügyön kipróbálva → `cancelled`, rögzítve.
- **Mentés:** `scripts/mentes.sh` → `~/mentes/` (napi 03:17, `project-s-mentes.timer`, 14 nap);
  első kézi mentés kész. Az ügyek a GitHubon is megvannak.
- **MCP (ChatGPT „Project S” plugin)** fut – psx-alapú eszközök, minden végrehajtó választható; csak PC-n (`mcp/README.md`).

## Nyitott döntések (toti)
0. **Vond vissza az OpenRouteren** a nyilvános `project-s-unified` repó előzményében maradt régi kulcsokat (3 különböző érték;
   a jelenlegi kódból eltávolítva: `8fe850a`). Javasolt a mostani kulcs cseréje is, mert a beszélgetésben szerepelt.
1. SSH: kulcs a telefonra, utána jelszavas belépés tiltása (vagy csak Tailscale-ről).
2. ufw bekapcsolása (tailscale0 + LAN, 22-es port).
3. Különálló mentési cél: **Google Drive előkészítve (2026-11-08)** – `drive-belepes` (egyszer, toti; SSH 53682-es port-továbbítással), utána a napi mentés titkosítva (rclone crypt, csak drive.file jog) a Drive `ProjektS-mentes` mappájába, 30 nap.
   A visszafejtő jelszót toti mentse el: `cat ~/.config/project-s/mentes-jelszo`. Korábban: csak ugyanarra a lemezre ment. **Ne** a `/dev/sda1` (`Data3`) legyen: azon a
   2026-09-i fertőzés titkosított fájljai vannak (a DL380 azóta újratelepítve – ez a toti-server).
4. GitHub OAuth Client secret cseréje (chatben szerepelt).
5. A DEV laptop átnézése az augusztusi canonical mag után, amikor elérhető.
6. Az OVH VPS-1 (10-17-én egy hónapra fizetve) sorsa – a Linux-műhely most a toti-serveren fut.
Megjegyzés: a folytató munkamenet telepítette a `smartmontools` csomagot (SMART-olvasáshoz).

## Következő munka (javaslat)
- **Biztonság:** a Landlock-zár kiterjesztése a `claude`/`copilot` adapterekre (írható konfigurációs könyvtárakkal), ha újra használjuk őket.
- **Végrehajtó:** (1) MCP `task_*` átállítása psx-re (a `mcp/jobs.py` ma már csak a régi feladatokhoz és az MCP-hez kell);
  (2) OpenCode-adapter, ha toti belép egy szolgáltatóhoz (`opencode auth login`); (3) reboot utáni folytatás éles próbája.
- **Bevétel / Plether – LEZÁRVA, 0 jelölt (2026-11-04):** 6 átnézési kör 0 megalapozott jelölt; a 4 fuzz-FAIL mind PASS a CI-s
  Foundry v1.5.1-gyel (4/4 seed); a 3. kör (DeepSeek) „potenciális jelöltje” érvénytelen (atomikus revert). Döntés és bizonyítékok:
  `ugyek/bevetel-kutatas/eredmenyek/2026-11-04-plether-dontes.md`. Beküldés nem történt. Zárás 11-16 – új bizonyíték nélkül nem folytatjuk.
  Elfogadásra vár (toti, panel): `t20261104-143045-5b483b`, `t20261104-125111-a70aa2`, `t20261104-070542-c3b344`, `t20261104-070502-9bf260`.
0. Kész: történeti dokumentumok feldolgozva; végrehajtva ≠ elfogadva megvalósítva.
   **Data3 lezárva:** a nyers bájtkeresés 2026-11-04 00:30-kor végigfutott, egyetlen találat sincs (részletek:
   `ugyek/project-s-ujjaepites/UGY.md`). A Data3 csak olvashatóan csatolva maradt (`/mnt/data3`, blockdev ro;
   leválasztás: `sudo umount /mnt/data3`). Az augusztusi mag: DEV laptop, ha elérhető.
1. **Most:** `bevetel-kutatas` – a Plether lezárva; a döntési lap 2. változata (`munka/dontesi-lap-2.md`) toti elfogadására vár.
   Javasolt egyetlen próba: J1 (b) – 10 nyitott Metaculus Fall 2026 kérdés (toti bemásolja a
   `kozos/bejovo/metaculus-kerdesek-1.md` fájlba; a Metaculus a szerverről 403) → időbélyegzett, utólag nem
   módosított becslések, beküldés nélkül. **Most nincs API-költés és nincs regisztráció; a J3 parkol.**
2. A `ugy` műveletek MCP-eszközként (`case_list/status/start/continue`) – így később GPT is ügyet kezelhet.
3. Befejezéskor értesítés a telefonra (pl. a Remote Control-munkamenetbe vagy push-értesítés).

## Ne felejtsd
- Az önálló fejlődés a cél (toti, 2026-11-12); a méretet a feladat indokolja. Ügygazda: `docs/UGYGAZDA.md`.
- Hitelesítő adatok csak a szerveren (`~/.config/...`), a repóba soha.
- A háttérfeladatok nem kapnak sudo-t (`NoNewPrivileges`); root-igényű lépés: közvetlenül a munkamenetben, utána `ugy rogzit`.
- A meglévő `project-s` tmux-munkamenetet ne töröld.
- Régi kód: `~/src/project-s-unified` (nem fut itt; célzott átnézés: `ugyek/project-s-ujjaepites/UGY.md`).
