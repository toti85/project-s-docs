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

## Hogyan folytasd (bárki)
1. `ugy allapot <ügy>` – hol tart, mi a következő lépés.
2. Az ügy `eredmenyek/` mappája – mit mértünk, mit döntöttünk.
3. Éles gyári rendszeren (régi szerver, kamerák, hálózat) **csak olvasás**, amíg toti az adott lépést jóvá nem hagyja; jelszó és kulcs
   soha nem kerül a repóba vagy az üzenetsorra (`~/.config/project-s/` alá, 0600).
4. Munka végén: `ugy rogzit <ügy> --osszefoglalo "…" --fajl … --kovetkezo "…"`.

Stratégiai háttér: `ugyek/kozponti-uzenetsor/eredmenyek/fable-kreativ-irany-20261209.md` (a rendszer toti meglévő feladatait sokszorozza).
