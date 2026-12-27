<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Főnök – megszakítás és mentés

Fejlesztési állapot, 2026-12-20. Alap `4f9f0bec`, javítások `95a838ea` és `88bf0454` (Astra), `008e863b` és a 2. kör tesztjei (Fable). A táblázat elvárásokat rögzít. A nyitott cellák teljesülését a kód olvasása önmagában nem igazolja.

A sorok az esemény bekövetkezése előtti állapotot jelölik. A K oszlopban a **munkás** kényszerleállítását kell vizsgálni. A CLI gyermekfolyamatának leállítása ettől külön eset. A mentés előtti, közbeni és utáni metszeteket a B–F sorok különítik el. A tesztkódok feloldása a táblázat alatt található. A „nincs teszt (–)” az adott állapotban nem alkalmazható esemény, indoklással. A többi „nincs teszt” nyitott. A 3. körben a K2 és P2 célzott SIGKILL-próba, a P1 és P3 elkülönített csatornapróba.

| Állapot | I · Időkeret | K · Kényszerleállítás | M · Metaírási hiba | S · Sorban álló üzenet | V · Modellváltás |
|---|---|---|---|---|---|
| A · Modellválasztás, CLI még nem indult | Nulla maradéknál nincs indítás [I1] | A kérés maradjon feldolgozható, nincs válasz [KP] | Az `aktualis` hibája ne indítson modellt [M9] | A bemenetbe már bevett kérés ne indítson üres kört [S6] | Lehűlt modell kimarad, engedélyezett folytató első [V1] |
| B · Új CLI az első esemény előtt | Nincs új azonosító, nincs folytatási ígéret [I2] | Következő kör a fájlokból induljon [KP] | Még nincs azonosítóírás · nincs teszt (–) | A bemenet után érkezőt a következő hívás kapja [S5] | Időlimitnél vége a láncnak [V2] |
| C · Azonosító mentése, átnevezés előtt | Futó mentés bevárása, késői közzététel tiltása [I3, I4] | Csak a korábbi teljes meta olvasható, a tmp nem igazolás [KP] | Naplózott hiba, nincs igazolt folytatás [M1] | A panel írását ne fedje el régebbi olvasat · nincs teszt (Z) | Sikertelen azonosítócsere után régi munkamenet sem használható [V3] |
| D · Közzététel és visszaolvasás | A teljes határ után nincs további zárvárakozás [I5] | Csak egész régi vagy új meta maradhat [KP] | Eltérő visszaolvasás jelzett hiba, azonosító nélkül [M2] | A párhuzamos panelmentés őrizze meg az új azonosítót · nincs teszt (Z) | A közzétételi szál nem választ modellt · nincs teszt (–) |
| E · Igazolt CLI-munkamenet | A mentett azonosító folytatható [I6, I7] | A mentés megmarad, a feladat egyszer folytatódik [KP] | Claude új azonosítójának hibája visszavonja az igazolást [M3] | A folytatott modell valóban kapja meg az új szöveget [S4] | Következő körben elsőbbség, siker után törlés [V1] |
| F · Időkeret miatti checkpoint | Korábbi munkaállapot megmarad [I8] | A meta és rendszerüzenet között ne legyen hamis haladás [K2] | Egyszeri hiba újrapróbálva, tartós hiba látható, helyreálláskor régi azonosító törölve [M4, M5, M6] | Kevés időnél nincs új hívás, kézi folytatás jelzése [S1] | Sem sikeres, sem hibás mentésnél nincs tartalék modell [V2, M4, M5] |
| G · Válasz már a naplóban, látottság mentése | A modellhívás véget ért, itt nincs CLI-időzítő · nincs teszt (–) | A válasz és a látottság közti megszakítás ne duplázzon [K1, KP] | Egyszeri hiba után befejezés, tartósnál kivétel [M7, M8] | A válasz ne nyugtázzon menet közben érkezett kérést [S4, S5] | Kiírt választ tárolási hiba miatt nem ismételhet másik modell [M7, M8] |
| H · Körlezárás, folyamatjelző | A használható maradék dönt [S1, S2] | A két záró metaírás között maradt foglaltság legyen javítható [KP, L3] | Tartós hiba látható, a jelző marad (elhalt-javítás), nincs újrakézbesítés [M10, L3] | Elég időnél új hívás, kevésnél értesítés [S1, S2] | Lezáráskor nincs saját modellválasztás · nincs teszt (–) |
| J · OpenRouter eszközciklus | Lejárt faliórás keretnél checkpoint, nincs új kérés [I9] | Mellékhatást csak ellenőrzés után szabad ismételni · nincs teszt (R2) | Belső eszközlimit mentési hibája ne okozzon vak ismétlést · nincs teszt (R2) | Közben beírt kérés külön választ kap [S3] | Eszközlimit után megengedett a tartalék modell [V4] |
| L · Automatikus felügyelet | Igazolt időkeret legfeljebb hatszor haladás, igazolatlan hiba [L1, L2] | 180 s türelem, inaktív egység jelzője törölhető, élő vagy ismeretlen marad [L3–L6] | Sikertelen számlálómentés ne duplázza az értékelést [L7] | Korábbi kérés válasza ne számítson a későbbire [L8] | Az értékelő nem választ modellt · nincs teszt (–) |
| P · MCP-kör lezárása | A csatorna válasz nélkül hibát kapjon [P1] | Foglalás ne okozzon második kézbesítést [P2] | Hiányzó zárás után a felügyelet megszakadást jelez [P3] | Az MCP-kör közben érkezett üzenetre nem indít újabb hívást, egy lezárás [S7] | Csak a csatorna engedélyezett modelljei választhatók [P1] |

## Tesztjegyzék

Az L3–L6 a `scripts/test_fonok.py` fájlban, minden más az `executor/tests/test_eszkozlimit.py` fájlban van. A kódok az állításokat ellenőrző tesztekre mutatnak, nem teljes folyamatszimulációra.

- I1 · `test_lejart_keretnel_nem_indul`
- I2 · `test_elso_esemeny_elotti_idotullepes_nem_folytathato`
- I3 · `test_leallitas_megvarja_a_futo_mentest`
- I4 · `test_hatarido_utani_keso_mentes_nem_irja_felul_a_checkpointot`
- I5 · `test_kozzetetel_nem_kap_uj_idokeretet`
- I6 · `test_codex_azonosito_azonnal_mentodik`
- I7 · `test_claude_azonosito_azonnal_mentodik`
- I8 · `test_idokeret_nem_irja_felul_a_korabbi_checkpointot`
- I9 · `test_openrouter_lejart_idokeret_nem_hiv`
- V1 · `test_idokeret_utan_ket_egymast_koveto_kor`
- V2 · `test_idokeretnel_nincs_modellvaltas`
- V3 · `test_sikertelen_azonositovaltas_utan_nincs_elavult_folytatas`
- V4 · `test_modellvaltas_limit_utan`
- M1 · `test_mentesi_hiba_naplozott_es_nem_allit_folytatast`
- M2 · `test_visszaolvasasi_elteres_jelzett_azonosito_nelkul`
- M3 · `test_folytatott_claude_uj_azonosito_mentesi_hibaja_nem_folytathato`
- M4 · `test_idokeret_utani_egyszeri_metairasi_hiba_nem_valt_modellt`
- M5 · `test_idokeret_utani_tartos_metairasi_hiba_sem_valt_modellt`
- M6 · `test_harom_hiba_utan_helyreallo_meta_nem_folytat_regi_azonositot`
- M7 · `test_valasz_utani_metahiba_nem_duplaz`
- M8 · `test_valasz_utani_tartos_metahiba_sem_duplaz`
- S1 · `test_sorban_allo_uzenetnel_a_maradek_ido_dont`
- S2 · `test_sorban_allo_uzenet_eleg_idovel_ugyanabban_a_korben`
- S3 · `test_kozben_beirt_folytasd_sorban_feldolgozodik`
- S4 · `test_sorban_allo_uzenetet_a_folytatott_munkamenet_megkapja`
- S5 · `test_elveszett_sorban_jelzo_mellett_is_feldolgozza_a_kozben_erkezett_uzenetet`
- S6 · `test_beragadt_sorban_jelzo_nem_indit_ures_kort`
- S7 · `test_mcp_kor_nem_indit_ujabb_hivast_kozben_erkezett_uzenetre`
- M9 · `test_metairasi_hiba_a_modell_elott_nem_indit_modellt`
- M10 · `test_zaro_metairas_tartos_hibaja_lathato_es_nem_kezbesit_ujra`
- K1 · `test_valasz_es_meta_kozott_megszakadt_kor_utan_nincs_ujrakezbesites` (+ `test_csonka_sor_nem_akasztja_meg_a_szalat`, `test_nagy_uzenet_egyben_kerul_a_szalba`)
- KP · `scripts/fonok_kenyszer_proba.py` (a `scripts/tesztek.sh` része): a valódi `valaszol()` kör külön folyamatban, SIGKILL minden lemezírási határon (`meta_ment`, `uzenet`, `_munkamenet_ment`: előtte / közben / utána), új és folytatott munkamenet × sorban álló üzenet, plusz véletlen időpont és ismételt kilövés; feltétel: 0 elveszett, 0 duplázott, 0 megakadt kör, 0 beragadt jelző. Hamis Codex CLI-vel fut – az A–H állapot K celláit fedi, a J (OpenRouter) és P (MCP) sort nem.
- L1 · `test_idokeretes_kor_a_valodi_lancon_veges`
- L2 · `test_nem_folytathato_idokeret_a_valodi_lancon_hiba`
- L3 · `test_beragadt_jelzo_torlodik`
- L4 · `test_futo_kor_erintetlen`
- L5 · `test_frissen_inditott_kor_nem_elhalt`
- L6 · `test_systemctl_hiba_nem_torol`

- K2 · `test_checkpoint_utan_kilott_kor_nem_hamis_haladas` (a checkpoint már a lemezen, a haladást jelző üzenet előtt SIGKILL)
- L7 · `test_ertekelo_metahiba_utan_csak_egyszer_szamol`
- L8 · `test_elozo_keres_nem_nyugtazza_a_sorban_allot`
- P1 · `test_mcp_idokeret_es_modellszures`
- P2 · `test_mcp_kiloves_foglalas_utan` (ideiglenes SQLite, valódi munkásfoglalás, szimulált inaktív egység)
- P3 · `test_mcp_foglalt_kor_metahiba_utan_nem_jatszhato_ujra` (tartós hiba a válasz utáni mentésben, majd helyreálló háttértár és felügyelet)

## Lefedettség és időhatárok

11 állapot × 5 esemény = **55 cella**. A 3. kör után **46 teszttel**, **5 nem alkalmazható (–)**, **4 teszt nélkül, indoklással**.

- **Z (C×S, D×S)** – A folyamat- és szálazonosítót tartalmazó ideiglenes fájl megakadályozza két párhuzamos panelkérés fájlnévütközését (`test_panel_ket_szal_meta_tmp_nem_utkozik`). Az elavult olvasat visszaírása továbbra is lehetséges. A panel, a munkás és a felügyelet közös zárolása külön kapus változtatás. A 180 s türelmi idő alsó határ. Kézi szálon új ellenőrzés nélkül a várakozás korlátlan lehet. A KP nem időzíti a panelírást az utolsó naplóolvasás és a záró metaírás közé.
- **R2 (J×K, J×M)** – Külső eszközhívás mellékhatása a válasz előtt megismétlődhet. A hamis CLI válaszainak számolása nem méri a külső művelet végrehajtását. Külön vizsgálat kell az eszközök ismételhetőségéről.

A K oszlopban L kizárólag a felügyelet reakcióját méri; a tényleges adatvesztési és duplázási mérés a KP.

A CLI 1200 másodpercből 45 másodpercet hagy lezárásra. A folyamatcsoport, a mentés és a szálak közös monoton leállítási kerete 35 másodperc. Ezen belül a mentés legfeljebb 30, az átnevezési zár legfeljebb 2 másodpercig várhat. A körben új híváshoz legalább 60 használható másodperc kell. Az OpenRouter faliórát használ, egy már elindult HTTP-hívás túlfuthat. A systemd 1500 másodperces határa és az elhalt-javítás 180 másodperces türelme külön mechanizmus.

## Döntésre javasolt – közös fájlzár

A versenyt nem fogadnám el. Reprodukálható sorrend a `4f9f0bec` állapotán:

1. A munkás beolvassa a metát, a panel még nem állította be a `sorban` mezőt.
2. A panel hozzáfűzi a kérést az üzenetnaplóhoz, majd beállítja a jelzőt (`mcp/panel.py`, 947. sor körül).
3. A munkás a régi olvasatot írja vissza. A kérés megvan, a jelző eltűnt. Fordított sorrendben a panel visszaírhatja a régi munkamenetet vagy a foglaltságot. Közös `meta.tmp` esetén még a két átnevezés is ütközhet.

A napló alapján számított látottság szükséges, de a zárás előtti utolsó naplóolvasás és a foglaltság törlése közé is befér egy panelüzenet. Javasolt szerződés:

- Szálanként külön, állandó `meta.lock` fájl és kizárólagos `flock`. A cserélt `meta.json` inode-ja erre alkalmatlan. Minden író egyedi ideiglenes fájlt használjon.
- A panel a záron belül olvassa újra az állapotot, rögzítse az üzenetet és döntsön a sorba állításról vagy új indítás lefoglalásáról. A munkás ugyanezen zár alatt olvassa az utolsó bemeneti határ utáni kéréseket és adja át vagy törölje a foglaltságot. A tényleges indítás kívül történjen.
- A munkamenet-mentő friss metára csak a saját mezőjét vezesse át. Előbb a fájlzárat kérje, majd közvetlenül az átnevezés előtt a közzétételi zárat, és ellenőrizze a leállítás jelzőjét. A fájlzár várakozását is korlátozni kell. A főszál ne tartson fájlzárat, amikor olvasószálra vár.
- Az automata értékelő és az elhalt-javító is friss olvasatot módosítson. A systemd-lekérdezés után újra ellenőrizze az egység nevét és az indítás idejét. Modellhívás, systemd, hálózat és újrapróbálkozási alvás ne történjen a záron belül.
- Elfogadási próba két folyamat szinkronizált megállításával a fenti sorrendben és fordítva. A következő bemenetben pontosan egyszer legyen ott a kérés, a mentett munkamenet, a foglaltság és az értékelési számláló is egyezzen. A zárolás ebben a körben javaslat maradt.

## Az átnézés során reprodukált hibák

- I5 a lejárt határ után még 2 másodpercet kapott. Az olvasószálak is kaptak egyenként legalább 200 ms-ot. A javítás csak a fennmaradó időt engedi.
- M6 három íráshiba után a negyedik, záró írás visszamentette a régi azonosítót és az elsőbbséget. A helyreálló zárás ezeket törli. Ha a lemez végig írhatatlan, a javítás nem tudja eltávolítani az elavult adatot.
- M7 a már kiírt válasz után egyszer hibázó metaírás a Codex után Claude-ot is indított a szimulációban. A javítás csak az állapot mentését ismétli friss olvasattal. M8 tartós hibánál a kivétel látható marad. A napló és a látottság közti kényszerleállítást a válasz sorába írt `latta` jelölés rendezi (K1).
- A közzétételi zár nem tudja megszakítani a kernelben már folyó átnevezést. A határ elérésekor a figyelmeztetést meg kell őrizni. A folyamaton belüli zár a panellel szemben sem véd.
