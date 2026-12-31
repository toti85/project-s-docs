<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Gyár és toti műszaki feladatai – áttekintő térkép

toti a gyár (ВАП ШАЯНИ, Vyshkovo) rendszergazdája és műszaki felelőse; ezek mind az ő feladatai (toti, 2026-12-09). **Ez a lap a belépési pont:**
bárki (Claude Code, ChatGPT, Főnök, más ember) innen tudja folytatni bármelyik részt. Minden terület külön ügy; az ügy `UGY.md`-je és
`allapot.json`-ja mindig az aktuális állapotot mutatja (`ugy allapot <ügy>`), az eredmények az `eredmenyek/` mappában vannak.
**Szabály:** ha egy területen bármi változik vagy kiderül, az az ügyben rögzül (`ugy rogzit`), és ha a nagy kép változik, ez a lap is frissül.

| Terület | Ügy | Mit tudunk ma (2026-12-09) | Következő lépés | Mi kell totitól |
|---|---|---|---|---|
| Inverterek (Deye Cloud) | `gyar-energia` | 3 telep: Toti (5 kWp, **6 napja offline**), KAE (5 kWp, online), ВАП ШАЯНИ gyár (150 kWp, online) | olvasó hozzáférés, a Toti-telep kiesésének oka, majd óránkénti felügyelet + értesítés | megfigyelő fiók vagy API-kulcs a Deye Cloudhoz |
| Kamerák (Hikvision, iVMS-4500) | `gyar-kamerak` | a gyár területén vannak; a telefonon iVMS-4500 | leltár (rögzítő, kamerák, LAN-címek), állapotfigyelés | rögzítő címe és egy csak megtekintő felhasználó |
| LAN hálózat (router, switch, 2 szerver) | `gyar-halozat` | <helyi-ip>/24; átjáró <helyi-ip>; toti-server <helyi-ip> (HP DL380 Gen9, Ubuntu); régi szerver <helyi-ip>; új router és switch beállítandó **nulláról** | olvasó felmérés, címterv és VLAN-terv, új eszközök konfigurációja | az új router és switch típusa; mi maradjon elérhető kívülről |
| Régi szerver → migráció | `gyari-szerver-migracio` | **[MÉRT 12-10]** HP DL180 G6, Windows Server 2012 R2, egyetlen tartományvezérlő (`shayanska.local`) + RDS + fájl + SQL; AB Office 4 (`D:\office4`, SQL 2012, ~7,5 GB adatbázis), M.E.Doc; 19 AD-felhasználó / 8 aktív; napi SQL-mentés → Syncovery → Google Drive **működik**; nincs friss tartománymentés, az irodai fájloknak nincs külső másolata; `Farm_default` 01-05 óta mentetlen. Belépés: WinRM a toti-serverről (`munka/ps.py`), leltárak: `eredmenyek/leltar-1…`, `leltar-2-20261210.md` | BAK-ok másolása és próba-visszaállítás elszigetelt vendégben; D: mappaméretek; utána migrációs terv | él-e a `Farm_default`; mennyire fontos a `D:\Office_Files`; kik az RDP-felhasználók |
| GPS flotta (4 teherautó, Wialon) | `gyar-gps-flotta` | a telefonon Wialon Local app | felmérés: fiók, eszközök, mi az igény (kimutatás, riasztás) | hozzáférés módja, mi a mostani gond |
| Weboldal + webshop | `shayanwaters` | shayanwaters.com új arculat (forrás `~/work/shayanwaters/uj`); **új termék: Shayanska Light** – nincs jó kép és szöveg; később a webshopban automatikus kiszállítási díj | termékanyag gyűjtése (gyártói/nyilvános források), szövegvázlat, képek; élesítés toti döntése | termékadatok (kiszerelés, összetétel), ha van címke-/palackfotó |
| Otthoni laptop | `laptop-rendszerezes` | gyorsítva, Tailscale felügyelet nélkül; rendszerezési terv kész | toti 6 kérdése, majd áthelyezés | válasz a kérdésekre |

## Állás 2026-12-21 (a lenti táblázat 12-09/10-i; a friss döntések itt)
- **Tervek:** `ugyek/gyar-program/eredmenyek/programterv-20261220.md` (célkép, hathetes ütemterv, adatvédelmi határok) és `infrastruktura-terv-20261221.md`
  (a 8. szakasz az érvényes, egyszerűsített változat); toti válaszai egy helyen: `toti-valaszok-20261220.md`.
- **Toti döntései:** a meglévő toti-server viszi az üzemi Windows-vendéget, **tartomány nélkül** (munkacsoport); a mostani routeren és RDP-n **nem változtatunk**
  (két patika és mások csak így csatlakoznak; az új rendszerben az RDP tartalék marad; néhány órás leállás bármikor elfogadható); a régi PC-kkel nem számolunk;
  router és lemez rendelhető (toti rendel). Felhatalmazás: teljes, minden területen.
- **Emberek:** főnök = igazgató-tulajdonos (magyar, idős, iPhone 16 Pro); Katya = főkönyvelő (ukrán/orosz, Samsung); Miroslav = az AB Office külső karbantartója
  (ő telepíti az AB Office szervert az új környezetben). S Pilot mindhármuknak (toti, főnök, Katya), szerepenként elkülönítve – kritikus úton.
- **Eszközök:** szerver: 2 × E5-2699 v3, 125 GB RAM, 1,5 TB NVMe (rendszer, tükör nélkül) + **üres, tükrözött 2 × 480 GB SSD** (a beépített P440ar vezérlőn, firmware 7.00;
  12-21-én törölve – előtte zsarolóvírussal fertőzött régi adat volt rajta), 8 fiókból 6 üres; NAS: ZyXEL NSA221 + 1 db 2 TB WD AV-GP (csak harmadik mentési példánynak);
  szünetmentes: Voltik inverter külső akkuval (adatkapcsolat ellenőrizendő); munkaállomások: 4–5 db, Windows 7 és 10 vegyesen; nyomtató: Epson L6490 (LAN/Wi-Fi) + egy másik Epson; fix IP van.
- **Sorrend toti szerint:** (1) Shayanska Light a weboldalon – sürgős, csak ukrán + angol; (2) figyelés és riasztás (Deye gyár + otthoni telepek, kamerák, szerver, járművek);
  (3) kamerák rendbetétele + kazánház-kamera; (4) termelésmérés, webshop – ráér. Reggeli jelentés első közös eleme: helyi váltók árfolyama; később hírösszefoglaló (Telegram: `ata/`).
- **Kész a reggeli jelentéshez (12-23):** `scripts/gyar/arfolyam.py` – az ukrán jegybank hivatalos középárfolyama (USD, EUR, HUF); időzítő és kiküldés nincs,
  a PrivatBank és a Monobank tisztázatlan feltételek miatt kikapcsolva, a helyi váltók árfolyama még nincs meg. Leírás: `scripts/gyar/REGGEL.md` 6.
- **Szervermigráció előkészítve (12-25):** virtualizáció, tükrözött tárhely és elszigetelt próbaháló kész; a próba-Windows (Server 2022, 180 nap) fut, elzárva → `ugyek/gyari-szerver-migracio/eredmenyek/proba-windows-20261225.md`; következő: Miroslav válaszai.
- **Totira vár:** a Light adatai (címke, fotó, kiszerelés, ár; előnézetre vagy éles oldalra); Windows Server 2022 értékelő telepítő + igen a próbavendégre; Miroslav megkeresése
  (támogatott Windows/SQL, licenckötés, kliens Windows 7-en); a váltók és pénznempárok, a reggeli jelentés időpontja; hozzáférések (Deye megfigyelő, kamerarögzítő címe + megtekintő
  felhasználó, Wialon); NAS bekötése után a címe; a programterv 8 nyitott kérdése.

**Gyár-program (toti döntése, 2026-12-20):** a gyár minden eleme az S-en + S Pilot a gyár embereinek (toti, főnök, könyvelő) – ernyőügy: `gyar-program`,
kiindulás: `ugyek/gyar-program/eredmenyek/kiindulas-20261220.md`. Új területek: termelés, könyvelés (ügy még nincs). A fenti táblázat 12-09/10-i állapot.

## Állás 2026-12-31
- **Inverterek:** a négy gyári Deye inverter a helyi hálózaton, felhő nélkül, 3 percenként, csak olvasva figyelve (`scripts/energia.py`, Control Center → Több → Energia). A fenti táblázat Deye Cloud-sora 12-09/10-i.
- **Riasztás:** áramszünetnél, inverterhibánál a telefon lenémítva is csenget, nyugtázásig (Control Center → Riasztások); hibajelentés: `uzemi-hibak` ügy.
- **Szerver:** 12-30 óta új helyen; hőmérséklet- és tápfigyelővel, iLO a helyi hálózatról.
- **Vár:** router megérkezése (`gyar-halozat`), hibás kamera próbája és a kameradoboz, switchek fényképe (`gyar-kamerak`), a szállító válaszai (`gyari-szerver-migracio`).

## Hogyan folytasd (bárki)
1. `ugy allapot <ügy>` – hol tart, mi a következő lépés.
2. Az ügy `eredmenyek/` mappája – mit mértünk, mit döntöttünk.
3. Éles gyári rendszeren (régi szerver, kamerák, hálózat) **csak olvasás**, amíg toti az adott lépést jóvá nem hagyja; jelszó és kulcs
   soha nem kerül a repóba vagy az üzenetsorra (`~/.config/project-s/` alá, 0600).
4. Munka végén: `ugy rogzit <ügy> --osszefoglalo "…" --fajl … --kovetkezo "…"`.

Stratégiai háttér: `ugyek/kozponti-uzenetsor/eredmenyek/fable-kreativ-irany-20261209.md` (a rendszer toti meglévő feladatait sokszorozza).
