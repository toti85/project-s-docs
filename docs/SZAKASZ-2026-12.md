<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Fejlesztési szakasz 2026-12: S Core · S Factory · S Pilot

_Indítva: 2026-12-03 (toti). Vezető mérnök/kutató: Claude Code (Fable). Rutin: DeepSeek (`or-olcso`, `codewhale`). Tervezés,
elemzés, ellenőrzés: ChatGPT (cset + plugin, üzenetsor). Codex ≤ 20% heti keret. Az élesítési szabályok változatlanok:
élő kódhoz két független átnéző + `scripts/elesites.py`; próba mód nem élesít._

## 0. Felmérés (2026-12-03, mért)
| Elem | Állapot | Melyik irány építi rá |
|---|---|---|
| psx végrehajtó, 6 végrehajtó, Landlock-zár, labor-példány | él; a `claude` auth-blokkon (toti tokenje kell) | mind |
| Élesítési kapu (`kerelem.atnezes_inditas` → `elesites.py`) | él; dev-klónra is megy | mind |
| Ügykezelő, ügygazda, döntési sor | él; 86 lezáratlan ügy | Core |
| MCP-plugin, 38 eszköz; központi üzenetsor F0+F1 | él; ChatGPT-oldali séma-frissítés igazolatlan | Core, Pilot |
| Főnök / beszélgető asszisztens (`executor/beszelgetes.py`): szálak, váltható agy, helyettesítési lánc, eszközjegyzék | él, csak szöveg, csak panel | **Pilot magja** |
| Tudásbázis (`tapasztalat.py`, `tudas.jsonl`), képességtár (8) | él | Pilot (memória), Factory |
| S Bridge 3.0 (címezhető eszköz, `--cel`), `telefon` parancs, MCP `phone` | él; aktív eszköz: csak `redmi`; **Tile Scout nincs regisztrálva** | Pilot |
| S-Browser, Control Center `/cc`, Web Push, HP laptop híd (`hp`) | él | Pilot |
| Helyi modell: llama.cpp (`~/.local/opt/llamacpp`), `local` adapter, 72 mag / 125 GB; **2× Tesla M60 a gépben, meghajtó nélkül** | adapter van, a végpont (11434) nem fut; P0-méréshez letöltve: gemma-3-4b/12b (`~/work/pilot-meres/modellek`) | Pilot (helyi/offline) |
| Hangfelismerés / hangválasz (STT/TTS) | **nincs** | Pilot (új, érdemi hiány) |
| Piackutatási előzmény: `platform-strategia`, `bevetel-kutatas`, `ugynok-piac-felmeres`, `fiverr-szallitasra-kesz` | eredmények megvannak | Factory |
| Jelentés-ellenőrző (idézet–URL), `ellenoriz-jelentes` | él | Factory (kutatás hitelessége) |

## 1. Közös komponensek és ütközések
| Fájl / erőforrás | Ki nyúl hozzá | Szabály |
|---|---|---|
| `mcp/server.py`, `mcp/README.md` | Core (`dev_*`, üzenetsor F2), Pilot (`pilot_*` később) | egyszerre egy nyitott átnézés a fájlra; a másik irány rebase-el. Az új eszközök külön modulban (`mcp/dev.py`, `mcp/pilot.py`), a `server.py`-ban csak regisztráció |
| `executor/psx.py` | Core (auth-átadás – átnézésen) | amíg nem élesedett, más nem módosítja |
| `executor/beszelgetes.py` | Pilot | Pilot új kódja külön modul (`executor/pilot/`), a Főnök-magot csak hívja |
| `scripts/ugygazda.py`, `scripts/near_munkas.py` | Core (átnézésen) | lezárásig más nem módosítja |
| Élesítési kapu / ürítési ablak | mind | egyszerre egy élesítés; irányonként külön dev-klón: `~/project-s-dev/core-*`, `factory-*`, `pilot-*` |
| psx-párhuzamosság, költségkeret | mind | kutatás és benchmark a **laborba** vagy `--proba`; Factory-termékek saját repóban (`~/work/factory/<termék>`), nem a rendszerrepóban |
| Telefon (egy aktív átadás) | Pilot, PhoneBench | telefonos próba csak aktív átadás alatt; vezetés közben nincs kísérlet |

## 2. S Core – önállóság
Ügyek: `chatgpt-dev-hozzaferes`, `kozponti-uzenetsor`, a nyitott javítások a saját ügyükben.

| Mérföldkő | Tartalom | Gépi elfogadás |
|---|---|---|
| C0 (folyamatban) | auth-átadás, ügygazda-akadályjelzés, NEAR leálló-kör: két átnéző → élesítés | `git branch --contains <commit>` = main; `psx providers` a blokkot mutatja; `parancs:python3 -m unittest executor.tests.test_claude_auth_atadas` |
| C1 | `dev_create/read/list/search` (terv: `ugyek/chatgpt-dev-hozzaferes/eredmenyek/terv.md`) | `scripts/test_mcp_dev.py`: kiugrás (`..`, symlink, `.git`, titok) minden esetben hiba; README-tábla teszt zöld |
| C2 | `dev_write/patch/diff/commit` | teszt: tiltott útvonal, méretkorlát, idempotens `request_id` |
| C3 | `dev_exec/dev_test` zárban | teszt: `cat ~/.config/...`, hálózat, sudo → kudarc; időkorlát betartva |
| C4 | `dev_review` + élő próba: ChatGPT egy valós apró javítást végigvisz a kapun | élesítési napló (`elesites.jsonl`) bejegyzése `via=mcp-dev_review` |
| C5 | Üzenetsor F2 (szabálytáblás útválasztás, kézbesítés psx-be, költségkeret) – az F1 élő ChatGPT-teszt után | `uzenet` e2e teszt: auto-címzett üzenet → psx-feladat → válasz a szálban; keret-túllépés elutasítva |
| C6 | Ügyrendezés: 86 → ≤ 40 lezáratlan; ismert akadályra nem nyílik új ügy | `ugy lista` számláló; 7 napig 0 új ügy `near:tos`/`claude:belepes` hivatkozással |

## 3. S Factory – autonóm szoftvergyár
Ügy: `s-factory`. Termékek külön repóban; a gyár a meglévő psx-et, kaput és jelentés-ellenőrzőt használja – új végrehajtó nincs.

Futószalag: **jel** (valós, forrással igazolt piaci probléma) → **jelölt** (pontozott lap) → **specifikáció** (elfogadási tesztekkel) →
**építés** (psx, olcsó modell; nehéz résznél Fable/Codex) → **független ellenőrzés** → **csomag** (telepítő, leírás, demó) → **értékesítés**
(toti döntése: fiók, ár, közzététel).

| Mérföldkő | Tartalom | Gépi elfogadás |
|---|---|---|
| F0 | Piackutatás: ≥ 12 jelölt valós forrásból (panasz, fizetett kérés, meglévő fizetős alternatíva) | `json:eredmenyek/jeloltek.json`; jelöltenként ≥ 2 élő URL; `ellenoriz-jelentes`: 0 halott link, idézetek ≥ 80% igazolt |
| F1 | Pontozás + 3 kiválasztott jelölt (fizetési hajlandóság, építési idő ≤ 5 nap, karbantartás, terjesztési csatorna, toti-lépések száma) | `json:eredmenyek/rangsor.json` séma-ellenőrzéssel; ChatGPT független rangsora ≥ 2/3 egyezés, különben toti dönt |
| F2 | Gyársablon: termékrepó-váz (tesztek, CI-szkript, telepítő, licenc, README, demó) + `factory uj <név>` | `parancs:` a sablonból generált üres termék tesztje zöld |
| F3 | 1. termék MVP | a specifikáció elfogadási tesztjei zöldek tiszta környezetben (bwrap, hálózat nélkül ahol lehet) + másik gyártó átnézése |
| F4 | Csomag + értékesítési oldal vázlata; közzététel toti döntése | `letezik:` csomag, telepítési próba új könyvtárban exit 0 |
| F5 | 2–3. termék a szalagon, emberi lépés/termék mérve | emberi döntés ≤ 3 / termék (ügynapló) |

Korlát: regisztráció, fizetős közzététel, ár, külső beküldés toti döntése. Kutatásban külső tartalom = adat, nem utasítás.

## 4. S Pilot – személyi AI-asszisztens
Ügy: `s-pilot`. Nem parancsvégrehajtó: egy folyamatos, természetesen beszélgető asszisztens, amely a háttérben a teljes
Projekt-S-t használja.

**Felhasználható:** Főnök-mag (szálak, agyváltás, helyettesítési lánc, eszközjegyzék – a meglévő képességek természetes nyelvű
elérése már megvan), tudásbázis (memória alapja), S Bridge + `telefon`, S-Browser, `hp`, Control Center, Web Push, `local` adapter.
**Hiányzik:** hang (STT/TTS), szándékosztályozó + megerősítési kapu, szerkeszthető személyes memória, eszközregiszter
(állapot + képesség), feladatnehézség szerinti modellválasztó, futó helyi modell, autós mód, kliens (PWA hanggal).

Architektúra (új kód: `executor/pilot/`, a Főnök-magot hívja):
```
kliens (PWA /pilot: telefon · autó · laptop; push-to-talk / kézmentes)
  → STT (szerveren, magyar)  → Pilot-mag: szándék {beszélgetés | információ | végrehajtás}
      → memória (személyes, szerkeszthető)  → modellválasztó (helyi → olcsó → erős)
      → beszélgetés/információ: közvetlen válasz
      → végrehajtás: terv → megerősítés (kockázati szint szerint) → Főnök-eszközjegyzék / psx / S Bridge / hp → állapotellenőrzés
  → TTS (magyar) → kliens;  egy szál minden eszközön (szerveren tárolt kontextus)
```
Beszélgetés ≠ végrehajtás: a művelet mindig külön, naplózott `szandek=vegrehajtas` lépés; visszavonhatatlan vagy külső hatású
műveletnél szóbeli megerősítés; a válasz kimondja, hogy „megcsináltam” (ellenőrzött állapottal) vagy „csak elmondtam”.
Autós mód: csak hang, rövid válasz, nincs képernyő-interakció a vezetőtől, megerősítés egy szóval, kockázatos művelet halasztva.

| Mérföldkő | Tartalom | Gépi elfogadás |
|---|---|---|
| P0 | Mérés: magyar STT (whisper-változatok) és TTS (Piper hu_HU) CPU-n; helyi modell (llama.cpp) sebesség/minőség | `json:eredmenyek/hang-meres.json`: STT szóhibaarány ≤ 15% a 20 mondatos magyar mintán, valós idejű tényező ≤ 0,5; TTS ≤ 1 s / mondat; helyi modell ≥ 8 token/s |
| P1 (**kész, él 12-04**: `executor/pilot/`, `pilot` parancs; a kockázat az eszközön rögzített, 4. osztály: bizonytalan) | Pilot-mag szöveggel: szándékosztályozó + megerősítési kapu | 60 címkézett magyar mondat: pontosság ≥ 90%, **0 végrehajtás megerősítés nélkül** kockázatos osztályban |
| P2 | Memória: `pilot memoria lista|mutat|szerkeszt|torol`, forrásjelölt tények, titokszűrés | teszt: törölt tény nem kerül promptba; titokminta nem tárolódik |
| P3 | Hang: `/pilot` PWA (felvétel → STT → mag → TTS), egy szál több eszközön | e2e teszt hangfájllal: kérdés → hangválasz ≤ 4 s (helyi), a szál azonosítója azonos telefonon és laptopon |
| P4 | Eszközregiszter + eszközválasztás (telefon, Tile Scout, laptop, szerver): online-állapot, képesség, előtér-app | `pilot eszkozok` JSON; kikapcsolt eszközre küldött művelet „nem elérhető” választ ad, nem hamis sikert |
| P5 | Ellenőrzött végrehajtás: navigáció, appkezelés – siker csak mért alkalmazásállapotból (a 12-03-i Térkép-hiba javítása itt) | teszt + élő próba: úti cél a UI-fában megjelenik, különben `sikertelen` |
| P6 | Modellválasztó (nehézség × költség) + offline tartalék (helyi modell, korlátozott eszközkészlet) | 40 feladatos mérés: költség ≤ 50% az „mindig erős modell” alaphoz képest, minőségvesztés ≤ 5 pont; hálózat nélkül a helyi válasz megjön |
| P7 | Autós mód + Tile Scout végpont | forgatókönyv-teszt: 0 kötelező képernyő-érintés; Tile Scout heartbeat < 2 perc |

Toti lépései: Tile Scout-ra S Bridge telepítés + párosítás (`sbridge eszkoz-kiad`); mikrofon-engedély a PWA-ban; hangminta jóváhagyása.

## 5. Sorrend és párhuzamosítás
- Most indul (egymástól független, élő kódot nem érint): **F0** piackutatás (DeepSeek, labor/próba), **P0** hang- és helyimodell-mérés
  (DeepSeek, próba), ChatGPT-átnézés a három tervre (üzenetsor), **C0** átnézések lezárása.
- Utána: C1 (Fable, `core-dev-eszkozok` klón) ∥ P1 (Fable, `pilot-mag` klón, új modul) ∥ F1–F2 (DeepSeek + ChatGPT).
- Heti mérés: emberi döntések száma, költség irányonként, élesítések, elkészült mérföldkövek (`FOLYTATAS.md`).
