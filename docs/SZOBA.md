<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Szoba v1 – szerződés

A panel AI-csevegés és Szoba nézetében az „Új páros szoba” név és cél alapján két külön Git-klónt készít a szerver repójából (git clone --local --dissociate, a szobák .munkater mappájában). Fable kezd, legfeljebb 6 kör, körönként 900 másodperc. A „Futtató indítása” indítja a munkát. Az „Új csevegés a saját modellel” a külön beszélgetésindítót nyitja a sajat modellel.

Egy külön, privát állapotmappa szobánként. A két munkafa alapból a mappa szülőjének `astra/` és `fable/` alkönyvtára. Indításkor felülírhatók. A mappa megbízható, szerveroldali beállítás. A panel ne fogadjon útvonalat, munkamenet-azonosítót vagy adaptert az üzenetből.

```sh
python3 scripts/szoba.py indit MAPPA --cel "Ellenőrizhető cél" --elso fable
python3 scripts/szoba.py allapot MAPPA --json
python3 scripts/szoba.py uzen MAPPA --ki toti "Kiegészítés"
python3 scripts/szoba.py lep MAPPA
python3 scripts/szoba.py fut MAPPA
python3 scripts/szoba.py leallit MAPPA
```

Az indit csak létrehoz, meglévőt sosem ír felül. Opcionális kapcsolói `--astra-munkafa`, `--fable-munkafa`, `--astra-munkamenet`, `--fable-munkamenet`, `--korplafon` (6), `--idokeret-s` (600/kör). A lep legfeljebb egy indítás, fut a megállásig. Kimenet JSON, foglalt futtató 2-es kilépéssel. A leallit az újabb köröket tiltja, a már lefoglalt kör visszatérhet. Azonnali megszakításhoz a szolgáltatás teljes folyamatcsoportját kell leállítani.

## Átadás

Az utolsó nem üres sor önmagában, kódkeret nélkül, pontosan egyszer:

```text
SZOBA_JSON {"kinek":"astra","allapot":"folytat","keres":"Ellenőrizd a tesztet."}
```

A folytat címzettje kizárólag a másik résztvevő. A kesz és emberre_var címzettje toti. A keres kötelező, 1–1000 karakter. Hibás vagy hiányzó átadás, hibás kilépés, időtúllépés vagy bizonytalan indítás után emberre_var, automatikus ismétlés nélkül. A válasz emberi része és a kérés a következő promptba kerül. Toti üzenete a következő még le nem foglalt körben jut el a soros félhez. Egy üzenet nem indít újra megállt szobát.

## Állapot és illesztés

`allapot.json` a teljes, atomikusan cserélt pillanatkép, benne a megőrzött körök és üzenetek. `allapot.lock` rövid írási zár, `futo.lock` kizárólagos a lep/fut teljes idejére. Az indítási szándék a külső hívás ELŐTT tartós. Ha nincs futtató, de a mező szerint kör futott, a nézet emberre_var állapotot mutat, a következő lep/fut ezt rögzíti. Újraindítás csak befejezett átadásból automatikus. A bizonytalan kört ember vizsgálja ki, új munkához új mappa kell.

Az allapot --json és a Python `allapot(Path)` fő mezői:

- `allapot` = var | fut | kesz | emberre_var | leallitva, `ok` a megállás oka, `cel`, `kovetkezo`, `inditasok`, `korplafon`, `idokeret_s`, `letrehozva`, `utolso_commit`, `fejek` (résztvevő → SHA), `kezdo_fejek` (az induláskori fejek, a jelentés commitablakához; régebbi szobában hiányzik), `keret` (adapter alakja), `stop` logikai.
- `korok[]` mezői `sorszam, ki, kezd, vege, valasz, atadas, rc, idotullepes, koltseg_usd, naplo`. Futáskor az eredménymezők null értékűek. `uzenetek[]` mezői `ki, ido, szoveg, kor` (átvételig null). Idők UTC ISO. Munkamenet és munkafa csak a privát fájlban. A panel a megjelenített szöveget titokszűrje, naplóútvonalat ne adjon tovább.
- Python `indit(mappa, cel, elso, *, munkafak=None, munkamenetek=None, korplafon=6, idokeret_s=600)`, `uzen(mappa, szoveg, ki="toti")`, `leallit(mappa)`, `lep(mappa, adapter=None)`, `fut(mappa, adapter=None)`.
- Alapadapter `szoba_adapter`, változatlanul `keret()` és `futtat(resztvevo, prompt, munkafa: Path, idokeret_s, munkamenet)`. A szolgáltatás állítsa be az adapter saját szobánkénti keretnyilvántartását. A három százalék maximuma számít. Hiányos mérés megállít. A 80% és a 45 perc körindítás előtti korlát. A futó kör időkorlátját az adapter érvényesíti. Élesítést a Szoba nem végez.

## Indítás előtti ellenőrzés

Az alapadapter mindkét függvényének átadjuk a Fable-adapterben támogatott `naplo_dir=mappa/naplo` kulcsszavas paramétert. A befecskendezett tesztadapternek elegendő az eredeti ötparaméteres futtat és a paraméter nélküli keret. Ha a valódi Fable-körből hiányzik a listaár, nincs újabb indítás. Ha a kész jelzés előtt olvasatlan üzenet érkezett, `olvasatlan_uzenet` miatt emberre várunk. A CLI az allapot kivételével csak rövid állapotot ír a szolgáltatás naplójába.

A korlátok a körhatáron hatnak. A fejeket a két helyi Git-munkafa HEAD-je alapján figyeljük. Új leszármazott észlelésekor indul újra a 45 perc, visszatekert vagy eltérő ágtörténetnél megállunk. Az óra a megfigyelés idejét méri. A fájlzár az adott mappát védi, ezért ugyanazt a munkamenetet vagy munkafát másik futtatóhoz ne rendeljük egyidejűleg. A JSON-fájl és a zárak a folyamatok közötti együttműködést szolgálják. Azonos felhasználóként futó folyamatokkal szemben nem biztosítanak elkülönítést.

Próba az éles adapter betöltése nélkül: `python3 scripts/test_szoba.py` és `python3 scripts/test_szoba_szabaly.py`. A tesztek ideiglenes Git-repókat használnak, a kilövési próbában önálló gyermekfolyamat fut. A megszakadt kör után a munkafát, a privát naplót és a még élő folyamatokat együtt kell ellenőrizni.

## Szolgáltatásréteg: folytatás és feladatsor (`scripts/szoba_szolg.py`)

A szobák név szerint élnek az állapotmappában (`~/.local/state/project-s/szobak/<név>/`, felülírható: `SZOBAK_DIR`). A futóciklus felhasználói systemd-egység (`szoba-<név>.service`). A réteg saját adata a szobáról a `szolg.json` (első résztvevő, leszármazás), a mag `allapot.json` fájlját nem bővíti.

```sh
python3 scripts/szoba_szolg.py uj NÉV --cel "…" --munkater MAPPA [--elso fable] [--korplafon 6] [--idokeret-s 900]
python3 scripts/szoba_szolg.py indit NÉV | allit NÉV | allapot [NÉV]
python3 scripts/szoba_szolg.py folytat NÉV [--megjegyzes "…"] [--ne-indits]
python3 scripts/szoba_szolg.py sor indit MAPPA --munkater MAPPA [--elso fable] [--korplafon 8] [--idokeret-s 1500] [--astra-munkamenet-fajl F]
python3 scripts/szoba_szolg.py sor allapot | sor allit | sor lep | sor fut
```

A résztvevők modellje indításkor adható meg: `SZOBA_FABLE_MODELL=claude-sonnet-5-5 python3 scripts/szoba_szolg.py sor indit …` (a sor és a szoba egysége is megkapja; ugyanígy `SZOBA_ASTRA_MODELL`, `SZOBA_FABLE_PLAFON_USD`). Az alap a két egyenrangú társ: Fable 5.2 + Astra 6.3 (toti, 12-26: ez volt a leghatékonyabb).

### Folytatás

A megállt szoba nem indul újra (a mag szerződése változatlan: bizonytalan kör után új mappa kell). A `folytat NÉV` ezt az új szobát hozza létre `<gyökér>-2`, `-3` … néven:

- Csak megállt, nem kész szobát folytat (`emberre_var` bármely okkal – megszakadt, bizonytalan, hibás kilépés, időtúllépés, kerethatár, körplafon, nincs új commit – vagy `leallitva`). Elutasítja: a kész szobát; azt, amelynek él a futtatója (systemd-egység vagy tartott `futo.lock`); a `var` állapotút (az nem állt meg, az `indit` viszi tovább); és azt, amelynek már van folytatása (a lánc végét kell folytatni).
- Örökli a munkafákat, a munkameneteket, a körplafont és az időkeretet. A cél az EREDETI cél (láncban sem halmozódik) és egy `FOLYTATÁS:` szakasz: az előző szoba neve, a megállás oka, az utolsó érvényes átadás (ki → kinek, kérés), a félbemaradt kör résztvevője, munkafánként az ág, a fej és a nem commitolt változások listája (legfeljebb 15 sor), toti át nem vett üzenete és az opcionális megjegyzés.
- Az első résztvevő: megszakadt (átadás nélküli) kör után ugyanaz, aki dolgozott; érvényes `folytat` átadás után a címzett.
- A létrehozást a `.szolg.lock` sorosítja: egyidejű hívásokból egy folytatás lesz. A `szolg.json` a szoba előtt készül el, így a félbemaradt létrehozást a következő hívás ugyanazon a néven fejezi be. Idegen, véletlenül azonos nevű szoba nem számít folytatásnak (a következő szabad számot kapja).
- Az `allapot` kimenetében `folytatas` = `{elozo, gyoker, sorszam, ok}` (vagy null) és `folytatta` = a folytató szoba neve (vagy null).

### Feladatsor

Egy sor van. A célmappa `*.txt` fájljai név szerinti sorrendben egy-egy szobát adnak; a szobanév a fájlnév a kiterjesztés és a vezető számelőtag nélkül (`10-szoba-tartos.txt` → `szoba-tartos`). A kész feladat célfájlja a mappa `kesz/` almappájába kerül. Az állapot a lemezről következik (célmappa + a szobák folytatási lánca), a `szobak/_sor/sor.json` csak beállítás, kijelzés és napló – ezért újraindítás (vagy a `sor.json` elvesztése) után ugyanott folytatja, és semmit nem indít kétszer.

Egy lépés (`sor lep`; a `sor fut` ezt ismétli 30 másodpercenként – `SZOBA_SOR_LEPES_S` – a megállásig) az aktuális feladat láncának utolsó szobáját nézi:

| A szoba | A sor teendője |
|---|---|
| nincs még | létrehozza (a szándék előbb tartós), a következő lépés indítja |
| `var`/`fut`, él a futtató | vár |
| `var`, nincs futtató (első indítás vagy gép-újraindulás két kör között) | ugyanazt indítja tovább; 3 sikertelen indítás után emberre vár |
| `kesz` | célfájl → `kesz/`, jön a következő |
| megállt gépi okból, ez az első megállás | 120 mp türelmi idő (`SZOBA_SOR_TURELEM_S`), majd megvárja, hogy a Codex-keret (ötórás és heti maximum) a határ alá essen (`min(SZOBA_KERET_HATAR, 95)`; a lejárt ablak 0%), és egyszer folytat (`folytat`) |
| folytató szoba is megállt | `emberre_var`: „második megállás” |
| a résztvevő embert kért, vagy olvasatlan toti-üzenet maradt | `emberre_var`, folytatás nélkül |
| `leallitva` | a sor is `leallitva` |

A sor állapotai: `fut`, `folytatasra_var`, `keretre_var`, és a futóciklust befejező `kiurult`, `emberre_var`, `leallitva`. Egyszerre egy futtató: a `_sor/futo.lock` a lépés/futás teljes idejére kizárólagos (foglaltnál 2-es kilépés), a `sor indit` élő futtató mellé nem indít másikat. A `sor allit` (vagy egy `ALLJ` nevű fájl a célmappában) után nem indul új szoba és új folytatás; a már futó szoba végigfut – azt az `allit NÉV` állítja meg. Emberi beavatkozás után (pl. kézi `folytat`, vagy a kérdés megválaszolása új szobában) a `sor indit MAPPA` ugyanonnan megy tovább: a sor a lánc végét követi.

A sor egysége `szoba-_sor.service`, így a `sor` nevű szoba külön futtatható. Futó sor beállításait csak leállítás után lehet módosítani. A leállítás és az egyes indítások közös állapotzárat használnak. A sor a kész szoba futtatójának kilépését is megvárja. Ha bármelyik Codex-ablak nem mérhető, a sor `keretre_var` állapotban újramér, így megőrzi az egyszeri folytatást.

Minden új feladatnak adj egyedi szobanevet. Azonos név és azonos cél esetén a sor a korábbi munkát veszi alapul. Eltérő cél esetén emberre vár, a fájl a helyén marad. A Fable-keret szobánként újraindul. A folytatás örökli a korábbi munkameneteket, ezért megszakadás után a munkafán is ellenőrizni kell, mi készült el.

A panel Szoba-nézete (`mcp/cc_szoba.py`) a listán és a részleten mutatja a folytatási kapcsolatot (melyik szoba folytatása, miért állt meg az előző; melyik szoba folytatta), a lista tetején pedig a feladatsort (mi fut, mi vár, mi kész, rövid napló) – csak fájl- és szobanevekkel. A sort a panelről indítani vagy leállítani nem lehet.

Próba: `python3 scripts/test_szoba_szolg.py` (szimulált adapter, systemd nélkül: megszakadt kör → folytat → kész; egyidejű folytatás; kettős futtató kizárva; újraindítás utáni viselkedés).

### Ébresztő a szolgáltatói keret miatt megállt szobákhoz (2027-01-02)

`scripts/szoba_ebreszto.py`, időzítő: `szoba-ebreszto.timer` (5 percenként, modell nélkül). `figyel NÉV [--modell claude-opus-5-6]` után a szobát és folytatásait nézi: ha az utolsó kör rövid keret-hibaüzenettel állt meg, a jelzett nullázódás után 3 perccel `folytat`-ot hív (naponta legfeljebb 6-szor). Más okból megállt szobához nem nyúl. Kész szobát elenged. Ok: 01-01-jén 23:33-kor a Claude-keret a szobákat és a felügyelő munkamenetet egyszerre állította meg.

## Többmodelles csevegőszoba (2026-12-29)

A **Beszélgetések (AI) → Új csevegőszoba** útvonalon név és legalább egy résztvevő kell. A nevet külön tároljuk a véletlen azonosítótól. A páros munka mappáit, Git-klónjait és futtatóját a csevegés nem használja. A tagok száma legfeljebb 12. Egy üzenet legfeljebb 8000 karakter.

### Modellpróba

A szerveren a repó gyökerében az üzemeltető futtatja a `python3 scripts/cseveges.py proba` parancsot. **Élő hívásokat indít**, a fizetős modellek költségét a próba külön méri. A `beszelgetes.panel_agyak` által elérhető, önálló szöveges adapterrel rendelkező modellek kapnak magyar próbakérdést. Az OpenRouter-azonosítók egyszer szerepelnek. A Saját-Főnök és a CodeWhale beszélgetési próbája az alapmodelljüket használja, a munkaút jogosultságait ez a próba nem ellenőrzi. A választóban látható az árkategória és a kizárás oka. Elérhetőség vagy modell változásakor ismételd meg a próbát.

A `$PS_STATE_DIR/cseveges` (alapból `~/.local/state/project-s/cseveges`) könyvtárban a `probak.json` tartalmazza az eredményt, a magyar köszönés ellenőrzését, az időt és az USD-költséget. A teljes próbaválasz nincs benne. A szobák külön JSON-fájlok, íráskor fájlzárral és atomikus cserével. Az archívum megőrzi a beszélgetést.

### Válaszok és költség

A Küldés gombbal a szerver minden címzettnek külön `ps-csevego-*.service` egységet indít. A modell a kérdésig rögzített beszélgetés utolsó 24 000 karakterét kapja. A hibasorokat kihagyjuk. A válaszok érkezési sorrendben kerülnek a naplóba. Az eltávolítás, leállítás és archiválás érvényteleníti a függő válaszokat és leállítást kér az egységektől. Másik rendszerindítás vagy 500 másodperc után a megmaradt függő sor félbeszakadtként jelenik meg. Újrapróbálni kézzel lehet, az eredeti kérdésig látott előzményekkel.

A Küldés és a reakciókör szöveges adapterei (`scripts/csevego_modell.py`) csak szöveget adnak vissza. A helyi modell és az OpenRouter üres eszközlistát kap, a saját modell helyét várakozás nélkül foglaljuk. A Claude és a Copilot üres eszközkészlettel fut, a Codex olvasási módban, szűk zárral és letiltott shell-, web-, alkalmazás- és többügynökös funkciókkal. A szerver a modell szövegét nem értelmezi műveletként.

A fizetős keret alapból szobánként 0,50 USD, a Résztvevők alatt módosítható. Szöveges küldés előtt a szerver a bemenet UTF-8 mérete, 512 token ráhagyás, 6000 kimeneti token (a gondolkodással együtt) és a szolgáltatóhoz is továbbított árplafon alapján foglal. A válasz után a ténylegesen jelentett összeg számít. Ismeretlen költségnél a lefoglalt összeg zárolva marad, külön látszik. Az előfizetéses és ingyenes válaszokat a dollárkeret nem tiltja le.

Offline ellenőrzés álmodellekkel és 393 px széles Chromium-ablakban a `python3 scripts/test_cseveges.py` paranccsal végezhető.

### Írás a ChatGPT pluginból (2026-12-31)

A `rooms_read` a csevegő- és a munkaszobákat olvassa, a `rooms_write` csak csevegőszobába ír. A nevet a szerver rögzíti („ChatGPT”), toti nevében nem írhat. Korlátok (`scripts/cseveges.py`, `KULSO_*`): naponta 3 új szoba, szobánként 0,20 USD kerettel; óránként 30 hozzászólás; egyszerre legfeljebb 4 megkérdezett tag, egy-egy eszköz nélküli szöveges válasszal. „Oldjátok meg”, tag- és keretmódosítás, leállítás innen nem indítható.

A pluginból érkező szöveg minden sora `> ` idézetként kerül a modellek elé, hogy ne látszhasson toti vagy más résztvevő megszólalásának. A válasz `failed` mezője a nem elinduló tagok száma, a kudarc oka a szoba utolsó soraiban olvasható. Elutasított kérés után új `request_id` kell.

### Ötletelj (2026-12-31)

A **Beszélgetések (AI) → 💡 Ötletelj** gomb új szobát nyit: a saját modell kreatív beállítással (1,1-es hőmérséklet, „bátor feltaláló” szerep) három ötletet ad, utána egy másik modell (Codex, tartalékként GLM vagy Claude) megmondja, melyik csinálható meg, és kijavítja a magyarságát. A szobában a **💡 Új ötletek** a beírt kéréssel folytatja. Ok: vak mérésben a kreatív beállítás kétszer újszerűbb, de kevésbé megvalósítható ötleteket adott (`ugyek/sajat-vegrehajto/eredmenyek/otletfeladatok-20261231.md`).

### Oldjátok meg

A [soros munkamenet](CSEVEGO-MUNKA.md) a meglévő Főnök-agyakat használja. A közös munkapéldányt egy résztvevő írhatja egyszerre. A saját Főnök a külön `-sajat` klónjában marad. A szoba hat átadás vagy résztvevőnként két kör után megáll.
