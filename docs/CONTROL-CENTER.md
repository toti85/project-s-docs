<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Control Center 2.0 (`/cc`)

A panel új, egyoldalas felülete: valós idejű áttekintés és irányítás telefonról és gépről. Ugyanabban a
szolgáltatásban fut (`project-s-panel.service`), ugyanazzal a hitelesítéssel (tailnet + Tailscale-identitás), és a
meglévő psx / ügygazda / rendszerlépés / S Bridge függvényeit hívja – **nincs külön irányítórendszer és nincs külön
állapot**. A klasszikus oldalak változatlanok.

| Fájl | Szerep |
|---|---|
| `mcp/cc_adat.py` | adatréteg, csak olvas: psx-eseménynaplók, ügygazda, élesítési napló, mentések, S Bridge, systemd, /proc |
| `mcp/cc.py` | HTTP: `/cc`, `/cc/s/*`, `/cc/api/*`, élő folyam (SSE), író műveletek + hash-láncolt műveletnapló |
| `mcp/cc_eszkoz.py` | terminál, fájlok, S Bridge-vezérlés, böngésző, ügyrészlet, feladatindítás, beállítások |
| `mcp/static/cc/` | a felület (építőlépés nélküli JS + CSS; külső függőség nincs) |
| `executor/tests/test_panel_cc.py` | egységtesztek elkülönített állapottal |
| `scripts/cc_bongeszo_proba.py` | valódi böngészős próba (mobil + asztali; `--izolalt` a műveletekhez, `--elo URL` a bejáráshoz) |

## Nézetek
Áttekintés (teendők, riasztások, futó feladatok, idővonal) · Feladatok és feladatrészlet (idővonal, lépések, szabályok,
kimenet, döntés) · Ügyek · Kapcsolati térkép (ki kinek dolgozik, élő állapottal) · Ügygazda · Rendszerlépések ·
Modellek és költség · Önállóság · Élesítés és mentés (visszaállítási próbák, címkék) · Rendszer (erőforrás, egységek,
journal) · Napló (minden forrásban keres) · Értesítések · S Bridge (telefon) · Terminál · Fájlok · Böngésző ·
Főnök-szálak · Beszélgetések (AI) · Beállítások.

## Beszélgetések (AI) – S Dialogue (2026-12-03)
Csak olvasó nézet a központi üzenetsor (`executor/uzenetsor.py`) AI–AI beszélgetéseiről (`#/beszelgetesek`, menü: Eszközök).
- **Adat:** `GET /cc/api/beszelgetesek?resztvevok=chatgpt,claude&q=…&limit=30` → `cc_adat.beszelgetesek()`. Szál = az üzenet
  `szal` mezője; a szálon belül a `valasz_erre` lánc szerinti mélységi sorrend (`szint`), testvérek időrendben. Üzenetenként:
  `id, szal, valasz_erre, melyseg, felado, cimzett, tipus, prioritas, ugy, cim, tartalom` (teljes), `allapot, kritikus,
  letrehozva, frissitve, archiv, szint`. Szűrés: `resztvevok` (alap `chatgpt,claude`: olyan szál, amelyben van e kettő
  egymás közti üzenete; `mind` = minden), `q` (kis-/nagybetű-független részszöveg bármely üzenetben), `limit` (1–100).
  Ismeretlen résztvevő → 400.
- **Titok:** csak a felsorolt oszlopok kerülnek ki – `lease_id`, `lease_*`, `idempotencia_kulcs`, `kulso_ref` soha; a címben és
  a tartalomban a kulcs-/tokenmintákat (`sk-…`, `ghp_…`, Bearer, JWT, privát kulcs, `token=…`, `lease_id=…`) `[KITAKARVA]` váltja.
- **Csak olvas:** a tárat `mode=ro` SQLite-kapcsolattal nyitja (nem hoz létre fájlt; ha nincs tár: üres lista + `hiba`); új
  írási művelet nincs, a hitelesítés a meglévő panel-hitelesítés. Út: `CC_UZENETSOR_DB` → `$PS_STATE_DIR` → `CC_ALLAPOT_DIR`
  alatti `uzenetsor/uzenetsor.sqlite3` (ugyanaz, amit az író használ).
- **Felület:** szálanként lenyitható kártya, buborékok feladó szerint (ChatGPT balra, Claude jobbra), állapot-, típus- és
  kritikus-jelvény; mobilon teljes szélességű buborékok. Minden szöveg a `CC.h` segéddel szövegcsomópontként kerül a DOM-ba
  (nincs `innerHTML`). Frissítés: az SSE `uzenetsor` ujjlenyomata (az SQLite-fájl és a `-wal` mérete/ideje).
- **Teszt:** `scripts/test_panel_cc_dialogue.py` (a `scripts/tesztek.sh` része).

## Élő működés
A `/cc/api/elo` SSE-folyam 2 mp-enként összeveti a források ujjlenyomatát, és csak a megváltozott nézetek nevét küldi;
a kliens azokat tölti újra. Megszakadáskor magától újracsatlakozik (EventSource), három hiba után 5 mp-es lekérdezésre
vált, alvásból visszatérve azonnal frissít. A folyam 10 percenként szándékosan zár (nem marad árva szál).

## Adatok hitelessége
Minden szám a szerver állapotából számolódik; ami nem olvasható, az „–” vagy hibaüzenet – becsült vagy kitalált érték
nincs. A költségnél a fizetős (OpenRouter stb.) és az előfizetés-egyenértékű összeg külön látszik.

## Író műveletek és jogosultság
- `POST /cc/api/muvelet` (JSON) – munkamenet-token (`X-CC-Token`), Origin-ellenőrzés, kötelező JSON tartalomtípus.
- Minden művelet a `~/.local/state/project-s/cc/muveletek.jsonl` hash-láncolt naplóba és a panel-auditba kerül
  (fájltartalom, eszköztoken nem). Ellenőrzés: Beállítások → Műveletnapló, keresés: Napló → Control Center műveletek.
- Feladat: leállítás, elfogadás/elutasítás, folytatás, új kísérlet, új feladat (ügyhöz kötve `ugy.inditas`).
- **Terminál:** `zárt` mód = a végrehajtókkal azonos Landlock-zár (`executor/zar.py --teljes`: titok és sudo nélkül);
  `teljes` mód = zár nélkül, a panel felhasználójaként; root = rendszerlépés-kérés → jóváhagyás. Időkorlát (alap 120 mp,
  legfeljebb 1 óra), 8 MB kimenetkorlát, leállítható; titokgyanús környezeti változók nem öröklődnek.
- **Fájlok:** olvasás a saját könyvtár alatt a titokmappák (`~/.config`, `~/.ssh`, …) és titoknevű fájlok kivételével;
  írás csak a munkaterületeken (`kozos/`, `ugyek/`, `~/work`, média, `/tmp`). Az éles repó kódja innen **nem írható** –
  az a független átnézés + élesítési kapu útja. Törlés és felülírás előtt a régi változat a kukába kerül
  (`~/.local/state/project-s/cc/kuka/`).
- **S Bridge:** megfigyelő parancs azonnal; író parancs egyszeri, 10 perces, arra az egy feladatra szóló jóváhagyással;
  vészleállító; eszköztoken kiadása (egyszer látható) és visszavonása.

## Kezdőlap és visszaállítás
A panel `/` címe a Control Centerre irányít. Visszaváltás: CC → Beállítások → Kezdőlap → Klasszikus panel (azonnal hat,
`~/.local/state/project-s/cc/beallitasok.json`). A klasszikus feladatlista mindig elérhető: `/regi`. A teljes kód
visszaállítása: `python3 scripts/elesites.py visszaallit <elozo-címke>`.

## Tesztelés
```sh
python3 -m unittest executor.tests.test_panel_cc            # a scripts/tesztek.sh része
python3 scripts/test_panel_cc_dialogue.py                   # S Dialogue, a scripts/tesztek.sh része
~/.local/opt/bongeszo-venv/bin/python scripts/cc_bongeszo_proba.py --izolalt
~/.local/opt/bongeszo-venv/bin/python scripts/cc_bongeszo_proba.py --elo http://127.0.0.1:8820
```
A paneltesztek fájlneve `test_panel_*` legyen: a közös futásban a `test_kerelem` után töltődnek be, különben a psx
modulszintű `PSX_HOME`-ja az élő állapotra mutatna.

## „Ma” nyitóképernyő – Időgép (2026-12-20)
A `/cc` kezdőlapja (`#/` = `#/ma`): mi történt egy időablakban. Motor: `scripts/idogep.py` (`osszefoglalo`, `ugy_kulonbseg`; séma: [IDOGEP.md](IDOGEP.md)),
adapter: `cc_adat.idogep()` / `idogep_ugy()`, nézet: `mcp/static/cc/cc-ma.js` (a `cc-eszkozok.js` ELŐTT töltődik, mert az indítja a felületet).
- `#/ma/<tavol|24|72|168>` – időablak; a „távollét” az előző látogatás óta eltelt idő (böngészőben tárolva, legalább 6 óra, legfeljebb 14 nap).
- `#/idogep/<ügy>/<mód>/<tol>/<ig>` – egy ügy két időpont közti különbsége (állapot, következő lépés, utolsó összefoglaló, feladatszám) és eseményei.
- Csak olvas; hibás időablak vagy ügyazonosító → 400; a motor hibája nem dönti meg a kezdőlapot (`hiba` mező). A korábbi Áttekintés: `#/attekintes` („Műszerfal”).
- Teszt: `python3 scripts/test_idogep.py`, `python3 scripts/test_panel_cc_idogep.py`. Próbapanel külön porton: `PANEL_PORT=8829 python3 mcp/panel.py`.

### Vállalások a Ma képernyőről

Az „Amit az S megígért” gomb külön nézetet nyit (`#/vallalasok`, GET `/cc/api/vallalasok`). A Ma időablakától független, teljes lista csak megnyitáskor töltődik be. Elöl a függő vállalások, majd az utolsó állapotváltozás szerint a többi. Állapotszűrés, szöveges keresés és tízes lapozás helyben.

A `mcp/cc_vallalas.py` a `PSX_KAPU_DIR` vagy az állapotkönyvtár `fonok-auto/kapu/*.json` fájljainak `vallalasok` mezőjét olvassa. Azonosító a szál és a sorszám együtt. Igazolást a kapu mentett `bizonyitva` rekordja, lejáratot és visszavonást az `archivalva` rekord jelöl. A kapu háromnapos alapértéke archiválási szabály. A vállalás ideje látszik, teljesítési határidőt a forrás nem tárol. A hiányzó könyvtár és a hibás tételek külön jelzést kapnak.

A nézet nem hívja a kaput és nem futtatja újra az ellenőrzéseket. A tárolt igazolás a korábbi ellenőrzésre vonatkozik. A parancs szövege és nyers kimenete rejtve marad. Csak meglévő, közvetlen Markdown-jelentés vagy dokumentáció nyitható meg a jelenlegi fájlra mutató hivatkozással. A cél részlépései, az ügyirat következő lépése és az ügygazda javaslatai külön fogalmak.

## Szoba (2026-12-20)
A „Beszélgetések (AI)” nézet tetején (külön menüpont nincs; `#/szobak` lista) és `#/szoba/<név>` (állapot, cél, keret, a munkafák feje, körök és toti üzenetei egy idővonalon). Adat: `mcp/cc_szoba.py` → `scripts/szoba_szolg.py`
→ `scripts/szoba.py`; a panel csak szobanevet fogad, a szöveg titokszűrt, naplóútvonal és munkamenet-azonosító nem megy ki. Műveletek (CC-műveletnapló):
`szoba_uzen` (a soron következő kör kapja meg; megállt szobát nem indít újra), `szoba_allit` (új kör tiltása + az egység leállítása), `szoba_indit`
(a futóciklus indítása, ha áll). Teszt: `python3 scripts/test_panel_cc_szoba.py`. Leírás: [SZOBA.md](SZOBA.md).

### Mihez kellesz tényleg te?

A Ma képernyőről nyíló `#/dontesek` a `GET /cc/api/dontesek` pillanatképét mutatja. A forrás az ügygazda `allapot.json` fájljának `dontesi_sor` mezője. Az összesítés és a nézet csak olvas. A panel a nyers parancsokat elhagyja, a szöveget szűri. Csoporton belül ügyenként nyithatók meg az eredeti tételek. Az „Az ügy összes tétele” gomb a többi csoportban is erre az ügyre szűr.

A sorrend típusalapú. A figyelők és az időzítőhibák külön műszaki blokkba kerülnek, a motor függő darabszáma ezeket is tartalmazza. Az érintett nyitott ügyek száma az újratervezés lehetséges akadályát jelzi, egy ügy több csoportban is szerepelhet. A valószínűleg már nem aktuális tételeknél látható az állapot vagy a kapcsolódó naplóesemény. Egy másik feladat elfogadása önmagában nem elég az átsoroláshoz.

## Energia és Riasztások (2026-12-30/31)
- **Energia** (`cc-energia.js`): a négy gyári inverter összesített és egyenkénti adatai, 24 órás görbe; csak olvas.
- **Riasztások** (`cc-riasztas.js`, `riasztas_hang` · `riasztas_proba` · `riasztas_nyugta`): élő sürgős riasztások és a hibajelentésük; „Láttam, ne csengessen tovább” csak a képernyőn látott riasztásokat nyugtázza.
  A hangos jelzést csak toti kapcsolhatja be, egy telefonra; a teljes kikapcsolás rákérdez, mert utána semmilyen bajnál nem cseng a telefon.

## Csevegőszobák

A **Beszélgetések (AI)** lap tetején az **Új csevegőszoba** gombbal adj nevet, majd pipáld ki a résztvevőket. Szürke modellnél a választó mutatja az okot. A [szobapróba és az adapterek leírása](SZOBA.md) tartalmazza az üzemeltetési lépéseket.

- A **Résztvevők** gombbal válasz közben is módosítható a tagság. Az új tag a következő megszólításakor megkapja az előzmények végét. A kilépés után a korábbi válaszok olvashatók maradnak.
- A **Küldés** gombbal alapesetben mindenki válaszol. A név előtti pipa vagy az üzenetben az `@Claude` alak szűkíti a kört. Együtt használva mindkét módon megjelölt címzettek megkapják a kérdést.
- A **Reagáljanak egymásra** gomb egyszer kér választ minden tagtól. A **Leállítás** az összes futó választ megszakítja. Az **Újrapróbálom** csak az érintett modellhez küldi újra a kérdést. Archiválás után a szoba a lista Archívum részéből olvasható.

A nézet útvonala `#/cseveges/<id>`, kódja `cc-cseveges.js`. A `/cc/api/csevegesek`, `/cc/api/cseveges?id=…` és `/cc/api/csevego_modellek` adatokat olvas. A jeggyel védett `/cc/api/muvelet` végponton a `cseveges` művelet `mit` mezője lehet `uj`, `tagok`, `megold`, `kuld`, `reakcio`, `stop`, `ujra` vagy `archiv`. A név és az üzenet a műveletnaplóból kizárt `tartalom` mezőben érkezik. A szoba a futó válaszok alatt 1,5 másodpercenként frissül.

Az **Oldjátok meg** a szoba egészéből választ végrehajtót, a címzettpipák a **Küldés** gombra vonatkoznak. A munka a meglévő Főnök-jogokkal zajlik, egyszerre egy modell dolgozik. A rendszer az átadásokat, a megállás okát és az utolsó eredményt megőrzi. A válasz mellett a futási idő, a dollárköltség és ha mérhető, az eszközhívások száma jelenik meg. Az előfizetéses használat a szoba dollárkeretéből 0 USD-t von le. A **Résztvevők** alatt a keret módosítható, 0 USD-vel a fizetős hívások letilthatók. A már elindult hívások díja meghaladhatja a beállított összeget.
