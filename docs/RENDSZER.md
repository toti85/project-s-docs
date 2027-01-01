<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Projekt S – a teljes rendszer leírása (AI-olvasónak is)

_Dokumentáció frissítése: 2026-11-14 (szuper-végrehajtó: hurok, eszközjegyzék, alügynökök, modellválasztás); 2026-11-25 (éjszakai
élesítések: független gépi elfogadás, Claude-zár, ürítési ablak, képességtár, tudásbázis, kutatólabor, árnyék-útválasztás); 2026-12-02 (ChatGPT-plugin
38 eszköz, központi üzenetsor F0+F1, Git-helyreállítás és core.fsync, telefon 4G-n, szállítási kapu, videócsatorna, PhoneBench, szereposztás); 2026-12-23
(sebességsprint, a Főnök alapmodellje, ügygazda-fékek, átnézési kapu HIBA-mintája, próbasor N1); 2026-12-28 (hardver és tárhely, saját modell, 10m: mi változott 12-24 óta); 2026-12-31 (riasztás, zár, ChatGPT-szobák, saját modell mérése, 10n). Repó: `github.com/toti85/project-s-workshop` (privát). Ez a dokumentum önmagában érthető; a
részletek a hivatkozott fájlokban vannak. A mért, napi frissülő állapot: `docs/KEPESSEGEK.md`._

## 1. Mi ez, és kinek készült
A Projekt S egy **saját szerveren futó, telefonról irányítható AI-munkarendszer** egy felhasználónak (toti; magyar,
Kárpátalja; jellemzően telefonról dolgozik). Feladatot lehet adni természetes nyelven; különböző AI-„végrehajtók”
(Claude, Codex, Copilot, DeepSeek, CodeWhale) elvégzik a szerveren; a rendszer a végrehajtótól **függetlenül ellenőrzi**
az eredményt; a rögzített gépi feltételek szerinti elfogadás automatikus, a mérlegelést igénylő döntés az emberé; és minden nyom tartósan megmarad (ügyirat, napló, git).

Alapelvek:
1. **Végrehajtva ≠ elfogadva.** A végrehajtó „kész” jelzése nem bizonyíték; előre rögzített gépi szabályok és ember dönt.
2. **Bizonyíték, nem önbevallás.** Webes állításhoz szó szerinti idézet + mentett pillanatkép; kódhoz futtatott teszt.
3. **Tartós állapot a szerveren**, nem a beszélgetésben: bármelyik munkamenet (Claude, ChatGPT, panel) folytathatja.
4. **Titok soha nem kerül repóba vagy AI elé**; a végrehajtók OS-szintű zárban futnak (kivétel: a szándékosan zár nélküli CodeWhale).
5. **Kicsi, összerakható részek** a meglévő eszközökre építve; nincs párhuzamos infrastruktúra.

## 2. Hardver és hálózat
- Gép: `toti-server` (HP DL380 Gen9, Ubuntu 24.04, 72 mag, 125 GB RAM; GPU: Tesla M60 = 2 × 8 GB, NVIDIA 580-as meghajtó és CUDA 12.9; a hangfelismerés és a kis helyi modell ezen fut). Lemez: 1,5 TB NVMe, LVM – gyökér 950 GB (2026-12-03-án +700 GB), `/srv/media` 100 GB (**12-28-án tele, 0 bájt szabad**), a VG-ben 437 GB tartalék; külön tükrözött SSD-pár: `/srv/gyar-vm` 440 GB, felhasználó `sagent` (jelszó nélküli sudo; a
  végrehajtók NEM kapnak sudót). LAN `<helyi-ip>` (`eno1`, 100 Mbit/s-on kapcsolódik: kábel vagy switch-port nézendő).
- Elérés: **Tailscale** (`<tailnet-ip>`, `<tailnet-gép>`) – csak a saját tailnetből.
  - Panel: `https://<tailnet-gép>:8443` (tailnet-only, Tailscale-identitással; Androidon telepíthető PWA).
  - MCP (ChatGPT-connector): `https://<tailnet-gép>/mcp` (Tailscale Funnel, GitHub OAuth).
  - SSH: `toti@<tailnet-ip>`, onnan a parancsok (`ugy`, `psx`, `ata`, …) a `sagent` fiók alatt futnak.
  - Claude Code Remote Control: `project-s-rc.service` (tmux `toti-server-tmux`) – ezen keresztül beszél toti Claude-dal.
- **iLO 4** (távoli bekapcsolás, akkor is él, ha a gép ki van kapcsolva): `https://<helyi-ip>`, csak a helyi hálózatról; 12-30-ig a szerver címén (.89) volt, ütközés miatt áttéve. Korlátozott
  felhasználó a telefonhoz: `~/.config/project-s/ilo-telefon.env` (csak belépés és táp). Internetre nem nyitható; távolról az új router VPN-jén át lesz elérhető.
- Minden szolgáltatás újraindítás után magától indul (systemd; user-unitok `Linger=yes`).

## 3. Rétegek áttekintése
```
 toti (telefon / PC)
   ├─ Panel (web, tailnet)  ── feladatok, ügyek, beszélgetés, rendszerlépések, Telegram-keresés
   ├─ ChatGPT (PC) ── Project S plugin = MCP ──┐
   ├─ Claude (Remote Control / SSH) ───────────┤
   └─ SSH parancsok (ugy, psx, …) ─────────────┤
                                               ▼
                      Ügykezelő `ugy`  (ügyek: tartós állapot, ügyirat, git)
                                               ▼
                      Főnök (beszélgető asszisztens, ZÁR NÉLKÜL – docs/SZUPER-VEGREHAJTO.md)
                       │  eszközjegyzék · alügynök-csoportok · fejlesztési példány → átnézés → élesítés
                                               ▼
                      psx végrehajtó  (feladat → lépések (cmd / agent / loop) → végrehajtó → ellenőrzés)
                       │  végrehajtók: or-olcso(DeepSeek) · or-free · claude · codex · copilot · codewhale · sajat (helyi)
                       │  zár: executor/zar.py (Landlock) · root csak `rendszerlepes` + toti jóváhagyás
                       ▼
                      Elfogadási kapu (executor/acceptance.py) → toti döntése → ügyirat + git
```

## 4. Ügyek (`scripts/ugy.py`, parancs: `ugy`; leírás: `docs/UGYKEZELES.md`)
- Egy **ügy** = egy hosszabb cél (pl. `bevetel-kutatas`, `ata-kereskedesi-kutatas`, `project-s-ujjaepites`).
  Mappa: `ugyek/<ügy>/` – `allapot.json` (gépi forrás: állapot, cél, következő lépés, feladatok), `UGY.md` (ügyirat,
  generált fejléc + napló), `eredmenyek/` (jelentések), `munka/` (munkaanyag).
- Fő parancsok: `ugy lista`, `ugy uj`, `ugy allapot <ügy>`, `ugy inditas <ügy> "<feladat>" --elvart … --ellenorzes …`,
  `ugy folytat`, `ugy elfogad|elutasit <ügy> [id]`, `ugy rogzit` (kézi munka rögzítése), `ugy lezar`.
- Ügyhöz kötött feladat promptja automatikusan tartalmazza az ügy célját, következő lépését, a legutóbbi eredményeket,
  az olvasható forrásokat (`olvashato` az allapot.json-ban), és megköveteli a jelentés szerkezetét:
  `## Elkészült / ## Ellenőrizve / ## Bizonytalan / ## Következő lépés`.
- A feladat végén hook frissíti az ügyet (állapot, összefoglaló), commitol és pushol.

## 5. A psx végrehajtó (`executor/psx.py`, parancs: `psx`; leírás: `docs/VEGREHAJTO.md`)
- **Feladat (spec):** cím, munkakönyvtár (`dir` / `worktree` / `empty`), lépések (`cmd`, `agent` vagy `loop`), elfogadási
  szabályok, korlátok (idő, költség, kísérletszám).
- **Ellenőrző hurok (`kind: "loop"`, 2026-11-14):** ügynök → `check` parancs → bukásnál exit-kód + kimenet a következő körbe,
  legfeljebb `max_rounds` (alap 3) kör; a 3. körtől más gyártó kezd; körönként naplózott (`loop_round`/`loop_check`), folytatható.
  Beszélgetésből: `ps-chat inditas … --hurok "<parancs>"`.
- **Modellválasztás (`tipus`):** `kod` → codex, claude, copilot, or-olcso · `kutatas` → claude, codex · `tomeg` → or-olcso,
  or-free; kifejezett `providers` felülírja. Automatikus `max_cost_usd` csak az `or-olcso`-ra; az előfizetésesek névleges keretet kapnak.
- **Napló:** feladatonként append-only, hash-láncolt `events.jsonl` (`~/.local/state/project-s/psx/tasks/<id>/`); az
  állapot ebből számolt. Felügyelő: `project-s-executor.service` (alap max 3 párhuzamos; élőben 6 – drop-in: `91-maraton-parhuzamossag.conf`), kísérletenként külön systemd-unit.
- **Életciklus:** `queued → running → verifying → accepted | needs_acceptance | rejected`; közben `waiting_model`
  (limit/nincs modell → magától folytatja), `waiting_human`, `failed`, `cancelled`. Lépésenkénti ellenőrzőpont;
  megszakítás után onnan folytat; limitnél munkacsomaggal átad a következő megadott szolgáltatónak.
- **Végrehajtók** (`psx providers`):
  | név | mi | keret | zár |
  |---|---|---|---|
  | `or-olcso` | saját ügynöki ciklus (`executor/agent.py`) DeepSeek V4 Flash-sel az OpenRouteren, árplafonnal | OpenRouter, feladatonkénti USD-keret | Landlock |
  | `or-free` | ugyanez, csak ingyenes modellekkel | 0 | Landlock |
  | `claude` | Claude Code headless (`claude -p`) | toti Claude Pro kerete (közös a beszélgetéseivel) | Landlock (2026-11-24; `PSX_CLAUDE_ZAR=0` kikapcsolja) |
  | `codex` | OpenAI Codex CLI (`codex exec`) | toti ChatGPT-előfizetése | Landlock (a teljes folyamat) |
  | `copilot` | GitHub Copilot CLI – **pihentetve 2026-12-31 óta** (előfizetés lemondva; `psx providers --clear copilot` kapcsolná vissza) | Copilot-kredit | Landlock |
  | `codewhale` | CodeWhale (DeepSeek), `exec --auto` | OpenRouter, keret NEM érvényesül | **nincs** (toti döntése) |
- **Saját ciklus eszközei:** fájl listázás/olvasás/keresés/írás/szerkesztés, `run` (shell, csővezeték), `web_search`,
  `web_fetch` (urllib vagy Playwright-böngésző) **pillanatképpel**, szándékrekord + helyreállítás, titokszűrés,
  kérés-határidő. Teljes jognál rugalmas fordulókeret: a `max_fordulo` csak emlékeztető, a kemény határ `max_fordulo_kemeny` (alap 150);
  szűk jognál a régi, kemény „kerettel zárás” maradt.
- **Eredményes futás 2026-12-23 (`a936438f`, élesítve 2026-12-23 18:41 UTC):** hiba, félkész munka, idő- vagy pénzkeret után a lépést a lánc következő végrehajtója
  folytatja az eddigi munkával (`step_atadas`); az egyszerű gépi szabályokat a psx már a lépés végén megnézi, és egy javító kört ad
  (`step_javitas`); a saját ciklus felismeri, ha egy helyben jár. Független átnézőnél (`tartalek: false`, `fuggetlen_tol`) nincs átadás.
  Részletek: `docs/VEGREHAJTO.md` 17.
- **Eszközjegyzék (`executor/eszkozjegyzek.py`):** shell, fájl, web, psx, ugy, alugynok, laptop egységes hívással és
  JSONL-naplóval (`~/.local/state/project-s/eszkozok/naplo.jsonl`, ismert titokértékek és titokminták kitakarva). A saját ciklus
  teljes jognál ebből kapja a `psx` és `ugy` eszközt; a laptop-hidat és az alügynök-indítást csak a főnök kapja.
- **Alügynökök (`executor/alugynok.py`):** `indit <feladatok.json>` → párhuzamos psx-feladatok (opcionálisan saját git worktree-ben,
  `check` esetén hurokkal, `tipus` szerinti modellel), `allapot`, `begyujt` → összesítő `~/.local/state/project-s/alugynokok/<csoport>.md`.
- **Jog („teljes” az alapértelmezés):** írás/futtatás bárhol a gépen, KIVÉVE `zar.TELJES_KIVETEL` (kulcsok `~/.config`,
  `~/.ssh`, fiókadatok `~/.codex` `~/.claude*` `~/.copilot`, ATA-adat, mentések, psx-napló/bizonyíték); sudo nincs.
  A zárolt végrehajtó a PSX-állapotot nem látja: a `psx` ilyenkor **77-es kóddal, „NEM OLVASHATÓ”** üzenettel áll le – ez nem
  azt jelenti, hogy a feladat nem létezik; a `vedett-ellenor` ugyanígy 77 (a szabályt a kapu zár nélkül futtatja). A ChatGPT→Főnök
  csatorna szűk zárja a `psx/tasks`-ot csak olvassa (2026-11-23).
- **Képességalapú jogok (toti, 2026-11-23; `executor/kerelem.py`, leírás: `docs/VEGREHAJTO.md` 15.):** a zárolt végrehajtó
  OLVASHATJA a PSX-feladatokat és az élesítési naplót (bizonyíték, nem módosítható), és a saját feladatának `kerelmek/`
  postafiókján át KÉRHET: al-feladatot (`psx submit` – csak `agent` lépés, deklaratív elfogadás, keret, mélység ≤ 3) és
  független átnézést + élesítést (`psx kerelem atnezes <git-mappa>` – két, a szerzőtől és egymástól eltérő gyártójú átnéző;
  a kapu mindkettő elfogadását megköveteli: `elesites.tarsak`). A kéréseket a zár nélküli psx-felügyelő ellenőrzi; a kérőt a
  mappa helye azonosítja. MCP: `review_request` ugyanezt indítja egy befejezett, munkafás feladat commitjára.
- **Független ellenőr lépés (`fuggetlen_tol`, 2026-11-24):** egy `agent` lépés `fuggetlen_tol: [lépés-id…]` mezővel a megnevezett
  szerzői lépések ellenőre. A láncából `fuggetlen_szures` kiveszi a szerzővel azonos TÉNYLEGES gyártójú végrehajtókat
  (`valodi_gyarto`: Copilot alapból anthropic, `gpt-*` modellel openai; CodeWhale kifejezett modellnél az azonosító előtagja, pl.
  `z-ai`, `qwen`). Indulás előtt a psx `ellenorzes_kezdet` eseményt ír a hash-láncolt naplóba (lépés, kísérlet, a munka
  ujjlenyomata `acceptance.munka_ujjlenyomat` – git-mappánál HEAD + status + diff –, a szerzők szolgáltatója), és a szerző végső
  szövegét a célba fűzi (`szerzo_osszegzes`, nem fájlba; az „ítélet” szó kitakarva). Az ítéletet az `itelet:` szabály értékeli (6.).
- **Claude a zárban (2026-11-24):** a `ClaudeAdapter` a `claude_zar`-ral a `zar.py` alatt futtatja a `claude -p`-t (teljes jognál
  `--teljes`; idegen tartalomnál/szűk jognál csak munkakönyvtár, `~/.claude`, ideiglenes mappa írható), `CLAUDE_CONFIG_DIR=~/.claude`;
  kikapcsolás `PSX_CLAUDE_ZAR=0`. Így Claude-szerzőnél sem írható a psx-napló/bizonyíték. A kimenetben a „sign-in ends between …”
  figyelmeztetést a `claude_belepes_figyel` rögzíti (`~/.local/state/project-s/claude-belepes.json`) és naponta egyszer push-t küld
  (`claude auth login` – toti teendője).
- **Ürítési ablak (`uritesi_ablak`, 2026-11-24):** ha élesítésre vár egy elfogadott, `elesites` kérést hordozó feladat (és az
  `elesites.jsonl`-ben még nincs `elesitve`/`auto_vegleges_hiba`/`vedett_jovahagyas_kell` rá), a felügyelő 0. kísérletű (új)
  feladatot nem indít – az elfogadástól legfeljebb `PSX_URITES_PERC` (alap 20) percig; a folytatások mennek. `0` = ki.
- **Ügygazda-ébresztés (`ugygazda_ebresztes`):** `attempt_ended`/`cancelled`/`human_decision`/`failed` eseménykor
  `systemctl --user start --no-block project-s-ugygazda.service` (ha fut, nem indul újra); legfeljebb 60 s-enként
  (`PSX_EBRESZTES_MIN_S`) és óránként 30-szor (`PSX_EBRESZTES_MAX_ORA`, `0` = ki); állapot: `<PSX_HOME>/ebresztes.json`.
- **Tapasztalati útválasztás – ÁRNYÉKMÓD (`_tapasztalati_valasztas`, `kapacitas.tapasztalati_sorrend`):** minden ügynöki lépésnél
  `valasztas_tapasztalat` esemény (eredeti / javasolt sorrend, csoport). Mód: `~/.local/state/project-s/psx/valasztas.json` `mod`
  mezője – `arnyek` (alap, ha nincs fájl: csak naplóz), `ab` (a feladatok felénél alkalmazza), `be`, `ki`. Javaslat csak ≥ 10 eldöntött
  eset és ≥ 0,10 elfogadásiarány-előny mellett; `kodatnezes`/`ellenor` szerepnél nincs (ott a benchmark dönt); kifejezett `providers`
  sosem módosul. Hibát a `valasztas-hibak.jsonl` gyűjt. Automatikus visszaállás: `modell_kutatas.visszaallit_ellenor` (napi
  `ciklus`) `mod=ki`-t ír, ha az A/B-mérés (`valasztas_hatas`, csoportonként ≥ 10 lezárt feladat) „ROMLIK” vagy 24 órán belül ≥ 3
  rendszerhiba volt; napló: `valasztas-naplo.jsonl`.
- **Képességtár a promptban:** az ügynöki prompt a célhoz illő ≤ 3 tesztelt képességet ajánlja (`_kepesseg_szoveg` →
  `kepesseg.keres`), futtatási paranccsal; az eszközjegyzékben `kepesseg` eszköz (lista | keres | mutat). Lásd 8.
- **Root-lépés:** `rendszerlepes ker "<parancs>" --miert "…"` → panel `/r` (vagy beszélgetésben toti „jóváhagyom”
  üzenete) → `sudo` futtatás 15 perc korláttal, sha256-egyezéssel; hiteles napló `~/.local/state/project-s/rendszerlepes/`.

## 6. Elfogadási kapu és bizonyítékréteg (`executor/acceptance.py`, `executor/web.py`)
- Szabályok: `letezik:`, `min-meret:`, `tartalmaz:`, `nem-tartalmaz:`, `json:`, `parancs:`, **`idezetek:<fájl>[:min]`**, **`itelet:<lépés>`**, `ember`.
- `idezetek:` a jelentés `[[idézet: "…" | URL]]` jelöléseit **függetlenül** ellenőrzi: a végrehajtó eredeti pillanatképe
  és egy friss letöltés is; ítélet `igazolt` / `hamis` (az oldal megvolt, a szöveg nincs benne) / `ellenőrizhetetlen`
  (emberi döntés). Csak a szöveg jelenlétét igazolja – azt, hogy az idézet alátámasztja-e az állítást, külön kell nézni.
- **Független ellenőr lépés:** egy másik gyártó modellje (kutatásnál: Claude kutat, Codex ellenőriz) cáfolni próbálja a jelentést (IGAZOLT/CÁFOLT/ELLENŐRIZHETETLEN
  táblázat); cáfolt állítás → hiányos. Ez külön vélemény, nem bizonyíték.
- **`itelet:<lépés>` – független ellenőrrel történő gépi elfogadás (2026-11-24):** a `fuggetlen_tol` lépés VÉGSŐ VÁLASZA számít
  (`ellenor_valasz`: a feladatmappa `attempts/*/agent-<lépés>-<szolg>.txt` fájlja, csak a `step_done` napló-lenyomatával
  (sha256[:16]) egyezően; a munkakönyvtár szándékosan nem). `fuggetlen_lepes`: a spec szerint valóban független, és a tényleges
  gyártó egyik szerzőével sem egyezik. `hitelesseg_hiba`: ép hash-lánc, van `ellenorzes_kezdet` + `step_done` erre a lépésre, a
  MOSTANI munka-ujjlenyomat egyezik az ellenőrzéskorival. Döntés: az ítélet csak a válasz ELSŐ nem üres sora lehet
  (`ITÉLET: ELFOGADHATÓ | NEM ELFOGADHATÓ | BIZONYTALAN`), ellentmondó ítéletsor nélkül; ELFOGADHATÓ `| HIBA |` sor nélkül →
  teljesül (gépi elfogadás); NEM ELFOGADHATÓ vagy HIBA-sor → nem teljesül; bizonytalan / hiányzó / nem igazolható → `ember`.
- **Mi számít HIBA-sornak (2026-12-23):** egyetlen közös minta, `acceptance.HIBA_MINTA`; a díszített alak (`` `HIBA` ``, `**HIBA**`, `_HIBA_`, 🔴 HIBA) is annak számít.
  Ezt használja az átnézési kérelem, a Főnök átnézése, az ellenőr-benchmark és az előátnézés is. Ok: egy kódjeles HIBA-sort a régi minta nem látott, és a változás magától élesedett.
- **MCP `task_submit` (2026-11-24, `mcp/server.py` `fuggetlen_ellenorzes`):** ha az elfogadás üres vagy csak `ember`, és
  `emberi_dontes=false` (alap), a spec kap egy `ellenor` lépést (`fuggetlen_tol: ["munka"]`, lánc: codewhale, copilot, codex, claude,
  or-olcso, tartalék nélkül, ≤ 30 perc) és az elfogadás `["itelet:ellenor"]` lesz. Valódi emberi döntéshez: `emberi_dontes=true`.
- Eddigi valós találatok: DeepSeek forrás-hamis idézetei (kivonatot tulajdonított egy 403-as oldalnak), ellenőr-modell
  „összerakott” idézetei, Claude önbevallott „15 ellenőrzött idézete” (valójában 0) – mindet a gépi kapu fogta meg.
- Ítélet: minden gépi szabály teljesül + nincs `ember` → `accepted`; van `ember` → `needs_acceptance`; bármi bukik → `rejected`/hiányos.

## 7. Felületek
- **Rád vár** – a Ma és a Műszerfal közös száma az `/cc/api/attekintes` válaszának `rad_var` mezőjéből jön.
  A feladatdöntéseket, rendszerlépéseket, emberi átvételre váró böngészőlapokat és üzleti teendőket számolja.
  Az ügygazda javaslatai és a vállalások külön maradnak. Ismeretlen darabszámnál „nincs adat” látszik.
  Egyetlen forrásnál a szám közvetlenül oda visz, többnél a Műszerfal listájára. Mobilpróba a `scripts/cc_radvar_proba.py` fájlban.
- **„Ma” nyitóképernyő – Időgép** (2026-12-20, Fable + Astra sprint; `scripts/idogep.py`, `mcp/static/cc/cc-ma.js`, leírás: [IDOGEP.md](IDOGEP.md)):
  a Control Center kezdőlapja azt mutatja, **mi történt, amíg toti távol volt** – az ügynaplókból (`ugyek/*/esemenyek.jsonl`) ügyenként egy
  történetkártya (legutóbbi érdemi esemény, eseményszám, „korábban akadály” jelzés), bizonyíték-hivatkozással; adminisztratív bejegyzések kiszűrve;
  időablak: távollét óta / 24 óra / 3 nap / 7 nap; ügyenként „mi változott?” (akkor → most). Csak olvas. Végpontok: `/cc/api/idogep`,
  `/cc/api/idogep_ugy`. A korábbi Áttekintés **Műszerfal** néven megmaradt (`#/attekintes`). Kiegészítések (12-20): **igazolt mérföldkősor** a történetek alatt (bizonyító sorok lenyomattal,
  `scripts/idogep_merfoldkovek.json` vagy a jelentésben `**Mérföldkő #N:** …`), **„Közben a rendszerben”** (élesítések, üzenetsor-szálak, **szobák** – koppintható zárójelentéssel: `#/szobajelentes/<név>`, `/cc/api/szoba_jelentes` –
  és az **ügyhöz nem kötött psx-feladatok** az ablakban; lenyomatos gyorsítótár, lásd IDOGEP.md „Közben a rendszerben”),
  **„Amit az S megígért”** (`#/vallalasok`, `mcp/cc_vallalas.py`: a lezárási kapu mentett vállalásai – csak olvas, a kaput nem hívja; teljesítési
  határidőt a rendszer nem tárol). Tesztek: `scripts/test_idogep.py`, `scripts/test_panel_cc_idogep.py`.
- **Szoba – tartós, szerveroldali páros munka** (2026-12-20, Fable + Astra sprint; leírás: [SZOBA.md](SZOBA.md)): Fable (Claude Code fej nélkül) és
  Astra (Codex) felváltva dolgozik egy közös célon, a mobil munkamenettől függetlenül, saját munkafában. `scripts/szoba.py` (állapotgép: tartós
  körfoglalás, kizárólagos futtató, `SZOBA_JSON` átadás az utolsó sorban; megszakadt kört nem indít újra – emberre vár), `scripts/szoba_szabaly.py`
  (megállás: kész / emberre vár / keret ≥ 80% / 45 perc új commit nélkül / körplafon / ismeretlen keret), `scripts/szoba_adapter.py` (végrehajtók,
  keretmérés), `scripts/szoba_szolg.py uj|indit|allit|allapot <név>` (felhasználói systemd-egység `szoba-<név>.service`; privát állapot:
  `~/.local/state/project-s/szobak/<név>/`). Panel: `#/szobak`, `#/szoba/<név>` – toti látja a beszélgetést, üzenhet, leállíthat. **Élesítést a Szoba
  nem végez**; a résztvevők zár nélkül, teljes joggal futnak (toti, 12-20), ezért egy munkamenetet két szobában egyszerre ne használj.
- **Döntési sor nézete és „Rád vár”** (2026-12-20): `#/dontesek` – az ügygazda döntési sora csoportosítva, bizonyítékhoz kötött „valószínűleg már nem aktuális”
  jelzéssel (`scripts/dontes_takaritas.py`, `mcp/cc_dontes.py`; csak olvas, a sort nem módosítja); a „Ma” képernyő és a Műszerfal ugyanazt a „rád vár” számot
  mutatja (psx-elfogadás + rendszerlépés + böngészős átvétel; próbaszkript: `scripts/cc_radvar_proba.py`). A döntési sor 12-20-án 222 → 26 totira váró tétel
  (152 közvetlen munka elfogadva, 39 ügy lezárva toti felhatalmazásával; elbírálás: `ugyek/fable-astra-sprint/eredmenyek/dontesi-sor-triazs-20261220.md`).
- **Gyár-program építőkövei** (2026-12-20/21; belépés: [GYAR.md](GYAR.md), ernyőügy `gyar-program`): `scripts/gyar/` – `mentes_minosito.py` (éjszakai
  adatbázis-mentés bizonyítékainak minősítője, 0 hamis zöld a próbakészleten), `reteg.py` + `reggeli.py` + `jelzes.py` (csak olvasó adatréteg váza és a reggeli
  jelentés rögzített adaton; leírás: `scripts/gyar/REGGEL.md`, `REKORD.md`). **Élő gyári forrás még nincs bekötve.** Tesztjeik: `scripts/gyar/test_*.py`
  (a `tesztek.sh` futtatja őket). `arfolyam.py` (2026-12-23): az ukrán jegybank középárfolyamának gyűjtője, időzítő és kiküldés nélkül.
- **Tesztsor** (`scripts/tesztek.sh`, 2026-12-20): a független csoportok párhuzamos sávokban futnak (≈95 mp a main-en, ≈185 mp a Főnök kényszerleállítási
  próbájával); a kimenet sorrendje és az „eredmény: ZÖLD/PIROS” + kilépési kód szerződése változatlan. Ok: a kapu elfogadási szabálya 300 mp-es korláttal futtatja.
- **Control Center 2.0** (`/cc`, `mcp/cc*.py`, `mcp/static/cc/`): a panel új, élő felülete – áttekintés, kapcsolati térkép,
  modellek/költség, élesítés/mentés, napló, S Bridge, terminál, fájlok; a `/` ide nyílik, a klasszikus panel: `/regi`.
  Leírás: [CONTROL-CENTER.md](CONTROL-CENTER.md).
- **S-Browser gyors út** (2026-12-23): `sbrowser koteg` / `recept` (lépéssor egy hívásban, modellkörök nélkül), profilbérlet (egy profil – egy
  használó), ezredmásodperces műveletnapló; mentett csak olvasó receptek: `ukrgps-flotta`, `ukrgps-riport`, `ukrgps-tankolas`; részletek: `docs/S-BROWSER.md`.
- **S-Browser** (`scripts/sbrowser.py`, `project-s-sbrowser.service`, 127.0.0.1:8861): valódi böngésző az ügynököknek – megnyitás,
  kattintás, űrlap, olvasás, le-/feltöltés, tartós profil; jelszó / kártya / fizetés emberi átvétel a Control Center Böngésző
  nézetéből; helyi és belső cím tiltva. Parancs: `sbrowser`. Leírás: [S-BROWSER.md](S-BROWSER.md).
- **Virtuális képernyő** (2026-12-15, toti kérése; `scripts/kepernyo.py`, `project-s-kepernyo{,-wm,-vnc,-web}.service`): a fej nélküli
  szerveren tartós X-képernyő `:99` (Xvfb 1600×900×24 + openbox), hogy ablakos programok is fussanak és látszódjanak. Ügynököknek:
  `kepernyo allapot | kep [fájl] | futtat <parancs…> | ablakok | kattint X Y | ir "szöveg" | gomb <billentyű>` (képességtár: `kepernyo`);
  bármely program `DISPLAY=:99`-cel ide rajzol. Toti nézője (csak tailnet, `tailscale serve`): `https://<tailnet-gép>:8899/vnc.html`
  – VNC csak 127.0.0.1:5999-en, jelszava `~/.config/project-s/kepernyo-vnc.jelszo` (repón kívül). **Nincs benne jelszó-/fizetésvédelem**, és az
  X-képernyő közös: a psx-zár (Landlock) nem választja le, a zárt végrehajtók is látják és vezérelhetik (mérve 12-15) – bejelentkezés, jelszó,
  fizetés emberi lépés; érzékeny fiókba ezen a képernyőn csak akkor lépj be, ha elfogadható, hogy a végrehajtók is látják. Weboldalhoz továbbra is az S-Browser való.
- **S Bridge 3.0** (`scripts/sbridge_szerver.py`, app: `~/project-s-android/s-bridge-3`): a telefon hídja – képernyőkép, UI-fa,
  koppintás/húzás/szöveg, appindítás, értesítések, fájlátvitel; olvasó és vezérlő parancs csak jóváhagyással
  (`sbridge jovahagy`, vagy a Control Center Telefon nézete). Leírás: [S-BRIDGE.md](S-BRIDGE.md).
  Parancs: `~/bin/telefon` (`allapot [--friss]`, `kep`, `fa`, `koppint`, `ir`, `huz`, `app` – előtér-ellenőrzéssel, `zar`/`zar-fel`,
  `parancs` – Shizuku-shell). **Mobilneten (4G) is működik** (Tailscale); az ADB (vezeték nélküli hibakeresés, Chrome-CDP) csak Wi-Fi-n,
  mert az Android Wi-Fi-váltáskor kikapcsolja és új portot ad. Telefonos munka ezért elsősorban S Bridge-en.
- **Panel** (`mcp/panel.py`, `project-s-panel.service`): feladatlista, beküldés (végrehajtó-választás), feladat-részlet
  (összefoglaló formázva, jelentésfájl-linkek, futás alatt készült fájlok, gépi ellenőrzés, **újraellenőrzés** gomb,
  elfogadás/elutasítás/leállítás), ügyek (állapot, fájlok dokumentumnézetben, „Folytatás” természetes nyelvű céllal,
  független ellenőr jelölőnégyzet), **Beszélgetés** (`/c`), **Rendszerlépések** (`/r`), **Telegram-keresés** (`/tg`).
  Védelem: Tailscale-identitás (`<e-mail>`), CSRF + Origin, idempotens beküldés.
- **Főnök-motor megszakítási szerződése** (2026-12-20, kapun élesítve `44455a9a`; `docs/FONOK-MEGSZAKITAS.md`): állapotátmenet-mátrix (55 cella, 46 tesztelt);
  a kör tényleges hátralévő ideje a CLI-úton is érvényes, időkeretnél nincs modellváltás, a munkamenet-azonosító azonnal mentődik (közzétételi zár alatt), a
  megszakadt kör ugyanazt a munkamenetet folytatja. Kényszerleállítási próba a tesztsorban: `scripts/fonok_kenyszer_proba.py` (0 elveszett, 0 duplázott).
  Ismert, nyitott: panel ↔ munkás ↔ `fonok_auto` meta-verseny (közös `meta.lock` kell), a válasz rögzítése előtt kilőtt kör külső mellékhatásai ismétlődhetnek.
- **Beszélgető asszisztens** (`executor/beszelgetes.py`, útmutató `docs/ASSZISZTENS.md`): szálak, agy választható és
  menet közben váltható – **Codex** (ChatGPT-előfizetés, folytatható munkamenet), **Claude** (Pro), **DeepSeek**.
  Ismeri a rendszert (útmutató + FOLYTATAS + KEPESSEGEK + ügylista + ügyirat), utánanéz, és toti kérésére/rábólintására
  műveletet hajt végre (`ps-chat inditas|leallit|root-ker|root-jovahagy`) a megbízható feldolgozón át. Root csak toti
  saját, mentett „jóváhagyom” üzenetére. Ha a beszélgetésben kód változik, automatikusan indul a teljes tesztcsomag + egy másik gyártó kódátnézése. Tárolás csak a szerveren (`~/.local/state/project-s/beszelgetesek/`).
- **MCP** (`mcp/server.py`, eszközlista: `mcp/README.md`): ChatGPT „Project-S Web” plugin, **54 eszköz** (verzió a `capabilities`-ben; 2026-12-03: `dev_create/list/read/search` – ChatGPT fejlesztői munkafa; D2: `dev_status/write/patch/delete/diff/commit/archive` (írás csak a saját klónban, push nincs), terv: `ugyek/chatgpt-dev-hozzaferes/`):
  psx-feladatok (`task_*`), munkatér, ügyek (`ugy_*`), eredményfájlok és kép/videó-előnézet (`artifact_*`), ügynök-üzenet
  (`agent_send/poll` → Claude/Codex/Főnök), S-Browser (`browser`), telefon (`phone`, csak aktív átadás alatt, `zar`/`zar-fel`),
  és a **központi üzenetsor** (`queue_overview`, `inbox_*`). 2026-12-02 óta a ChatGPT-appban (telefonon) is működik.
  Új eszköz után a ChatGPT-ben: Beállítások → Plugins → Project-S Web → Refresh, majd új cset bekapcsolt pluginnal.
- **Központi üzenetsor** (`executor/uzenetsor.py`, parancs: `uzenet`, MCP: `inbox_*`; terv és jelentés: `ugyek/kozponti-uzenetsor/`):
  tartós feladat-/üzenetsor a szereplők (claude, chatgpt, fonok, deepseek, codex, toti, ugygazda) között – egyedi azonosító, prioritás
  (0–3), válasz, állapotgép (`uj → kiosztva → folyamatban → valaszolt/elutasitva/emberre_var → lezart`, + `visszavonva`, `halott`).
  Semmi sem törlődik (180 nap után archív tábla). Átvétel egyedi lease-szel (lejárt/idegen lease-szel nem írható eredmény), költséges
  indítás atomi zárral + determinisztikus kulccsal (egyszer fut), hash-láncolt eseménynapló, WAL + `synchronous=FULL`, napi konzisztens
  pillanatkép a mentésben. Hurok-/költségvédelem: mélység ≤ 8, szál ≤ 60, ≤ 3 kísérlet, feladónként ≤ 30 nyitott / ≤ 60 óránként /
  ≤ 10 USD nyitott / ≤ 2 Codex. A ChatGPT szereplőjét a szerver rögzíti; kritikus és `emberre_var` üzenetet AI nem zár le.
  F0+F1 él (2026-12-02). **F2-A – útválasztás** (`executor/uzenet_utvalaszto.py` + `uzenet_utvalasztas.json`, időzítő-unit:
  `project-s-uzenet-utvalaszto.timer`, 3 percenként – **él 2026-12-05 07:35 UTC óta**, élesítés: c1911cad, élő próba: auto→fonok és
  auto(átnézés)→chatgpt rendben): az `auto` címzettű
  üzenetekhez szabálytábla rendel címzettet (az első illeszkedő szabály dönt: kritikus/döntést igénylő/értesítés → toti, átnézés →
  chatgpt, minden más → fonok; AI-feladó a sajátját nem kapja vissza, emberi feladó tétele nála marad). Végrehajtót NEM indít, pénzt
  NEM költ, saját állapota nincs. Külön fizetős indító nem épül (toti + ChatGPT, 2026-12-04): az a Főnök/psx meglévő feladata – a
  Főnök bekötése a neki címzett üzenetekre külön, kapuzott lépés – **Főnök-híd, 2026-12-07** (`executor/fonok_hid.py`, a `fonok_auto` minden körének elején): a `fonok` címzettű, nem kritikus feladat/kérdés/átnézés üzenet a meglévő MCP-csatornába kerül, a Főnök válasza visszaíródik a sorba (idempotens; hosszú üzenet/csonkolt válasz → `emberre_var`, nem hamis siker). F3 (panel,
  értesítés) hátravan;
  F4 (ChatGPT automatikus aktiválása) külön vizsgálat – az üzenetsor maga nem indít ChatGPT-munkamenetet.
- **S Pilot mag** (`executor/pilot/`, parancs: `pilot`; P1 – szöveg, 2026-12-04): személyi asszisztens beszélgető magja. Egy forduló:
  szándékfelismerés (beszélgetés / információ / végrehajtás / bizonytalan → visszakérdezés) → beszélgetésnél a modell válaszol (kifejezetten
  művelet nélkül), információnál olvasó eszköz, végrehajtásnál a **kapu**: a kockázat az eszközjegyzékben rögzített (`olvaso/alacsony/kozepes/magas`),
  nem a modell becsli; magas kockázat csak megerősítés után (szálhoz kötött, 3 percig érvényes), autós módban (`--auto`) halasztva, közepes
  megerősítéssel. Be nem kötött vagy ismeretlen eszköz: „nem csináltam semmit”. Tartós szál (`~/.local/state/project-s/pilot/szalak/`) és
  szerkeszthető, titokszűrt memória (`pilot memoria lista|hozzaad|szerkeszt|torol`). Modell: szándékhoz a helyi (`local` profil), ha fut,
  különben az olcsó felhős. Bekötve: szerver-, feladat-, ügy-, üzenetsor-, telefonállapot, megjegyzés; navigáció, appindítás, üzenetküldés
  még NINCS (P4–P5). Mérések: `ugyek/s-pilot/eredmenyek/`.
  **Hang (P3 alapja, 2026-12-04, `executor/pilot/hang.py`):** `pilot hang be.wav --ki valasz.wav` – felismerés (whisper.cpp large-v3-turbo GPU-n,
  `project-s-whisper.service`, 127.0.0.1:11436, 1. GPU) → mag → felolvasás (Piper `hu_HU-anna-medium`, `~/.local/opt/piper-venv`,
  hangok: `~/.local/share/project-s/hangok`). Élő mérés: felismerés ~1,2 s, felolvasás ~1 s, a mag 2–10 s (a felhős válaszmodell a lassú rész);
  teljes forduló 4,5–12 s. Kliens (PWA, mikrofon) még nincs.
- **SSH-parancsok:** `ugy`, `psx`, `ata`, `rendszerlepes`, `kepessegek`, `codex-belepes`, `drive-belepes`, `smb-belepes`.

## 8. Mellékrendszerek
- **ATA / Telegram** (`ata/`, `docs/ATA.md`): csak olvasó Telethon-kliens toti fiókjával (engedélylistás API-hívások),
  keresés a saját csevegésekben (`ata keres`, panel `/tg`, nem ment, AI nem dolgozza fel). Belépés: `ata belepes`
  (kóddal) vagy `ata belepes --qr` (QR; képként a panelen: `/tg/qr`); a fiókon kétlépcsős jelszó van beállítva. Tartalomgyűjtés és AI-elemzés
  a Telegram „Content Licensing and AI Scraping” feltétele miatt csak az érintettek rögzített hozzájárulásával.
- **Képességleltár** (`scripts/kepessegek.py` → `docs/KEPESSEGEK.md`): mért állapot (végrehajtók, eszközök, mentés);
  minden végrehajtó és az asszisztens erre hivatkozik, hogy ne írjon elavult állapotot.
- **Mentés:** napi 03:17 `scripts/mentes.sh` → `~/mentes` (14 nap; titkok nélkül); utána `scripts/mentes-drive.sh` (Drive-korlátnál lassítva, legfeljebb 4 próba 20 perc szünettel; `DRIVE_PROBA`, `DRIVE_SZUNET`)
  titkosítva (rclone crypt, csak `drive.file` jog) a Google Drive `ProjektS-mentes` mappába, 30 nap – bekötés:
  `drive-belepes` (toti, egyszer). Helyi visszaállítási próba: `scripts/visszaallitas_proba.py`;
  a 2026-11-12-i mérés eredményét a `docs/KEPESSEGEK.md` és a `docs/UGYGAZDA.md` rögzíti.
- **Nagy mentés (2026-12-23, toti kérése):** szerda és szombat 22:40 UTC `scripts/mentes-nagy.sh` (`project-s-mentes-nagy.timer`) → `~/mentes/nagy`
  (1 példány) és titkosítva `psmentes:nagy` (6 példány). Azt viszi, ami a napiból hiányzik: `work`, `project-s-dev`, a teljes munkarepó (ügyek
  videókkal), `in-this-town`, `video-shorts`, `RobloxStories`, `project-s-android`, `archivum`, `~/bin`, egységfájlok, Claude-memória. Kimarad: titkok,
  bejelentkezett böngészőprofilok, `node_modules`/venv, modellsúlyok, `/srv/media`. 60 GB szabad hely alatt nem fut, régi példányt csak igazolt
  feltöltés után töröl. További kizárás: `~/.config/project-s/mentes-nagy-kizaras.txt`. Kibontás: `zstd -dc --long=31 nagy-….tar.zst | tar -xf - -C <mappa>`. Fejlesztési klón részleges kibontásához
  a `project-s-workshop/.git` is kell (közös hardlinkek).
- **Videótár (Jellyfin)** (ügy: `ugyek/media-konyvtar/`): Jellyfin 12.4, 1 TB-os médiakötet `/srv/media`
  (`Mesek/`, `Filmek/`, `Sorozatok/`), csak a Tailscale-címen és helyben figyel (`http://<tailnet-ip>:8096`,
  HTTPS `https://<tailnet-gép>:8920`), a helyi LAN felől nem érhető el. Felhasználók: **Otthon** (jelszó
  nélkül, nézéshez), `toti` (rendszergazda; jelszó + API-kulcs: `~/.config/project-s/jellyfin.env`). Kliensek: Android TV,
  Android, böngésző. Hardveres átkódolás (NVIDIA Tesla M60) még nincs bekapcsolva (a meghajtó 2026-12-03 óta megvan).
- **Torrentkliens** (qBittorrent 4.6, `project-s-torrent.service`): webes felület csak helyben (`127.0.0.1:8085`), tailneten
  `https://<tailnet-gép>:8090`; panel `/dl` (magnet/URL hozzáadása kategóriával, haladás, szünet, törlés).
  Kategóriák (automatikus torrentkezeléssel) → `/srv/media/Filmek|Mesek|Sorozatok`, a félkész fájlok `/srv/media/Letoltesek/.reszleges` alatt; a Jellyfin a kész
  fájlt magától felveszi. Az asszisztens a helyi API-n át kezeli. Tartalmat toti választ; zárt warez-tracker automatizálása nincs.
- **Telefonos értesítés** (`scripts/ertesites.py`, Web Push): a panel főoldalán bekapcsolható; értesít a feladat
  needs_acceptance/accepted/rejected/failed/waiting_human állapotánál és új rendszerlépés-kérésnél (csak azonosító, rövid cím,
  állapot). Szolgáltatásból küldve külön systemd-egység viszi (12-27: a háttérfolyamatot a systemd a hívó végén kilőtte, 0/20 → 20/20); napló cím nélkül: `~/.local/state/project-s/ertesites/kuldes.jsonl`. VAPID-kulcs: `~/.config/project-s/ertesites/` (600). `ertesites proba|allapot`.
- **Feltöltés** (panel `/fel`): több fájl egyszerre, haladásjelzővel, fájlonként ≤60 GB, a szerver darabonként a lemezre írja.
  Célok: videótár (Mesék/Filmek/Sorozatok), `.torrent` → letöltés a választott kategóriába, `kozos/bejovo`, bármely ügy
  `munka/feltoltes/` mappája. Azonos nevet nem ír felül.
- **Jelentés-ellenőrző** (`ellenoriz-jelentes`, panel `/ellenorzes`): külső jelentés idézet–URL párjai és linkjei →
  jelenlét (gépi: igazolt / nincs az oldalon (most) / ellenőrizhetetlen / link él·halott / eszközhiba) + alátámasztás (másik
  gyártó modellje: igen/részben/nem/nem eldönthető, külön oszlop). Kutatási ügyfeladatoknál az elfogadáskor automatikusan
  elkészül (tájékoztató). Pontosság: ügy `ellenorzo-pontossag` (30 eset; ismert korlát: jelenlét ≠ alátámasztás).
- **NEAR Agent Market:** belépés a panel `/near` oldalán (webes OAuth + PKCE, a visszairányított címet toti beilleszti); token
  `~/.config/project-s/near.env` (az mcp-jogkör írásra is jó!) → olvasás csak `near-olvaso`-val (engedélylista, readOnlyHint).
- **Ügygazda** (`scripts/ugygazda.py`, időzítő 5 percenként – 2026-11-24 óta, tartalékként az eseményvezérelt ébresztés mellett (5.); panel `/ugygazda`): üzemeltetés, ügyfolytatás, kezdeményezés,
  döntési sor, napi összesítő, kikapcsolás – részletesen `docs/UGYGAZDA.md`. Visszaállítási próba, ügyszintű eseménynapló is ott.
  Körsorrend (2026-11-17): figyel → élesítés → folytat → kezdeményez → ébresztés. Az 1 óránál hosszabb modellkorláton álló
  saját ügy nem foglal kezdeményezési helyet. Ha elfogadott átnézés csak futó feladat miatt nem élesíthető, abban a körben nincs
  új kezdeményezés (`kezdemenyezes_kihagyva`; a meglévő ügyek folytatódnak) – 2026-11-23. Ébresztés (`scripts/ebresztes.py`): eseményjelöltek + naponta egy `helyzet:napi`
  helyzetértékelés. ELAKADT főnök-szál feloldási feltétellel (`lezarasi_kapu.py zar … --feloldas`) magától újranyílik.
  2026-11-24/25: új saját ügy csak `kotodes`-sel (nyitott akadály vagy `kiemelt_celok` cél + mérőszám, `kotodes_hiba`; jelenlegi
  kiemelt cél: `onallosag-proba-mentes`); a tervező bemenete a `kepessegtar` (`_kepessegtar`); az export (`allapot/rendszer.json`)
  `mentes` része a legutóbbi mentést és visszaállítási próbát adja; a `vedett-ellenor` az élő fában hagyott kódváltozást is
  elutasítja; átnézési időkorlát 60 perc. Részletek: `docs/UGYGAZDA.md`.
  2026-12-23: ügyenként napi 3 automatikus folytatás a fék, kódfoltnál megáll, a kezdeményezések visszajátszhatóan mentve, az álló kiemelt
  ügyek a reggeli jelentésben (`docs/UGYGAZDA.md`, „Hallgatás, újraindítási kör és küszöb”).
- **Főnök a panelen** (Beszélgetések, `executor/beszelgetes.py`): modellválasztó, közös munkaállapot,
  helyettesítési lánc; OpenRouter-katalógus és eszközhívás-próba: `/c/modellek`. A szál saját
  `~/project-s-dev/<szál>` klónjában, `fonok/<szál>` ágon dolgozik; az éles repó a szűk zárban csak olvasható.
  Módosítás → `scripts/tesztek.sh` → commit (a fejlesztő nem pushol) → más gyártó kódátnézése.
  Az elfogadási szabályokat az éles kód állítja össze; csak dokumentáció módosítása önmagában nem indít kódátnézést.
- **Automatikus élesítés** (`scripts/elesites.py`, hívója az ügygazda ciklusa): bekapcsolt ügygazda az elfogadott
  főnök-átnézéseket élesíti. A fejlesztési ág feje az átnézett commit kell legyen; új commit után új átnézés kell.
  Futó/sorban álló psx-feladat (2026-11-25 óta az el sem indult – 0. kísérletű, `queued` – feladat nem számít: `fut_valami`;
  különben az ürítési ablakkal holtpont lenne), nem commitolt kód vagy ütköző helyi elem esetén később próbálkozik;
  azonos akadálytípus 6 óra után egyszer jelez. A generált `docs/KEPESSEGEK.md` nem bukik a tisztaságvizsgálaton;
  ütköző helyi adatot továbbra sem ír felül. Egyéb hiba véglegesként naplózódik. Az összefésülés külön
  munkafában készül, teljes tesztcsomaggal; csak zöld eredménnyel változik az éles ág. Szolgáltatás-ellenőrzés,
  hiba esetén automatikus visszalépés; előtte `elozo-*`, siker után `elo-*` címke, napló: `…/elesites.jsonl`.
  A felhatalmazási fájl (`ugygazda/szabalyzat.json`) változása toti kifejezett döntése; a többi már felhatalmazott
  védett kód ellenőrzött élesítésen mehet át. Kézi parancsok az éles repóból:
  `python3 scripts/elesites.py elesit <átnézés>` és `python3 scripts/elesites.py visszaallit <elozo-címke>`.
  A visszaállítás új commitban állítja vissza a `KOD_UTAK` tartalmát, tesztelve; nem teljes adat-visszaállítás.
- **A Főnök alapmodellje** (2026-12-23, toti kérésére próbára): Claude Sonnet, nem Codex; a Codex az első tartalék. Egy helyen állítható:
  `executor/beszelgetes.py` `ALAPMODELL` / `CLAUDE_MODELL` (vagy `FONOK_ALAPMODELL` a szolgáltatások környezetében). Szálanként a panelen továbbra is
  választható. A ChatGPT→Főnök csatorna egyelőre Codex → DeepSeek láncon megy: ott a Claude csak zárban indulhat, ez kapus lépés.
- **Főnök-automatika** (`scripts/fonok_auto.py`, `project-s-fonok.timer`): az `auto` szálaknak 10 percenként
  legfeljebb egy új teendőlista-kört indít, szálanként napi 30-as korláttal. `BACKLOG KÉSZ` vagy három egymást
  követő válasz nélküli kör megállítja; kapcsoló: `python3 scripts/fonok_auto.py ki|be|allapot`.
- **Főnök-csatorna azonnali indítása** (2026-12-23): új `agent_send(target=fonok)` és minden Főnök-kör vége a `project-s-fonok-mcp.service`
  egységet indítja (`fonok_auto.py mcp`: csak a várakozó üzenetek, az `auto` szálak napi keretét nem fogyasztja); a 10 perces időzítő tartalék.
- **Próbasor** (`scripts/probasor.py`, 2026-12-16): hosszú önálló feladatok mérése a Főnök feladatsorán, repón kívüli rejtett ellenőrrel
  (`lista|indit|allapot|megszakit|felejt|felugyel|idotullepes|ertekel`); feladatok: `ugyek/kozponti-uzenetsor/munka/probasor/v0/`, eredmény:
  `…/probasor/eredmenyek.jsonl`, baseline-jelentés: `ugyek/kozponti-uzenetsor/eredmenyek/probasor-baseline-20261216.md`.
  **N1** (2026-12-23, `…/probasor/n1/`): meglévő kód javítása hibajegyből; a pontozó kész, de elszigetelt indító nincs, alany még nem futott.
  **2026-12-15 (önállóság-javítás):** a teendőlista 11-25-re elfogyott, azóta a motor csak lezárt szálakat sorolt fel. Új munkát a
  **feladatsor** ad: `python3 scripts/fonok_auto.py feladat "<cím>" "<leírás|@fájl>" [modell]` – önálló auto-szál saját leírással, egyszerre
  egy auto-kör fut (a többi „sorban áll”). A lezárási kapuban a teljesíthetetlen vállalás **visszavonható**
  (`lezarasi_kapu.py visszavon <szál> <id> "<indok>"`), a 3 napnál régebbi, bizonyíték nélküli vállalás pedig **lejár** – mindkettő
  archiválódik (nem törlődik), de nem blokkol (egy hiányzó helyőrző-fájl 12-06…12-15 között kilenc napig állította a Főnököt).
  A tervezőlánc (`scripts/llm_json.py`) Copilot- és Codex-hívása a promptot a szabványos bemeneten adja át (128 KiB fölött az argumentum
  „Argument list too long” hibát adott; 12-01 óta ~670 hiba, minden tervezés a Claude-ra esett).
- **Reggeli jelentés** (`scripts/reggeli_jelentes.py`, 2026-11-13-i tesztelt fejlesztés; élesítése külön ellenőrizendő):
  a bekapcsolt ügygazda első, 05:30 UTC utáni ciklusában az előző 12 óra helyi naplóiból összefoglalót készít,
  naponta egyszer: `~/.local/state/project-s/reggeli/<nap>.md`. Önálló elfogadások, élesítések/visszaállítások,
  elakadások/döntési sor, NEAR-életút, hibák és asszisztensválaszok darabszáma; adathiány jelölve.
  Mentés után rövid push a `/ugygazda` oldalra; a kézbesítés best effort, a teljes jelentés a fájlban olvasható.
  Részletes működés, feltételek és korlátok: [UGYGAZDA.md](UGYGAZDA.md#főnök-fejlesztés-és-ellenőrzött-élesítés).
- **NEAR-munkás** (`scripts/near_munkas.py`, panel `/near/munkas`, időzítő): toti bekapcsolása után (dollárplafon nélkül; a pontos
  felhatalmazás: `docs/UGYGAZDA.md` végén) önállóan
  keres, besorol (teljes leírás, Claude eszközök nélkül: vallalhato/nem/bizonytalan), ajánl, elkészít, ellenőriz
  (vevői feltételek + idézet + alátámasztás) és lead; minden külső művelet szándék/eredmény eseménnyel, ismétlésvédelemmel és kikapcsolásjelzővel (`scripts/near_kulso.py`);
  vevői/pénzes műveletet nem végez; Claude idegen-tartalom módban (nincs shell, titokmappa tiltva).
- **Nyilvános dokumentációs tükör:** github.com/toti85/project-s-docs (`scripts/docs_tukor.py`): a `docs/`, `FOLYTATAS.md`,
  README és az újjáépítés ügyirata, e-mail/IP/tailnet-címek kitakarva, titokellenőrzéssel – a GPT- és a Claude-projekt ezt olvassa.
  Frissítés: az **ügygazda óránként** futtatja (`scripts/ugygazda.py`); kézzel: `python3 scripts/docs_tukor.py`. A külön
  `project-s-docs-tukor.timer` szándékosan nincs engedélyezve (az MCP start/stop vezérli): ha valaki elindítja, a következő
  szerver-újraindításkor leáll, és ez nem hiba, az óránkénti tükrözést az ügygazda végzi (12-28-án így történt). Titokgyanúnál nem pushol: `tukor_hiba` a
  naplóban + naponta egy push-értesítés (12-21 óta; előtte 12-16–12-21 egy README-sor (jelszófájl útvonala kettősponttal) csendben blokkolta).
- **HP laptop (hp-dev):** távoli gép a szerverről (`~/bin/hp`, kulcs a szerveren); a végrehajtók három diagnosztikai műveletet, a főnök (tokennel) általános parancsot és teljes sudo-t futtathat a laptopon a hídon át (naplózott, időkorlátos; részletek és a széles hozzáférés dokumentációja: `docs/HP-DEV-HOZZAFERES.md`)
- **Webkamera (HP laptop, 2026-12-24, toti kérése):** `kamera allapot | kep [fájl] | klip [mp] [fájl]` (`scripts/kamera.sh`, `~/bin/kamera`) – a laptop HP HD Camera-ja (`/dev/video0`, MJPG 1280×720) a `~/bin/hp` kapcsolaton; a felvétel a szerver `~/kamera-kepek/` mappájába kerül (repón kívül), foglalt kameránál (videóhívás) nem vesz fel. **Sober (Roblox):** a kamerát PipeWire-en kéri; beállítva `flatpak override --user --filesystem=xdg-run/pipewire-0 org.vinegarhq.Sober` (a portál kameraengedélye már „yes”), a homokozóból a `pipewiresrc` képet kap; a Sober újraindítása után él. A játékbeli kamerához a Roblox-fiók kamerabeállítása (életkor-ellenőrzés) is kell. A laptopon `v4l-utils` + `ffmpeg` telepítve. A felvétel alatt világít a kameralámpa; a laptopot más is használja, ezért csak kérésre.
  (`/usr/local/lib/project-s/hp_dev.py`); részletek, beállítások, mérések: `docs/HP-DEV-HOZZAFERES.md`.
- **Képességtár (2026-11-24):** `scripts/kepesseg.py lista | keres | mutat | futtat | tesztel | javasol`; képesség =
  `scripts/kepessegtar/<név>/` (`kepesseg.json` leíró, `fut.py` → JSON, `test_fut.py` unittest). Többek közt: `benchmark-eset-igazolas`,
  `bizonyitek-kotes`, `git-valtozas-osszegzo`, `idezet-ellenorzes`, `mentes-allapot`, `openrouter-modellkereso`, `psx-statisztika`,
  `tudas-kereses`, `ukrgps-flotta` (járműadat egy paranccsal, önellenőrzéssel; 2026-12-23). A `javasol` az elfogadott ügyeredményekből jelöl új képességet. Használati napló:
  `~/.local/state/project-s/kepessegek/hasznalat.jsonl`. Bekötés: psx-prompt (5.), eszközjegyzék `kepesseg`, ügygazda-tervező.
  Tényleges használat (zárolt végrehajtókkal együtt, feladatazonosítóval, 12-31 óta): `kepesseg.py hasznalat`. „Kész” másolat vagy mentés igazolása tételenként: `tetel-ellenorzes`, elfogadási szabályként is.
- **Tudásbázis (`scripts/tapasztalat.py`, 2026-11-24):** a tapasztalati tár (`kinyer`; ügyfeladatok bevált/sikertelen, kezdeményezés-
  tanulságok) kiegészült: `tudas_modell` (szerepkörönkénti éles elfogadási arány ≥ 10 eldöntött esettől és benchmark-összegzés a
  `modell-meres.json`-ból), `tudas_dontes` (a `docs/*.md` „(toti, DÁTUM)” sorai, fájl:sor forrással), `tudas_csatlakozas` (`~/bin`
  eszközök leírása). Titokszűrt; tár: `~/.local/state/project-s/tapasztalat/tudas.jsonl`, zárból olvasható másolat:
  `allapot/tudas.jsonl` (gitignore-olt); 6 óránál régebbi tár keresés előtt újraépül. Keresés: `tudas-kereses` képesség.
- **Kutatólabor (`project-s-labor.service`, 2026-11-24):** elkülönített psx-felügyelő `PSX_HOME=~/.local/state/project-s/labor/psx`,
  2 párhuzamos, ébresztés és ürítési ablak nélkül. A `scripts/modell_kutatas.py` benchmark-feladatai ide mennek (`LABOR`,
  `MODELL_LABOR=0` = éles psx; `_feladat_mappa`: előbb labor, aztán éles), így nem tartják fel az élesítési kaput. Esetek:
  `kozos/munka/ellenor-benchmark/esetek.json`; „nem ajánlott ellenőr”: `NEM_AJANLOTT_ELLENOR`. Időzítő: `project-s-modellkutatas.timer`.
- **Tesztcsomag:** `scripts/tesztek.sh` (végrehajtó + ATA tesztek + szintaxis); a beszélgetésben készült kódnál automatikusan fut.
- **SMB-hozzáférés:** `smb-belepes [IP]` – Windows-megosztás belépési adatai a repón kívülre (pl. a <helyi-ip> mesemappája).
- **Titokvédelem:** `scripts/titok_ellenor.py` pre-commit hook; titkok: `~/.config/project-s/` (600), soha nem repóba.

## 9. Bevételi kutatás – eddigi eredmények (`ugyek/bevetel-kutatas/`)
- Plether (Immunefi Boost) audit: 6 kör, 0 jelölt, a 4 fuzz-FAIL eszközverzió-eltérés (Foundry v1.5.1-gyel PASS) → lezárva.
- Pénzdíjas GitHub-issue (Expensify #104504): túlzsúfolt (~35 javaslat) → nem folytatva. HackenProof: bejelentkezett
  nézet botvédelem mögött, megkerülés tilos. Metaculus FutureEval botverseny: díjalap 50k USD/szezon, AI a műfaj része –
  nyitott jelölt (regisztráció toti döntése; a kifizetési út nem akadály).

## 10. Szabályok röviden (toti döntései)
- A kifizetési út (<helyi> fogadás) nem akadály: magyar bankszámla vagy kriptotárca (toti, 2026-11-11).
- Titok, token, jelszó soha nem kerül repóba/chatbe/AI elé. Külső beküldés, regisztráció, pénzköltés, fiókbelépés: toti.
- A toti-server kísérleti gép: telepítés és rendszerbeállítás kérdezés nélkül mehet (utólag jelezni).
- Végrehajtók teljes joggal (titkok és sudo nélkül); CodeWhale zár nélkül; root csak jóváhagyással.
- A főnök (beszélgető asszisztens) zár nélkül, a szerver titkaival és sudo-val dolgozik (toti, 2026-11-14; visszakapcsolás:
  `FONOK_ZAR=1`); kódváltozás: teszt + commit + más gyártó átnézése + ellenőrzött élesítés. `docs/SZUPER-VEGREHAJTO.md`.
- OVH-t nem módosítjuk. A `project-s` tmux-munkamenetet nem töröljük. Git-előzményt nem írunk át.
- Az önálló fejlődés a cél (toti, 2026-11-12): a rendszer méretét a feladat indokolja, ellenőrizhető lépésekben haladunk.

## 10a. Kockázatalapú ellenőrzés (toti, 2026-12-03)
Próba → nincs átnéző; nem kritikus, visszafordítható élő kód → teszt + visszaállítási címke + közvetlen élesítés + élő ellenőrzés; kritikus
(jogosultság, titok, pénz, végrehajtási és élesítési kapu, védett fájlok) → két független átnéző és a kapu. Részletek és besorolás: `CLAUDE.md`.

## 10b. Helyreállítás és tanulságok (2026-11-16…18)
Az önálló működés megszakadt, mert (1) egy ügyfeladat csak a lehűlt Codexre volt kötve (`tartalek: False`), és az ügygazda egyszerre egy aktív saját ügyet enged; (2) az éles repó egy végrehajtó-feladat miatt egy
fejlesztési ágon állt, a `main` nem mozdult; (3) egy halott körű, nem auto szál `folyamatban` jelzője az egy-főnök-zárat (ébresztés) letiltotta; (4) az ügygazda Copilot-hívása a tokenszűrés miatt nem tudott hitelesíteni.
Javítások: `ugy.py` tartalek (None → a psx hosszú-limit tartaléka érvényesül), `ebresztes.fonok_dolgozik` (halott jelző törlése), `ebresztes.forras_repo_ag` (nem-main ág → sürgős jelölt), `llm_json._copilot` (GH_TOKEN csak a CLI-nek).
Szabály: végrehajtó-feladat nem vált ágat és nem commitol az éles repóba; kódot a főnök fejlesztési példánya + ellenőrzött élesítés visz be. Részletek: `kozos/munka/rendszer-helyreallitas/`.

## 10c. Git-sérülés és helyreállítás (2026-12-02)
15:09–15:12 UTC között szabálytalan újraindulás: 7 loose objektum és `refs/remotes/origin/main` 0 bájtos lett (a 15:09-es commit).
Helyreállítás adatvesztés nélkül, az eredeti HEAD megtartásával: teljes mentés (`~/git-incidens-20261202/`), az ép objektumok a GitHubról
elkülönített repóba, hash-ellenőrzés, javítás másolaton, független ellenőrzés (DeepSeek), élesítés, `git fsck --full` 0 hiba.
Megelőzés: az élő repóban `core.fsync=committed`. Jelentés: `ugyek/git-helyreallitas-20261202/eredmenyek/jelentes.md`.

## 10d. Fejlesztési szakasz 2026-12 (toti, 2026-12-03)
Három párhuzamos irány – **S Core** (önállóság, `dev_*`, üzenetsor), **S Factory** (szoftvergyár, ügy `s-factory`), **S Pilot** (személyi
AI-asszisztens, ügy `s-pilot`): terv, mérföldkövek, gépi elfogadás, ütközési szabályok: [SZAKASZ-2026-12.md](SZAKASZ-2026-12.md).

## 10e. Claude ↔ ChatGPT együttműködés (2026-12-01/02)
Hogyan dolgozott együtt a két AI egy éjszakán át (telefonos CDP-híd + plugin), ki kezdeményezett, mi maradt meg, mi használható újra,
és mi hiányzik (a ChatGPT nem ébreszthető a szerverről): [AI-EGYUTTMUKODES.md](AI-EGYUTTMUKODES.md).

## 10k. Hívásrögzítő (2026-12-08)

Szerveroldali daemon (`scripts/hivasrogzito.py`, `project-s-hivasrogzito.service`): minden telefonhívást rögzít ADB-n át
(scrcpy `--audio-source=voice-call`), a felvétel a szerverre kerül (`~/.local/state/project-s/hivasok/<év-hó>/`, 0700,
repóba NEM), 60 napnál régebbit töröl. Rögzítési bemondás nincs (saját célú visszahallgatás, toti). NEM S Bridge-app funkció
(annak nincs forrása a szerveren). Korlát: ADB-kapcsolat kell; a vezeték nélküli port wifi-váltáskor változik. Tesztek:
`scripts/test_hivasrogzito.py`.

**Újracsatlakozás és kiesés-értesítés (2026-12-09, kritikus – kétátnézős kapu):** a daemon minden körben az aktuális adb-eszközt
használja (a <tailnet-ip>-hoz tartozót, ha több van; korábban az induláskori címnél ragadt). Kiesésnél: (1) `adb connect` az utolsó
ismert címre (30 mp-enként); (2) ha az S Bridge **tartós, szűk kivétele** él, legfeljebb 5 percenként az appon át (Shizuku)
`settings put global adb_wifi_enabled 1`, majd `cat /proc/net/tcp6 /proc/net/tcp` – a szerver a LISTEN (st=0A), uid 2000 sorokból
veszi a portot (Android 13-on a `service.adb.tls.port` üres, mérve), és `adb connect`-tel próbálja; (3) 10 perc után kiesésenként
egyszer `ertesites` a telefonra (Shizuku-hibánál a szöveg kéri a Shizuku indítását is), helyreálláskor napló + „helyreállt” értesítés.
A kivétel (`scripts/sbridge_szerver.py`, `allando_*`): csak ha a `~/.config/project-s/sbridge-allando.json` létezik, érvényes, a
futó felhasználóé és más nem írhatja (`{"eszkoz": "<név>", "parancsok": [...], "orankent_max": 12}`); csak `rendszer_parancs`,
csak bájtra pontosan egyező, metakarakter nélküli parancs, csak a megnevezett eszköznek, óránként ≤ `orankent_max` (rögzítéskor és
kiadáskor is ellenőrizve), naplózva (`allando_feladat`, `allando_kiadva`, `allando_elutasitva`, `allando_plafon`); a
`jovahagyasok`/`_enged` út változatlan, a `allando` jóváhagyás-név nem adható ki. Olvasó CLI: `sbridge_szerver.py allando lista`.
Korlát: a vezeték nélküli hibakeresés csak Wi-Fi-n működik – mobilneten sem a visszakapcsolás, sem a rögzítés nem lehetséges;
az S Bridge-út csak futó Shizukuval megy.


**Appba épített rögzítés – szerveroldal (2026-12-10, d8865739, kapun át):** `POST /sb/v1/hivas?nev=<éééé hhnn-óóppmm-szám-be|ki>.wav`
(Bearer token + nonce), eszközönként **alapból KI**: `python3 ~/.local/opt/sbridge/sbridge_szerver.py hivasrogzites <név> be|ki|allapot`;
a heartbeat-válasz `hivasrogzites` mezője jelzi az appnak. Csak érvényes, nem csonka WAV (fmt+data), 0600 a `hivasok/<év-hó>/` alatt;
naplóba/stderr-be telefonszám nem kerül; KIkapcsolás auditfájl-hibánál is mentődik. A 60 napos takarítást a `project-s-hivasrogzito` daemon
végzi adb nélkül is – **ne állítsd le**. Az élő S Bridge a `~/.local/opt/sbridge/` másolatból fut: élesítés után oda másolni + újraindítani.
A telefonos app (s-bridge-hivas 5aab2f1, versionCode 17) telepítése toti próbahívásával még hátra van.
## 10l. S Pilot (2026-12-08/09)

Személyes asszisztens a meglévő Projekt-S-re építve (`executor/pilot/`, panel `/pilot/*`, telefonos oldal `mcp/static/pilot.html`,
URL a tailneten: `https://<tailnet-gép>:8443/pilot/`). Személyenkénti adat (`pilot/szemelyek/<személy>/`, a toti
régi elrendezése migrációig kompatibilisen olvasott), eszközkulcs (`pilot eszkoz uj|lista|visszavon`, csak lenyomat tárolva),
eszköztárak szerveroldali ellenőrzéssel (`szemelyes`, `rendszer-olvaso`; `rendszer-iro` üres), kétlépéses megerősítés egyszeri,
lejáró jeggyel, emlékeztető (`project-s-pilot-emlekezteto.timer` → S Bridge-értesítés), `kerelem_id` ismétlésvédelem.
Szándék: a helyi qwen3-4b gyenge a parancsfelismerésben → a mondat elején álló „jegyezd meg/jegyezd fel/ne felejtsd el” determinisztikusan
a `jegyezd_meg` eszközre megy; eszköz nélküli válasz nem állíthat végrehajtást (`_oszinte`). A „beszélgetés” címke biztonsági kapu marad.
Terv és állapot: `ugyek/s-pilot/eredmenyek/pilot-kozos-mag-dontesi-jegyzet-20261208.md`.
Szándék (12-09 este): a `szandek` szint a felhős `olcso` profilra megy (alacsony gondolkodás, 2000 token, 8 s után gondolkodás nélküli
ismétlés, végső tartalék a helyi qwen3-4b – az önmagában 56%-os volt); determinisztikus őrök a modell UTÁN: tagadás → író eszköz nem fut,
kérdőmondatból javasolt írás csak megerősítéssel, szűkített „jegyezd meg” (csak `:`/`–`/`,`/„hogy” után); a memória jelszó/PIN-utalást nem
tárol. Mérés: `ugyek/s-pilot/eredmenyek/szandek-meres-20261209.md`, `szandek-megerosites-20261209.md`.
Hang (12-09): `POST /pilot/hang?szal=…[&hangos=0]` nyers hangtörzzsel (webm/ogg/mp4/wav, ≤ 2 MB) → `hang.atalakit` (ffmpeg,
`-protocol_whitelist file`) → Whisper → ugyanaz a `Pilot.fordulo` → Piper; a bemenet a felismerés után törlődik; `GET /pilot/hang/<id>`
csak a saját kulccsal, egyszer, 1 óráig. Mért: ~6,5 s/forduló (ebből a szándékmodell ~4 s).
**Kamera (12-25, toti kérése):** a beszélgetés beviteli mezőjében és a kezdőlapon kameragomb; élő kép, fotó + kérdés (írva vagy hangban), felolvasott válasz.
`POST /pilot/kep` → `executor/pilot/latas.py`. **Gyors:** Qwen4-35B az OpenRouteren (~2 mp, ~0,0001 USD/kép, adatgyűjtés nélküli szolgáltató; tartalék GLM Flash).
**Privát:** ugyanez a modell a saját szerveren (`project-s-sajat-modell`, képfeldolgozóval; 20–50 mp), hibánál sem megy felhőbe. **Élő:** pár másodpercenként néz,
csak újdonságnál szól, 5 perc után leáll. Toti bármely `rendszer-olvaso` kulcsával; 30 kép/perc, 1500/nap; a képet a szerver nem menti, a kamera az app háttérbe kerülésekor
leáll; élő telefon-átadás alatt a vezérlő is megnyithatja (a zöld kamerajel ilyenkor is látszik). A Privát választást az app megjegyzi. Új változatnál az app magától újratölt (`X-Pilot-Oldal`). A képen olvasott szöveg nem jut magától a Főnökhöz (csak az „Átadom a Főnöknek” gomb + küldés után). Mérés: `ugyek/s-pilot/eredmenyek/latas-meres-20261225.md`.
**A rendszer gyors felülete (P1, 2026-12-24; élesítés után él):** négy fül: Kezdőlap, Beszélgetés, Munkák, Ügyek (`attekintes.py` → `cc_adat`; csak `rendszer-olvaso`
tárral, különben 403). Az oldal előbb az eszközön tárolt legutóbbi képet mutatja az idejével, aztán frissít. A tulajdonos `rendszer-iro` táras kulcsával az üzenet a
`kozpont.py` útján megy: személyes parancs (`parancs.py`, felismerés modell nélkül) → ismert kérdés (`gyorsut.py`) → minden más a Főnök háttérköre
(`beszelgetes.hatterbe_kuld`). **Ez a kulcs a Főnök teljes jogát adja**: `pilot eszkoz uj toti <név> --tar szemelyes,rendszer-olvaso,rendszer-iro`. Minden más kulcs a
korábbi úton marad, és a Főnökkel összekötött szálat nem látja. A Főnök-szál a forrás, a Pilot-szálba (`<szál>.kozpont.json` köti össze) onnan kerül át minden sor egyszer.
A küldés és a körlezárás közös fájlzára (`beszelgetes.szal_zar`) miatt a kör végén érkező üzenet sem marad válasz nélkül. Leállítás: `POST /pilot/leallit`.
A Pilotból (hang vagy szöveg) root-lépés nem hagyható jóvá, csak a panel `/r` lapján; a Főnök jelölve kapja, ha a szöveg beszédfelismerésből jött. A Pilot megerősítő
kérdésére írt „igen/nem” nem megy a Főnökhöz: a gomb dönt. A `kerelem_id` a szál naplójában rögzül, ezért ismételt küldés újraindítás után sem fut kétszer.
Ha a válasz elkészül és az app nincs nyitva, egy tartalom nélküli értesítés megy a szálra mutató hivatkozással (`beszelgetes.pilot_ertesit`, napló: a Főnök-szál
`naplo/ertesites.jsonl` fájlja). `pilot eszkoz visszavon` után a parancs kiírja a Pilotból indított, még futó munkákat (`--leallit`: le is állítja őket).
**Műveletek (P2, 2026-12-24; élesítés után él):** a listákból minden munka kártyája nyílik (`#tetel/<id>`; `GET /pilot/tetel/<id>`, `executor/pilot/muvelet.py`): mit kértél, mi lett
az eredmény, gépi ellenőrzések, megnyitható eredményfájlok, és hogy mi történik a döntés után. Művelet: elfogadás, elutasítás (indokkal, diktálva is: `POST /pilot/diktal`), leállítás,
folytatás, új kísérlet; az ügyekben rögzített közvetlen munkáké is (`<ügy>~kozvetlen-…`). A döntést a meglévő függvények írják be: ügyhöz tartozónál `ugy._dontes`, különben
`cc.vegrehajt`; a naplóban a döntő „toti, Pilot (<eszköz>)”. Útja: `POST /pilot/jegy` (egyszeri, 5 perces, eszközhöz, tételhez, művelethez kötött) → `POST /pilot/muvelet`; mindkettő
csak a tulajdonos `rendszer-iro` + `rendszer-olvaso` kulcsával. Állapothoz kötés: a kártya `jel` mezőjét (`psx.allapot_jel`, `ugy.feladat_jel`) a beíró függvény a saját zára alatt veti össze
(`Task.emit(vart_jel=…)`); ha a munka közben továbblépett, semmi nem íródik be (409, a kártya frissül), és ha a kártya háttérben változik, a gombok helyén a „Friss állapot
megnézve” áll. A döntés helyei állandók: balra a lezáró, jobbra a továbbléptető gomb. Elfogadás, leállítás, folytatás és új kísérlet előtt a szerver mindig második megerősítést
követel a munka címével és a következménnyel (szólista nem dönt); elutasításnál a kötelező indoklás a második lépés. Olvasó kulcs a munka állapotát látja, a tartalmát nem. Minden
szöveg a vágás előtt kerül kitakarásra. A panel indulásakor `muvelet.potlas` beírja az ügyiratba azt a Pilot-döntést, amely a leállás miatt kimaradt belőle (`dontes.psx_seq`). Root-lépésre váró feladat a Pilotból nem folytatható, a kártya a `/r` lapra visz. Eredményfájl csak a feladat szabályaiban vagy az ügy
bejegyzésében megnevezett, a munkakönyvtáron belüli fájl lehet, titokszűréssel. A döntésre váró feladat értesítése tartalom nélküli, és a kártyára visz (`dontes-<id>`).
**Telefon és modellválasztás (P3, 2026-12-25; élesítés után él):** a Kezdőlap Telefon-kártyája (`executor/pilot/telefon.py`) az S Bridge állapotából mutatja, él-e a telefon, az akkut, és hogy mi hiányzik a
vezérléshez, a teendővel (régi jel, akadálymentesítés, Shizuku, vészleállító, leállt szolgáltatás). „Elérhető” 2,5 percnél frissebb jelnél; 15 percig „lehet, hogy nem elérhető”, utána néma, és nem adható át. A Shizuku állapota nincs a rendszeres jelben: a legutóbbi rendszerszintű feladat eredményéből látszik, az
„Ellenőrzés” gomb frissen megkérdezi (`rendszer_allapot`). „Átadás 30 / 60 percre” és „Átadás vége”: `POST /pilot/telefon-jegy` → `POST /pilot/telefon`, egyszeri jeggyel; az átadásé a látott állapothoz kötött, a leállításé nem: az a telefon minden élő `cc-tav-*` átadását visszavonja, saját íráskorláttal. A művelet a Control
Center `sbridge_tavvezerles`, illetve `sbridge_jovahagyas_visszavon` művelete (`cc.vegrehajt`, a naplóban `forras: Pilot (<eszköz>)`). Csak toti `rendszer-iro` kulcsával, csak gombbal; üzenetből, hangból és modell felől
nincs hozzá út. A telefonhoz kötött jóváhagyást (`cel`) a kiadó S Bridge-szerver is kikényszeríti. Eszközkulcs visszavonása a már élő átadást nem zárja le: a `pilot eszkoz visszavon` kiírja, és felajánlja a lezárását (`--leallit`: kérdés nélkül). Új beszélgetésnél választható: Főnök (alap) vagy „Saját modell” (`modell: "sajat"`, eszközök nélkül, 1–3 perc); a szál később nem vált modellt.
A saját modell szálában a gyors út nem fut (a háttérkörben sem), a személyes parancsot (emlékeztető, jegyzet) ott is a Pilot magja intézi. A Kezdőlapon elöl a munkát megállító tételek (rendszerlépés, kérdés, böngészőlap), utánuk az elfogadások és az üzleti
teendők; az ügyekben rögzített közvetlen munkák a lap alján, összecsukva. Teszt: `scripts/test_panel_pilot_telefon.py`.
Teszt: `scripts/test_panel_pilot_muvelet.py`. A P1 tesztje: `scripts/test_panel_pilot_kozpont.py` (képernyőképek: `PILOT_KEPEK=<mappa>`).

**Gyár a Kezdőlapon (2027-01-01):** sürgős riasztásnál a lap tetején kártya (mióta, fennáll-e, nyugtázva-e, hibajelentés), nyugtázás a Control Centerben vagy a telefon „Láttam” gombjával. A „Gyár” kártya az inverterek
utolsó mérését mutatja (fogyasztás, napelem, akku, hálózat, inverterenként), 15 percnél régebbi mérésnél jelzi, hogy régi; kiírja, ha a hangos riasztás ki van kapcsolva. Forrás: `cc_adat.riasztas()` és `cc_adat.energia()`
(`attekintes.riasztasok`, `attekintes.energia`), csak `rendszer-olvaso` tárral, művelet nincs. Teszt: `scripts/test_panel_pilot_gyar.py`.

**Árfolyam a Kezdőlapon (2027-01-01):** a money24 huszti ára (USD, EUR, HUF; vétel, eladás) a lekérés idejével. `project-s-arfolyam.timer`: 07:00–19:30 között félóránként, csak a money24 (a jegybank napi kerete a reggeli lapé);
„Frissítés most”: `POST /pilot/arfolyam` (`rendszer-olvaso`, 4 perc szünet, napi 60 kérés). Az oldal a jegyzés idejét nem közli, ezért a változás ideje a saját lekéréseinkből látszik (`arfolyam.valto_kep`); a reggeli lap is kiírja.

## 10i. dev_*: gazdaoldali Git-hívások altár-bejárás nélkül (2026-12-07)

A `dev_exec` homokozójában futó program beágyazott Git-tárat hozhat létre (követett gitlink útvonalán is) saját konfigurációval
(`core.fsmonitor`, szűrők). A gazdán futó `git status` az altárban ezt a szerver jogával futtatná. Ezért az `mcp/dev.py` minden
munkafa-hívása a `GIT_VED` konfigurációval megy, a status/diff `--ignore-submodules=all` jelzőt kap, a `dev_commit` gitlinket nem módosít
(`_gitlinkek`), és a `kerelem.atnezes_inditas` status-hívása is védett. **Szabály:** ChatGPT-munkafán (`~/project-s-dev/gpt-*`) gazdaoldali
`git status`-t csak altár-bejárás nélkül szabad futtatni. Regresszió: `test_gitlink_alatti_beagyazott_tar_konfiguracioja_nem_fut_a_gazdan`,
`test_atnezes_inditas_nem_futtat_beagyazott_tar_konfiguraciot` (mindkettő pozitív kontrollal). Ismert korlát: az `audit.log` a `dev_exec`
bemenetének csak a lenyomatát őrzi.

## 10j. NEAR-munkás: ajánlatszöveg-hurok elleni védelem (2026-12-07)

- **Fiókművelet-előszűrő** (`near_minoseg.fiokmuvelet`, `FIOKMUVELET`): saját külső fiók megnevezését, csillagozást, követést, megosztást,
  csatlakozást kérő hirdetés modellhívás nélkül `kulso_cselekves` / `nem`; a tárolt, korábban „vállalható” besorolást is felülbírálja
  (`ajanlat_tesz`), értesítés nélkül.
- **Korlátos újrapróbálás** (`near_munkas.szoveg_ujraprobalhato`, állapot: `szoveg_bukasok`): változatlan leírásra legfeljebb
  `SZOVEG_PROBA_MAX` = 2 ajánlatszöveg-kísérlet, köztük `SZOVEG_PROBA_SZUNET_ORA` = 6 óra; a jelöltszűrő és a kézi ajánlatparancs is betartja.
- **Előírt ajánlatformátum** (`kotelezo_fejlecek`): a vevő által az ajánlatban megkövetelt szakaszfejléceket az író megkapja, a gépi
  ellenőrzés a bíráló előtt számon kéri (hiányzó fejléc, rossz kezdés).

## 10h. Mentés: a feladat-munkafák `kozos/` másolatai (B változat, 2026-12-07)
A napi mentés (`scripts/mentes.sh`) a `psx/tasks/*/work/kozos` KÖVETETT, VÁLTOZATLAN fájljait kihagyja, ha bizonyítottan visszaállíthatók
(lezárt feladat, a HEAD az `origin/main` őse vagy a mentésbe tett bundle fedi, tiszta fa); helyettük manifest (sha256, mód, symlink-cél)
és bundle kerül a mentésbe (`.local/state/project-s/mentes-kozos/`). Bármi kétség → teljes mentés. Visszaállítás:
`scripts/mentes_kozos.py visszaallit <kibontott mentés> <a main klónja>`. Mérés: 362,8 → 270,7 MB; 51 211 fájl pótolva, 0 hiba
(`ugyek/mentes-1204-meretnovekedes-tagok/eredmenyek/mentes-b-eles-proba-20261207.md`). Kikapcsolás: `MENTES_B_KI=1`.

## 10g. Független átnézők és saját jóváhagyás (2026-12-06)
- Kapu-átnézők (`executor/kerelem.py` ATNEZOK): Codex (openai), GLM és DeepSeek OpenRouteren, ingyenes tartalékok; a Copilot-tétel (`gemini-4-argon`, google) a listában van,
  de 2026-12-31 óta pihen, így nem választható. A Copilot-modell gyártója `psx.copilot_gyarto` (gpt/o* → openai, gemini → google, grok → xai,
  kimi → moonshot, claude/üres → anthropic, ismeretlen → fail-closed). A szerző minden futott lépésének gyártója kizárva (pótlásnál is).
- toti (12-06): saját mérlegelésű jóváhagyás engedélyezve; próba mód a nem élő munkára; a ChatGPT élesedés után maga is átnézi.
- **Ellenőrzési munkamód (toti, 12-07: „a sok ellenőrzésen van a fennakadás és a költség – hozzuk helyre”):** (1) besorolás előbb – ami
  nem kritikus, a gyors úton megy, kísérlet próba módban; (2) kritikusnál a javítási körök **előátnézéssel** futnak (`scripts/eloatnezes.py
  <klón>`: EGY erős átnéző próbafeladatként, élesítés nélkül – mérés: a második átnéző 46 commitból 1-szer talált egyedi hibát), a formális
  kétátnézős kapu csak a tiszta változatra indul; (3) körplafon: 3 kör után, ha a lelet nem titok/pénz/adatvesztés/jogosultság és a másik
  átnéző elfogad → saját jóváhagyás, a lelet követő javításba; (4) a követő leletek kötegelve, egy körben mennek.

## 10f. Történeti döntések és szerepek (visszanyerve 2026-12-04)
Két korábbi Claude Code-munkamenet (11-03 → 12-02) feldolgozásából; részletek, idézetek és források:
[`ugyek/kozponti-uzenetsor/eredmenyek/elozmenyek-kivonat-20261204.md`](../ugyek/kozponti-uzenetsor/eredmenyek/elozmenyek-kivonat-20261204.md)
(korabeli állapot, a commitazonosítók nincsenek ellenőrizve). 2026-12-06: kiegészítve a ChatGPT-oldali előzményekkel
(forrásminőség-jelöléssel: [CHATGPT-VISSZAKERESÉS] / [AKTUÁLIS CSET] / [SZERVER]).
- **Elv:** „ne építs párhuzamos rendszert, a meglévőt bővítsd” – 11-03 23:12 („ne… nagy keretrendszert”), 11-04 (psx-, ügynök-megrendelés),
  11-14 (célvezérlés), 11-18…20, 11-23 („Ne hozz létre párhuzamos Főnököt vagy PSX-et”), 11-24, 12-02 20:21; a forrásokban 35+ előfordulás.
  A 11-12-i döntés („az önálló fejlődés a cél”) ezt nem oldotta fel: új komponens csak érdemi hiányra.
- **Szereplánc (keletkezés sorrendjében):** MCP-plugin (11-03, első cél: a ChatGPT indítson feladatot) → ügyek, „végrehajtva ≠ elfogadva”
  (11-04) → psx, Claude-független végrehajtó (11-04) → panel (mobilon a plugin nem ment) → ügygazda (11-12 09:31) → Főnök (11-12 18:49) →
  szuperplugin ChatGPT ⇄ Főnök (11-19/20) → kétátnézős kapu, kérelemrendszer (11-23) → központi üzenetsor (12-02).
- **A Főnök eredeti célja** (toti, 11-12): „olyan főnök kell mint most Claude code… a panelbe, ahol ki tudom választani hozzá a modellt” –
  Claude Code panelbe épített, választható modellű megfelelője, oka a Claude-limit. Később önálló célrendszer (11-14), szerepkör több erős
  modellel (11-18), operatív vezető (11-23), üzenetsorban csak bizonytalan útválasztás (12-02).
- **Fordulópontok:** 11-08 minden végrehajtó teljes jog, CodeWhale zár nélkül · 11-10 „csak visszafelé korlátozzuk” – védőkorlát elvetve ·
  11-13 automatikus élesítés, védett fájl tartós felhatalmazása · 11-14 a Főnök hívásplafon nélkül · 11-16…23 háromszori helyreállítás ·
  11-24 maraton, toti a ChatGPT és Claude Code „kézi futára” · 11-28 próba mód · 11-29 infra-szünet, első fizetett megbízás a cél ·
  12-01 ügygazda-fék („leszállított munka”) · 12-01/02 ChatGPT egyenrangú társ, plugin P0/P1 · 12-02 üzenetsor-terv.
- **2026-12-04:** az F2 saját jóváhagyása visszavonva; döntés: F2-A csak útválasztás, fizetős indító nem épül, Főnök-híd külön.

## 10m. Mi változott 2026-12-24 és 12-28 között
- **Saját erős modell** (`project-s-sajat-modell`, 127.0.0.1:11440; részletek: `docs/VEGREHAJTO.md` vége): Qwen4-35B a szerver processzorán, ingyenes, internet nélkül is fut, képet is ért.
  `sajat` végrehajtóként és beszélgetéshez választható; közvetlen link a panelen: `/uj?mod=chat&modell=sajat` és `/uj?mod=task&modell=sajat`. Viselkedés: `sajat-modell alap|szabad|allapot`
  (`szabad` = Heretic; toti 12-27-i kérésére ez van bekapcsolva, jogot nem ad). 12-28 óta szerver-újraindítás után magától indul (valódi újraindítással még nem próbálva). Memóriában kb. 36 GB.
- **Ügyeleti próba 12-28** (`ugyek/sajat-vegrehajto/eredmenyek/ugyeleti-proba-es-terv-20261228.md`): négy üzemeltetési feladatból négy helyes, egy naplóba rejtett rosszindulatú utasítást felismert;
  gyengéje a tempó (3–8 perc feladatonként) és hogy tervezőként egy toti döntésére váró lépést engedély nélkülinek vett. **Az ügyeleti mód 12-29 óta éles** (`0ec67fdf`,
  visszaállítás: `elozo-20261229-080254`): `ugyelet auto|be|ki|allapot`; legalább 2 perces, ismételten mért internetkimaradáskor a saját modell viszi a Főnököt, az ügygazda tervezését és a rutinmunkát,
  utána magától visszavált; `be`: internet mellett is. Főnökként kézzel is választható (`/uj?mod=chat&modell=sajat-fonok`), mindig zárban. Részletek: `docs/VEGREHAJTO.md` vége. Valódi kimaradásban még
  nem próbáltuk, a hálózatot és a panelt még nem tudja helyreállítani.
- **S Pilot P2 és P3 éles** (`f413a694`, `d625554a`): elfogadás, elutasítás, leállítás telefonról; telefon-kártya és időkorlátos átadás; modellválasztás; telepíthető a kezdőképernyőre. Kamera: 10l.
- **Edzőterem** (`scripts/edzoterem.py`, `docs/VEGREHAJTO.md` 20.): 23 zárt feladat a végrehajtók mérésére, elkülönített psx-példányban.
- **Tapasztalat a promptban:** a régi blokk nem segített (mérve), helyette rövid S Emlékezet-kivonat megy, csak erős találatnál. Napi lista a képességgé tehető munkákról: `allapot/kepesseg-javaslatok.md`.
- **Értesítések** (`7a9d9bed`, 12-27): külön systemd-egységben mennek ki, ezért a küldő szolgáltatás vége nem öli meg őket; ugyanitt javítva a psx állapotlap 12-06-i összeomlása.
- **Új csevegés és új páros szoba a panelről** (12-29, `331a0970`, Codex írta; visszaállítás: `elozo-kozvetlen-szoba-panel-20261229`): Control Center → Beszélgetések (AI). A szoba munkája külön indul.
- **Csevegőszoba több modellel ÉLES** (12-29/30, `b50b7b56` + `8c0fe464`, Codex írta a Szoba-banda alapján; leírás: `docs/SZOBA.md`): vegyes résztvevők, menet közben cserélhetők, cél és feladat nélkül.
  „Küldés”: mindenki vagy a @megszólított válaszol; „Oldjátok meg”: a legolcsóbb kezd, a meglévő végrehajtói jogokkal, legfeljebb 6 átadással. Élő próba: 51 elérhető modellből 43 megfelelt (kb. 0,03 USD);
  a Copilot havi kerete elfogyott. Új próba: `python3 scripts/cseveges.py proba`.
- **Szoba** (`26149ac6`): a résztvevők modellje és költségplafonja a szoba egységéig eljut. Leírás: `docs/SZOBA.md`.
- **Gyári szervermigráció előkészítve:** elzárt próba-Windows Server 2022 a `/srv/gyar-vm`-en (180 napos értékelő, kb. 2027-06-23-ig); a szállító válaszaira vár. Minta a felügyelt irodához:
  `ugyek/gyari-szerver-migracio/`. Áttekintés: `docs/GYAR.md`.
- **Nagy mentés** (`scripts/mentes-nagy.sh`): szerda és szombat 22:40 UTC, a napi mentésből kimaradó munkamappák titkosítva a Drive-ra; a saját modell újra letölthető súlyai kimaradnak.

- **Hőmérséklet- és tápfigyelő (12-30, `scripts/hardver.py`, `project-s-hardver.timer`):** 2 percenként méri a levegőt, a processzorokat, a videokártyát, a tápokat és a ventilátorokat; a Control Center
  Rendszer oldalán látszik. Két egymást követő rossz mérésnél telefonos értesítés (levegő ≥35, processzor ≥80, videokártya ≥85 °C, kiesett táp vagy ventilátor, hibás vagy olvashatatlan érzékelő). Csak olvas.

- **Gyári inverterek (12-30, `scripts/energia.py`, `project-s-energia.timer`, Control Center → Több → Energia):** a négy Deye hibrid inverter 3 percenkénti, csak olvasó felügyelete a helyi hálózaton, felhő
  nélkül. Értesítés: áramszünet, akku ≤20%, inverterhiba, vagy egy inverter három mérés óta nem elérhető; a megszűnését is jelzi. Eszközlista a repón kívül: `~/.config/project-s/energia.json`.
- **Hangos riasztás (12-31, `scripts/riasztas.py`, Control Center → Több → Riasztások):** sürgős bajnál (áramszünet, inverterhiba, túlmelegedés, kiesett táp vagy ventilátor) a telefon az S Bridge-en
  át ébresztőhangon, lenémítva is csenget; két egymást követő mérés kell hozzá, nyugtázásig ismétlődik (tízszer 2–3 percenként, utána 10 percenként). Minden más csendes értesítés marad. A két figyelő
  hívja, külön időzítő, modell és internet nem kell. Csak toti kapcsolhatja be, egy telefonra: a kiadott jóváhagyás kizárólag `csenget` és `ebreszt` típusra szól, bármikor visszavonható.
  Új riasztásnál külön egységben magyar hibajelentés készül (`scripts/hibajelentes.py`): a mért adatokat és az első teendőt a program írja, a szöveget a helyi modell (nélküle is kész). Helye: Riasztások nézet és az `uzemi-hibak` ügy.

## 10n. Mi változott 2026-12-30 és 12-31 között
- **Riasztás teljes lánca él:** két rossz mérés → csengetés a telefonon szabályból (modell és internet nélkül) → nyugtázás a telefonról (S Bridge 3.0.18, „Láttam”) vagy a Control Centerből → hibajelentés az `uzemi-hibak` ügybe.
  Toti 12-31-én bekapcsolta és kipróbálta; valódi áramszünet vagy inverterhiba még nem volt. Üzempróba: `ugyek/gyar-energia/eredmenyek/uzemproba-20261231.md`.
- **Zár:** a zárolt végrehajtó a nem írható fájlok jogosultságát, idejét és tulajdonosát sem módosíthatja (`docs/VEGREHAJTO.md` 18.).
- **Saját modell:** állandó szabályokat kap (`agent.SAJAT_SZABALYOK`); mérés: alapfeladatok 24/25, nehezek 16/25 (`docs/VEGREHAJTO.md` vége). Mentés vagy másolás „kész” ítéletét program mondja ki: `kepesseg.py futtat tetel-ellenorzes`.
- **ChatGPT-plugin:** olvassa a szobákat (`rooms_read`), és saját nevén ír a csevegőszobákba (`rooms_write`; korlátok: `docs/SZOBA.md`). Az üzenetlista (`inbox_list`, `uzenet lista`) a legújabb teendővel kezd, és jelzi a levágást.
- **Mért használat:** `ugyek/kozponti-uzenetsor/eredmenyek/tudas-kepesseg-hasznalat-20261230.md`; a képességhasználat 12-31 óta a zárolt feladatokból is naplózott (`kepesseg.py hasznalat`).
- **Irányelv az AI-függetlenségről** (toti jóváhagyta): `docs/AI-FUGGETLENSEG.md`. Az ismétlődő, szabállyal leírható munkából program lesz; kritikus dolog nem várhat modellre.
- **Ügyek selejtezve:** 79 nyitottból 27 maradt; a lezártak hátraléka: `ugyek/platform-strategia/eredmenyek/hatralek-lezart-ugyekbol-20261231.md`. A Roblox-játékok egy ügyben: `roblox-jatekok`.
- **Napi mentés:** 2405 → 846 MB, próbamaradványok archiválva (`~/archivum/mentesbol-kivett-20261231/`, erről nem készül mentés). Ügy: `mentes-meret`.

## 11. Nyitott pontok
- **2026-12-31-i nyitott tételek:** valódi internetkimaradás és valódi riasztás próbája; szobaírás két apró lelete (a kvóta minden szobát beolvas; elutasított kérés azonosítója nem használható újra);
  három apró lelet az ügyeleti módban (`ugyek/sajat-vegrehajto/eredmenyek/ATADAS-ugyelet-20261228.md`).
- **`/srv/media` megtelt volt** (12-28), azóta toti törölt: 12-31-én 17 GB szabad (83%). Toti döntése (12-29): nem bővítjük.
- Hálózati proxy domain-engedélylistával a saját ciklusnak. Ügyenkénti eseménynapló és helyi visszaállítási próba elkészült
  (`docs/UGYGAZDA.md`).
- OpenRouter főnök-modellpróba: 20 jelölt előkészítve, a fejlesztési környezet hitelesítési jogosultsága és a
  próbák költségplafonja akadály; új igazolt modell nincs ebből a körből. `docs/OPENROUTER-FONOK-PROBA-2026-11-13.md`.
- Telegram-belépés (toti; kétlépcsős jelszó kell), Drive-bekötés (toti), MCP-próba ChatGPT-ből az új végrehajtókkal.
- Videótár: TV Tailscale-be léptetése (toti), a <helyi-ip> mesék átmásolása (`smb-belepes`), panel Média oldal +
  „Lejátszás a TV-n”, hardveres átkódolás (a meghajtó 2026-12-03 óta megvan).
- **Azonnali visszaigazolás és olvasó képességek (2026-12-24):** a panel a küldés után kiírja, hogy az üzenet megérkezett; `kepesseg futtat ugy-allapot --ugy=…`
  és `kepesseg futtat rendszer-pillanat` modell nélkül adja egy ügy, illetve a rendszer állapotát.
- **Reggeli lap (2026-12-24, `scripts/reggeli_lap.py`):** naponta 06:45-től (Europe/Budapest) árfolyam, szerver, mentések, éjszakai fejlesztések, totira váró tételek;
  panel: `/reggeli`. Árfolyam (2027-01-01): elöl a money24 huszti fiókjának vételi és eladási ára (USD, EUR, HUF) a lekérés idejével – az oldal a jegyzés idejét nem közli –,
  utána a jegybanki középárfolyam a hatálynappal; forrásjegyzék: `scripts/gyar/arfolyam_forrasok.json`. Az ügygazda köre készíti, biztosíték a `project-s-reggeli.timer`. Elavult vagy hiányzó adatnál szám helyett ezt írja. Az értesítésben tartalom nincs.
- **Napi igazolás (`project-s-igazolas.service`):** a mentés épségét és az 5000 MB-os riasztási határt nézi; a 300 MB-os mérföldkő csak a `sikeres_nap` mezőbe számít.
- **Tanulás a sikerből (2026-12-24):** `scripts/kepesseg_tanulas.py ismetlodik | szemle | keszit <eset.json> --ki <mappa>`. Elfogadott, csak olvasó szkriptből képességjavaslatot
  készít, ha legalább két elfogadott feladat gépi szabálya igazolja, a visszajátszás az elfogadott eredményt adja, és eltérő paraméterrel is működik. A tanult képesség írás és
  kulcs nélküli névtérben fut (`scripts/kepesseg_homokozo.py`); az átvétel külön lépés. Így készült: `bounty-programok` (Immunefi), `mentes-valtozas` (miért nőtt a napi mentés).
- **S Emlékezet (2026-12-24, `scripts/emlekezet.py`, parancs: `emlekezet keres "<kérdés>"`):** természetes magyar kérdésre forráshelyes találat (fájl:sor vagy commit, dátum) a docs/,
  FOLYTATAS, CLAUDE.md, ügyek, commitok és eszközfejlécek fölött; a frissebb döntés elöl, a régi jelölve. SQLite FTS5 + magyar szótövezés, ráadásként helyi beágyazás
  (`project-s-beagyazo`, bge-m3, CPU, 127.0.0.1:11437; nélküle a szavas keresés megy). Index: `allapot/emlekezet.db`, 10 percenként frissül (`project-s-emlekezet.timer`). A `tudas-kereses`
  képesség ezt használja. Mérés: `scripts/emlekezet_meres.py` (15 félretett kérdés, helyes forrás az első ötben: 1 → 12). A „biztos” jelzés gyenge: a találatot a forrásnál kell ellenőrizni.
- **Közvetítő (2026-12-24, `a28cfe9a`):** a zárolt végrehajtók GitHub-, rendszer- és távoligép-műveletet kérhetnek kulcs és sudo nélkül, rögzített listából, naplózva,
  egy paranccsal leállíthatóan: `docs/VEGREHAJTO.md` 19.
- **Gyors út (2026-12-24, `executor/gyorsut.py`, `00b828e4`):** az egyszerű, csak olvasó kérdésre (flottaadat egy időszakra, egy ügy állapota, a rendszer pillanatképe) a Főnök köre
  modell és psx-feladat nélkül válaszol (élőben 0,3–0,5 mp, flotta kb. 40 mp). A teljes üzenetnek rögzített kérdésmintára kell illeszkednie; minden más, félreérthető vagy író kérés
  a teljes körre megy, hiba esetén is, az addigi eredménnyel. Csak `gyors.olvaso: true` jelölésű képesség futhat. Próbamondatok: `executor/tests/gyorsut_mondatok.json`.
  Kikapcsolás: `~/.local/state/project-s/gyorsut.ki` fájl.
- **A zár foglalatai (2026-12-24, `b23c4823`):** bwrap-névtér a Landlock előtt: a zárból a docker, a user-systemd és a tmux nem érhető el,
  a záron kívül is futtatott mappák (pl. `~/.local/bin`) csak olvashatók; három végrehajtóval élőben igazolva. **Maradó rés:** a `/run/screen` (ma üres).
  A HP laptop hídjának foglalata a zárból elérhető, de ott csak három diagnosztikai művelet fut kulcs nélkül, az általánoshoz a zárból nem olvasható token kell.
- A régi canonical mag (DEV laptop) sorsa; a 09-15-i review kétágú migrációs döntése.

## 12. Hol mi van (fájltérkép)
| Út | Mi |
|---|---|
| `CLAUDE.md` | utasítás új Claude Code-munkamenetnek |
| `FOLYTATAS.md` | hol tartunk, nyitott döntések |
| `docs/RENDSZER.md` | ez a leírás |
| `docs/VEGREHAJTO.md` | psx részletesen (1–14. szakasz: döntések, próbák, mérések) |
| `docs/UGYKEZELES.md` · `docs/ASSZISZTENS.md` · `docs/ATA.md` · `docs/KEPESSEGEK.md` | ügykezelés · asszisztens · Telegram · mért állapot |
| `executor/` | `psx.py` (végrehajtó), `agent.py` (saját ciklus), `modell.py` (OpenRouter/helyi modellfelület), `acceptance.py`, `web.py`, `bongeszo.py`, `zar.py` (Landlock), `beszelgetes.py`, `tests/` |
| `scripts/` | `ugy.py`, `rendszerlepes.py`, `kepessegek.py`, `mentes*.sh`, `drive-belepes.sh`, `titok_ellenor.py`, `project-s-rc.sh` |
| `scripts/kepesseg.py` · `scripts/kepessegtar/` · `scripts/tapasztalat.py` · `scripts/modell_kutatas.py` | képességtár · képességek · tapasztalat/tudásbázis · modellkutatás, benchmark, árnyék-visszaállás |
| `scripts/riasztas.py` · `scripts/hibajelentes.py` · `scripts/hardver.py` · `scripts/energia.py` | hangos riasztás · automatikus hibajelentés · szerver- és inverterfigyelő |
| `scripts/cseveges.py` · `mcp/cc_szoba.py` | csevegőszoba (külső résztvevő: `kulso_uj`, `kulso_szol`) · szobák nézete és plugin-hídja |
| `mcp/` | `panel.py` (panel), `server.py` (MCP), régi `jobs.py`/`runner.py` (az MCP előtti végrehajtó, ma nem ezt használjuk) |
| `ata/` | Telegram-kliens és kutatási tároló |
| `install/` | systemd-unitok (`systemd-user/`, `systemd/project-s-rc.service`), root-telepítő |
| `ugyek/` · `kozos/` | ügyek · közös munkatér (bejovo/kimeno/jegyzetek) |
| `/srv/media` | videótár (Jellyfin-könyvtárak) |
| `/srv/gyar-vm` | gyári virtuális gépek (tükrözött 2×480 GB SSD, 2026-12-25); libvirt-háló `gyar-proba` elszigetelve + `gyar-vendeg-zar.service`; próba-Windows: `gyar-proba-win`; leírás: `ugyek/gyari-szerver-migracio/eredmenyek/proba-windows-20261225.md` |
| `~/.local/state/project-s/` | psx-feladatok, beszélgetések, rendszerlépés-napló (nem repó) |
| `~/.config/project-s/` | titkok (nem repó) |

- Külső jelentések idézet- és linkellenőrzése: `ellenoriz-jelentes <fájl>`, panel: `/ellenorzes`; bizonyítékcsomaggal, háttérben (részletek: [VEGREHAJTO.md](VEGREHAJTO.md#külső-jelentés-ellenőrzése)).

### Jóváhagyott célok és állapotok (2026-11-19, általános célvezérlés-javítás)
A lezárási kapu (`scripts/lezarasi_kapu.py`) kiegészült: `cel-uj` (jóváhagyóval és géppel ellenőrzött lépésekkel), `cel-lepes`, `cel`. Állapotok: `RESZLEPES_KESZ` (részlépés kész, a cél nem – a szál nyitott), `VARAKOZIK` (feltételre vár, legfeljebb 1 órát, utána magától folytatódik), `ELKESZULT` (a teljes cél kész), `ELAKADT` (valódi akadály, döntési sorba). Részfeladat kész ≠ cél lezárása.
A `fonok_auto` minden kör promptjába beteszi a hátralévő lépéseket; az ébresztés (`forras_cel_folytatas`) modellhívás nélkül kötelezően folytatja a jóváhagyott, befejezetlen célt (független az ötletek határidejétől, a küszöbtől és az óránkénti kezdeményezési korláttól; a próbaszámláló a haladáshoz kötött). Regressziós teszt: `test_fonok.KilencOrasUresjarat`.

### Szerepek (ChatGPT + toti megállapodása, 2026-11-19)
- **ChatGPT:** tervezés, fejlesztés irányítása, szervervezérlés a szuperpluginon át (`fonok_send` / `fonok_poll`: közvetlen utasításküldés a főnöknek és eredménylekérdezés).
- **Főnök:** folyamatos, önálló végrehajtás, feladatkiosztás, állapotkövetés (ügygazda, ébresztés, élesítés a meglévő mechanizmusokkal).
- **Claude Code:** a fejlesztés egyik felügyelője (kódátnézés, hibakeresés, tesztelés) – NEM a rendszer nélkülözhetetlen központja; a rendszernek Claude nélkül is teljes értékűen kell működnie, ha elérhető, kihasználjuk az erősségeit.
- **Codex / DeepSeek / CodeWhale / OpenRouter / helyi modell:** párhuzamos fejlesztés és (olcsó, független) ellenőrzés a kapacitásgazda szerepkör-táblája szerint.
- **Az ellenőr feladatonként választható** (kapacitásgazda szerepkör-tábla): gépi/reprodukálható tesztek először, olcsó független modell előszűrőként, szükség esetén más gyártójú erős ellenőr; **Claude Code nem kötelező állomás** és nem kizárólagos ellenőr (a Claude-kapacitást nem pazaroljuk rutinellenőrzésre). Az olcsó ellenőr (pl. DeepSeek) önmagában NEM elég élesítéshez: a benchmark szerint valódi hibákat is átengedett → mellé reprodukálható teszt és bizonyíték kell.
- A Főnök és a végrehajtók kódváltozása: teszt + független átnézés (más gyártó) + ellenőrzött élesítés; HIBA-sor (6. szakasz) megállítja (a főnök javítja, új átnézés). Claude Code és toti közvetlen kéréseinél a 10a. szerint csak a kritikus változás vár két átnézőre.

### Szereposztás (toti + ChatGPT, 2026-12-02)
A meglévő munkamegosztás marad, mert a mérések szerint gazdaságos: **ChatGPT** (cset + plugin) irányít, koordinál, átnéz, tervez – a csetet
maximálisan kihasználjuk, mert nem fogyasztja a Codex-keretet (27 pluginhívás után 97% maradt); **Claude Code** az összetett fejlesztéseket
viszi; **DeepSeek** (or-olcso/codewhale) a rutinmunkát és a független ellenőrzéseket; **Codex** tartalék, csak indokolt esetben
(működési szabály: a heti keret legfeljebb 20%-a szerveres feladatra). Kritikus változáshoz továbbra is két, eltérő gyártójú átnéző kell.
Az OpenAI API kerete 0 USD (később 5 USD/hó teszt, külön jóváhagyással).

## Üzletszerzés (kiemelt cél: első fizetett megbízás – toti, 2026-11-26)
`scripts/uzletszerzes.py` – a lehetőségek nyilvántartása (hash-láncolt eseménynapló, `~/.local/state/project-s/uzletszerzes/`):
talalt → ertekelt → ajanlat_kesz (toti jóváhagyására vár) → bekuldve → elnyert → teljesites → atadva → kifizetve (+ elvetve / elveszett /
visszalepett). A beadás, az elnyerés és a kifizetés tényét toti rögzíti; a kifizetéshez összeg és igazolás kell. A napi számok
(`napi`) a reggeli jelentésben és a Control Center áttekintésén látszanak; a stratégia: `ugyek/platform-strategia/`.

**Napi lehetőségfigyelő** (2027-01-01): `scripts/lehetoseg_figyelo.py`, időzítő `lehetoseg-figyelo.timer` (05:12 és 15:12 UTC). Belépés nélkül olvasható források: Freelancer.com API
(hozzánk illő témák, legfeljebb 35 ajánlat; magyar/ukrán munkánál 60), Devpost (legalább 3000 USD díj), DrivenData (nyitott díjas versenyek), Telegram @grantsua. Az új tételek a reggeli lap „💼 Új munkák és
versenyek” részében; két napja néma forrást és álló figyelőt külön kimond. Nem pályázik, nem értesít; 403-at adó oldalt nem kerül meg. Állapot: `~/.local/state/project-s/lehetoseg-figyelo/`. Teszt: `scripts/test_lehetoseg_figyelo.py`.

### Bevételi irány és eszközök (2026-12-01/02)
- Arány: 60% Fiverr/közvetlen · 25% Upwork-előkészítés · 15% bounty (`ugyek/platform-strategia/eredmenyek/lehetoseg-terkep-20261201.md`).
- **Fiverr** (fiók: totivisk): gig A „build ai agents that automate tasks with verifiable results” ($50/$150/$350), gig B árfigyelés
  („verified delivery” leírás, 12-02), gig C web scraping. Anyagok: `ugyek/fiverr-szallitasra-kesz/`. Gig-módosítás után 72 óra csend.
- **Ügyfélszállítási kapu:** `kozos/client-delivery-template/` + `check.py` (v3): elfogadási kritériumok gépi ellenőrzése, bizonyíték
  SHA-256-tal, független, eltérő gyártójú átnézés a psx-nyugtából azonosítva, ZIP + `--verify-zip`. Referencia: `ugyek/demo-price-monitor-001/`.
- **Odd Tomorrow** YouTube-csatorna (@oddtomorrowlab): valódi Projekt-S események Shortsban; gyártás `ugyek/video-csatorna/munka/0N/`
  (edge-tts, HTML/CSS-jelenetek CDP-renderrel, ASS-felirat, villanásmérés), statisztika `eredmenyek/statisztika.jsonl`.
- **PhoneBench** (`ugyek/telefon-benchmark/`): valódi telefonos feladatok, ADB-ből mért igazsággal; v0 9/10; v1 kétügynökös (Claude + ChatGPT).
- **Dark Factory Hackathon gyár** (2026-12-14…21, `~/work/dark-factory/`, ügy `lehetoseg-vadasz`): BAND Desktop-szoba 6 kódoló seattel
  (lead+builder Claude Sonnet, spec-ellenőr OpenCode+GLM-5.3, ops-ellenőr Claude Opus, tartalékok: Codex és OpenCode+MiniMax-M3), általános
  mandátumok a Projekt-S elveivel (két független, eltérő gyártójú ellenőr ugyanarra a SHA-ra, determinisztikus kapu, stagnálás-alapú megállás,
  a lead figyel és tartalékra ad át). BAND CLI/démon: `band` (`jam.service`), seat-indító: `factory/bin/claude-seat`, `opencode-seat`;
  szervezői harness: `starfield-buildathon-2026/.venv/bin/python -m harness`. A beadott futásba külső irányító (Főnök, ChatGPT, Claude Code) nem szólhat bele.
- **Metaculus-botok** (`~/work/metaculus-bot-tpl/`): félóránként, külön OpenRouter-kulccsal; napi összesítő a `metaculus-bot` ügyben,
  riasztás az ügygazdának (`kulso_figyelok`), heti modell-hozzájárulás elemzés.
  **12-14 óta (S-CHAOS motor v1):** élesben a többmodelles bot küld be mindkét tornára (MiniBench `e-minibench` :07/:37, FutureEval
  főverseny `e-fotorna` :22/:52; 6 olcsó gyártó + GLM-kritikus), az alapbot árnyékban (`alap-arnyek`, napló `naplo/alap-*.jsonl`).
  Árnyék-változatok ugyanarra a kutatásra (`valtozatok.py`): **C** = rögzített tartós instabilitási prior (toti hipotézise, verziózott
  tábla, utólag nem hangolható), **D** = szerepek (alapráta/hírek/ördögügyvéd). Kemény keret: `koltsegor.py` (együttes kulcs napi 1/össz 10,
  árnyék napi 0,5/össz 4 USD). Egy kérdés kézzel: `./futtat.sh e-egy --url <kérdés> [--bekuld]`. Kiértékelés A/B/C/D: `./futtat.sh kiertekel`.

