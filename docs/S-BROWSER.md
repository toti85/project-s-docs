<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# S-Browser – önálló böngészős munkafolyamatok

Valódi Chromium (Playwright) a szerveren, amelyet a Projekt-S ügynökei (psx-végrehajtók, Főnök) lépésenként vezérelnek:
hétköznapi internetes munkafolyamatok – keresés, űrlapok, többlépéses ügyintézés, adatgyűjtés, le- és feltöltés.
Démon: `scripts/sbrowser.py serve` (`project-s-sbrowser.service`, csak 127.0.0.1:8861); parancs: `sbrowser`.

## Az ügynök szemszögéből
```sh
sbrowser nyit https://pelda.hu --cel "időpontfoglalás"   # → munkamenet-azonosító + pillanatkép
sbrowser ir <id> 4 "keresett szöveg" --enter             # a [4] mezőbe ír, Enter
sbrowser kattint <id> 12                                  # a [12] elem megnyomása
sbrowser valaszt <id> 7 "Budapest" · sbrowser gomb <id> PageDown · sbrowser gorget <id> le · sbrowser vissza <id>
sbrowser varj <id> "Betöltés" --eltunik                   # lassan töltő oldal: megvárja, míg a szöveg eltűnik / megjelenik
sbrowser szoveg <id>                                      # az oldal teljes szövege
sbrowser kep <id> ki.png · sbrowser feltolt <id> 9 fajl.pdf · sbrowser bezar <id> · sbrowser lista
sbrowser ember <id> "be kell jelentkezni"                 # átadás totinak; a parancs megvárja a végét
```
Minden művelet a lap friss **pillanatképét** adja vissza: cím, URL, a látható kezelőelemek számozva
(`[szám] szerep „név” = érték`), címsorok és a szöveg eleje – a következő lépés ebből dönthető el, képfelismerés nélkül.
A számok az oldal élettartamára állandók (ugyanaz az elem ugyanazt a számot kapja), új oldalon újraindulnak. Eszközjegyzék: `bongeszo`; képességtár: `kepesseg mutat bongeszo`.

## Gyors út: köteg és recept (2026-12-23)
Kiszámítható lépéssort egyetlen hívásban, lépésenkénti modellkör nélkül futtat; minden lépés ugyanazokon a szabályokon megy át
(jelszó, fizetés, belső cím, emberi átvétel), mint a külön hívások.
```sh
sbrowser koteg lepesek.json      # vagy „-”: a bemenetről
sbrowser recept wikipedia-kereses --param szo=Budapest [--profil nev]
```
`{"url": "https://…", "profil": "nev", "mp": 60, "lepesek": [{"m":"valaszt","nev":"Jármű","ertek":"B"}, {"m":"kattint","nev":"Futtatás"},
{"m":"varj","css":"#t td"}, {"m":"tabla","css":"#t"}]}` – `url` helyett `id`: meglévő lapon fut.
- Lépések: `kattint`, `ir`, `valaszt` (elem: `nev` + `szerep`, `css` vagy `n`; több találatnál `sorszam`), `gomb`, `megy`, `gorget`, `vissza`,
  `varj` (`szoveg`/`css`, `eltunik`), `szoveg`, `tabla`, `lekeres`. `elhagyhato: true`: ha az elem nem jelenik meg, a lépés kimarad.
  A felismerhetően hibás lista (rossz típus, ismeretlen billentyű, tiltott cím) egyetlen lépést sem indít el.
- Hibánál a kész lépések eredménye, a hibás lépés sorszáma, pillanatkép és a lap azonosítója jön vissza (`nyitva: true` vagy `id` esetén): onnan folytatható.
- **Recept:** `scripts/receptek/bongeszo/<név>.json`, `{{param}}` helyőrzőkkel; ismétlődő lekérdezés így modell nélkül fut. Hitelesítő adat nem kerülhet bele.
- **UKRGPS-flotta (toti engedélye: 2026-12-23, csak olvasás).** Járműadat-kérésnél ezt futtasd, ne kattintgass lépésenként; a `flotta` profil a receptben van:
  ```sh
  sbrowser recept ukrgps-flotta --param "tol=2026 December 01 00:00" --param "ig=2026 December 23 23:59"          # mindhárom jármű, kb. 36 mp
  sbrowser recept ukrgps-riport --param sablon=test --param jarmu=ВАРГА --param "tol=…" --param "ig=…"            # egy jármű (ВАРГА, ДИДА)
  sbrowser recept ukrgps-tankolas --param sablon=test --param jarmu=ВАРГА --param "tol=…" --param "ig=…"          # + napi tankolások
  ```
  Legegyszerűbb: `python3 scripts/kepesseg.py futtat ukrgps-flotta --tol 2026-11-01 --ig 2026-11-30 [--jarmu ВАРГА] [--tankolas 1]`; ez az egyezést is
  ellenőrzi (`ellenorzott`). A recept válasza a `kivonat` mezőben felsorolt sorokra rövidül, `--teljes` adja az összeset.
  Az eredmény akkor használható, ha minden táblában egyezik a jármű (`Объект`), a sablon (`Отчет`) és az időszak. Шаяни üzemanyagadata érzékelőhiba miatt
  nem értelmezhető (km, menetidő igen). A rendszerben sablont, egységet, beállítást módosítani tilos. Új jármű vagy átrendezett sablonlista esetén a recept igazítandó.
- **`lekeres`** (csak GET, a lap saját eredetéről, a lap munkamenetével): csak a `~/.config/project-s/sbrowser-lekeres.json` címeire
  (`{"https://gep.hu": ["/api/riport"]}`); a fájl nélkül **minden tiltva**. A listát toti hagyja jóvá.

**Bérlet – egy profilt egyszerre egy hívó használ.** Az `alap`-tól eltérő profil egészében, az `alap` laponként kizárólagos. Más hívó 409-et kap
(`foglalt`, `szabad_mp`); a CLI addig vár (`SBROWSER_VARAS_MP`, alap 60). Felszabadul: `bezar`, `enged <id>`, a tartó psx-feladat vége, különben
120 mp (futó psx-feladatnál 600 mp) tétlenség. A hívó neve önbevallás (`PSX_TASK_ID`, `SBROWSER_HIVO`): ütközést előz meg, jogosultságot nem ad.

**Mérés:** `~/.local/state/project-s/sbrowser/meres.jsonl` – műveletenként összes / várakozás / futás ezredmásodpercben, cím és azonosító nélkül.
Összehasonlító mérés: `~/.local/opt/bongeszo-venv/bin/python scripts/sbrowser_meres.py [--modul <másik sbrowser.py>] --n 10`.

## Ami az ember kezében marad (a démon tartatja be)
| Helyzet | Mi történik |
|---|---|
| jelszó- vagy bankkártyamező kitöltése | az ügynök hívása 423-mal megáll, a lap **átadódik totinak** |
| jelszavas / kártyás űrlap elküldése Enterrel | 423 |
| fizetést, megrendelést véglegesítő gomb (Fizetés, Megrendelem, Pay now, Place order …) | 423 + átadás – pénzköltés toti döntése |
| captcha, kétlépcsős kód, megerősítés | az ügynök kéri: `sbrowser ember <id> "miért"` |

Átadáskor toti értesítést kap; a Control Center **Böngésző** nézetében (`/cc#/bongeszo`) látja a lap élő képét, a képre
koppintva kattint, rejtett mezőből gépel, majd „Kész – visszaadom” (megjegyzéssel) vagy „Nem – visszaadom”. Átvétel alatt
az ügynök nem nyúlhat a laphoz, és nem is olvashatja (pillanatkép, szöveg, kép: 423) – képet ilyenkor csak a panel kap. Az emberi műveleteket a démon csak a panel titkával fogadja el
(`~/.config/project-s/sbrowser.titok` – a végrehajtók zárja nem engedi olvasni).

## Védelem
- **Átvétel utáni kép és letöltés:** sikeres visszaadás után az ügynök nyers képernyőképet csak a fő dokumentum cseréje
  (valódi navigáció) után kap; a pillanatkép addig is működik. Az emberi átvétel ALATT indult letöltés nem a közös mappába,
  hanem a démon zárt `emberi-letoltes/` mappájába kerül. Az `ir` a beírt szöveget nem naplózza (csak mezőnév és hossz).
- **Sikeres emberi visszaadás után** az érzékeny mezők (jelszó, kártya) értékét kiürítjük, hogy a visszakerülő lap nyers
  képernyőképén se maradjon látható. A billentyűs beküldés iframe-ben (akár keresztorigós fizetési mezőn) fókuszált
  űrlapnál is emberi lépés. Ha az oldal lemásol egy már megszámozott elemet, a művelet nem hat csendben egy másikra
  (kétértelmű → új pillanatkép). Egy munkamenet letöltését sosem egy másik miatt szakítjuk meg; a közös ideiglenes mappát
  csak lemez-vészhelyzetben ürítjük.
- **Chromium-sandbox:** a böngésző saját sandboxszal fut; élesben (`SBROWSER_SANDBOX=kotelezo` a szolgáltatásegységben) enélkül
  nem indul. Előfeltétel Ubuntu 24.04-en: `sudo install -m 644 install/apparmor/playwright-chromium /etc/apparmor.d/ &&
  sudo apparmor_parser -r /etc/apparmor.d/playwright-chromium`. A `/health` `sandbox` mezője mutatja az állapotot.
- **„Nem – visszaadom” (megszakított átvétel):** a félbehagyott lap bezárul, az ügynök ugyanabban a munkamenetben üres lappal
  folytatja – részben kitöltött űrlap nem kerül vissza hozzá. Lezáráskor a munkamenet felugró lapjai is bezárulnak.
- **Navigálni csak nyilvános http/https címre lehet** (`data:`, `blob:`, `about:`, `file:` nem nyitható).
- **Emberi művelet csak épp átvett lapon**, az aktuális átvétel jelével megy át (`atvetel`); visszaadás után egy elavult
  panelnézet kattintása vagy gépelése 409-et kap. Új lapra a munkamenet csak akkor vált, ha az a saját lapjából nyílt.
- **A munkamenet-azonosító egyben kulcs:** kitalálhatatlan, és a `sbrowser lista` ügynöknek csak darabszámot ad, azonosítót nem
  (a saját lapját a `nyit` válaszából ismeri; elveszett azonosítójú lapot a panel zárhat be, vagy 45 perc tétlenség után magától bezárul). A **profil viszont közös**: ami egy profilban be van léptetve, azt az a profilt használó bármely
  ügynök eléri – érzékeny fiókhoz külön profilt érdemes használni (`--profil`).
- **Jelszavas űrlapot** ügynök semmilyen úton nem küldhet el (kattintás, Enter): a teljes bejelentkezés emberi lépés.
- **Belső címek tiltva** (127.0.0.1, 10/8, 192.168/16, 100.64/10 – tailnet, `*.ts.net`, `.local`, `file:`): az ügynök a
  böngészőn át nem éri el a panelt és a szerver belső szolgáltatásait. A szűrés minden kérésre érvényes (beágyazott is).
- **Feltöltés** csak a munkaterületekről (kozos/, ugyek/, ~/work, /tmp), titoknevű fájl nem – a démon zár nélkül fut, ő szűr.
- **Profil** (sütik, belépések): `~/.local/share/project-s/sbrowser/<profil>` – a végrehajtók zárja nem olvashatja.
  A belépések megmaradnak, így egy egyszeri emberi bejelentkezés után az ügynök önállóan dolgozhat az adott oldalon.
- **Napló:** `~/.local/state/project-s/sbrowser/naplo.jsonl`, hash-láncolt; a címek lekérdezés nélkül (`?…`), az emberi
  átvétel alatt begépelt szöveg egyáltalán nem kerül bele. A kimenetekben a titokgyanús címparaméterek kitakarva.
- Letöltések: `kozos/bejovo/bongeszo/<dátum-véletlen>/` (a mappa neve nem a munkamenet-azonosító, mert az hozzáférési kulcs);
  a böngészőszál nem vár rájuk, 180 mp vagy 500 MB fölött megszakadnak. Ha az emberi átvétel időkorlátja lejár, a lap
  bezárul (az ügynök 410-et kap) – félbehagyott oldal nem kerül vissza az ügynökhöz. Érzékeny mezőnek számít az is,
  amelyet csak a látható címkéje, helyőrzője vagy aria-címkéje azonosít. Legfeljebb 6 munkamenet; 45 perc tétlenség után a lap bezárul.

## Éles próba (2026-11-25)
Egy olcsó modell (DeepSeek, `or-olcso`, 0,025 USD) a psx-ben önállóan végigcsinálta: jegy.mav.hu → Honnan/Hova kitöltése a
javaslatlistából → Keresés → az első három járat ideje, menetideje és ára táblázatban (`ugyek/s-browser/eredmenyek/mav-proba.md`,
feladat: t20261125-125115-9e12f5). A visszajelzése alapján készült a `varj` parancs és az állandó elemszámozás.

## Korlátok (ismert)
Csak a fő keret elemei számozottak (beágyazott iframe tartalma nem); a fizetésgomb-felismerés feliratalapú (magyar, angol,
német minták) – ismeretlen nyelvű vagy képes gombnál nem fog, ezért pénzmozgással járó oldalon az ügynök feladata előre
átadni; robotszűrős oldalak (captcha) emberi lépést igényelnek.

## Próbák és üzemeltetés
```sh
~/.local/opt/bongeszo-venv/bin/python scripts/test_sbrowser.py     # szabályok + valódi Chromium helyi próbaoldalon (tesztek.sh része)
~/.local/opt/bongeszo-venv/bin/python scripts/sbrowser_e2e.py      # ügynök → démon → emberi átvétel a Control Centerben → vissza
systemctl --user status project-s-sbrowser · sbrowser allapot
```
Telepítés: `ln -s ~/project-s-workshop/install/systemd-user/project-s-sbrowser.service ~/.config/systemd/user/ &&
systemctl --user enable --now project-s-sbrowser`; parancs: `~/bin/sbrowser` → `python3 scripts/sbrowser.py "$@"`.
A démon kódjának élesítése után: `systemctl --user restart project-s-sbrowser` (a nyitott lapok bezárulnak, a profil megmarad).
