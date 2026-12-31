<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Ügykezelés – telefonról indított, tartós munka

## Folyamat (2026-11-08)
```
toti (panel: ügy → Folytatás / beszélgetés: „indítsd” / SSH: ugy inditas / ChatGPT: MCP)
  ▼
ugy inditas <ügy> "<feladat>" [--elvart …] [--ellenorzes …]     scripts/ugy.py  (~/bin/ugy)
  │  allapot.json: feladat felvéve (fut); UGY.md napló; commit+push
  │  prompt: ügy célja, következő lépés, legutóbbi eredmények, olvasható források, kötelező jelentésszerkezet
  ▼
psx feladat (executor/psx.py) – lépés: munka [+ ellenor: másik gyártó modellje]
  │  végrehajtó: or-olcso | claude | codex | codewhale | sajat | or-free (copilot pihen); zár, keret, folytathatóság
  ▼
elfogadási kapu (letezik, tartalmaz…, idezetek, nem-tartalmaz CÁFOLT) → hook: ugy _psx_szinkron
  │  eredmenyek/<id>.md, allapot.json (vegrehajtva → elfogadva | elfogadasra_var | hianyos), UGY.md; commit+push
  ▼
toti: ugy elfogad | elutasit  (vagy panel)          ugy allapot <ügy> – rövid beszámoló
```
A munkamenet a feladat alatt bezárható; az állapot a szerveren és a GitHubon marad. Részletek: `docs/RENDSZER.md`,
`docs/VEGREHAJTO.md`. (A 2026-11-04 előtti feladatok még a régi `ps-job-<id>` / `mcp/jobs.py` úton futottak.)

## Ügy szerkezete
```
ugyek/<azonosito>/
  allapot.json   gépi állapot (forrás): id, nev, cel, allapot, kovetkezo_lepes,
                 utolso_osszefoglalo, feladatok[{job_id, feladat, allapot, kezdes, vege,
                 osszefoglalo, eredmeny}], frissitve
  UGY.md         ügyirat: generált fejléc (<!-- ALLAPOT:... -->), Anyagok, Napló (utolsó szakasz)
  eredmenyek/    <job_id>.md – mentett eredmények
  munka/         a feladatok munkamappája (pl. nyers adatok)
```
Ügyállapotok: `nyitott` · `fut` · `elfogadasra_var` (van döntésre váró feladat) · `elakadt` (a végrehajtás
sikertelen) · `lezart`.

## Végrehajtva ≠ elfogadva (2026-11-04)
A blueprint `EXECUTION_RECORDED ≠ ACCEPTED` elvének kicsi változata. Indításkor rögzítjük:
`--elvart` (mi az elvárt eredmény), `--hova` (hova kerül), `--ellenorzes` (hogyan döntjük el, hogy megfelel).
```
fut → vegrehajtva → elfogadva        minden gépi ellenőrzés teljesült, és nincs „ember” szabály
                  → elfogadasra_var  gépi ellenőrzés rendben, emberi döntés kell (szubjektív eredmény; alap)
                  → hianyos          legalább egy ellenőrzés nem teljesült
    → sikertelen                      a végrehajtó hibával / időtúllépéssel / leállítva ért véget
elfogadasra_var | hianyos → elfogadva | elutasitva     (ugy elfogad / ugy elutasit [--ki …])
```
- A végrehajtó sikeres kilépése csak `vegrehajtva`; a lezárás (`_lezaras`) **a végrehajtótól függetlenül**
  ellenőrzi a tényleges eredményt: a `--hova` fájl megléte mindig, továbbá a szabályok
  (`letezik:`, `min-meret:`, `tartalmaz:`, `json:út:kulcsok`, `parancs:` a `munka/`-ban, `ember`).
- A végrehajtó „Ügyállapot” szakasza csak javaslat (`javasolt_ugyallapot`), nem zárja le az ügyet.
- Az ellenőrzés eredménye a feladatnál (`ellenorzes_eredmeny`) és a jelentés végén is szerepel.
  Újrafuttatás: `ugy ellenoriz <ügy> [job_id]`.
- A közvetlen munkamenetes munka (`ugy rogzit`) `elfogadasra_var` állapotba kerül.
- Régi (2026-11-03-i) feladatok: `vegrehajtva` állapotra migrálva, „elfogadás nem volt rögzítve” megjegyzéssel.
- Bemutató: `ugyek/proba-elfogadas/` – 1 automatikusan elfogadott (JSON + értéktartomány), 1 hiányos → elutasított.

A feladat-prompt (`prompt_keszit`) tartalmazza az ügy célját, a rögzített következő lépést és
az utolsó 3 feladat összefoglalóját; a válasz végén kötelező szakaszok: `## Összefoglaló`,
`## Következő lépés`, `## Ügyállapot` – ezekből frissül az ügy.

## Honnan jön (project-s-unified)
A Continuous Mind `goal_queue.json` cél-sémáját és állapotlogikáját, valamint az executor
„prompt → futtatás → kimenet fájlba → ellenőrzött lezárás” mintáját vettük át, kód nélkül.
Részletek: `ugyek/project-s-ujjaepites/UGY.md`.

## Futási adatok és mentés
- Feladatok: `~/.local/state/project-s/jobs/<id>/` (meta, state, progress.log, output.log, result.json,
  on_done.log); audit: `~/.local/state/project-s/audit.log`.
- Az ügyek (eredményekkel) a git-repóban → GitHub.
- Mentés: `scripts/mentes.sh` – napi tar.gz a `~/mentes/` alá (14 napig), a
  `project-s-mentes.timer` (user) futtatja. Visszaállítás: `tar -xzf <fájl> -C ~`.
  Titkokat (`~/.config/project-s`) **nem** ment.

## Az ügy commitja nem akadhat el (2026-12-21)
Előzmény: 12-21 hajnalán egy ügy `munka/` mappájába került 286–642 MB-os archívumok és egy beágyazott git-tároló órákra megakasztottak
minden commitot (titokellenőr „NEM ELLENŐRIZHETŐ”, beragadt `index.lock`, GitHub 100 MB-os korlát), miközben az `ugy` „push ok”-t írt.
Az `ugy` minden mentése (a psx eredményhookja – `ugy _psx_szinkron` – és az `ugy rogzit` is) a `scripts/ugy_commit.py`-n megy át:
- **Szűrés az indexbe vétel előtt:** beágyazott git-tároló (bármely `.git` mappa/fájl az ügy alatt → az egész almappa), a határnál
  (alap 20 MB; `UGY_COMMIT_MAX_MB`) nagyobb fájl és a nem olvasható fájl kimarad (a már követett, megnőtt fájl régi változata marad).
  A kimaradó elemről egy sor kerül az ügyirat naplójába (`kimaradt a commitból: … (ok)`, elemenként egyszer) és a hibakimenetre.
  A `.gitignore` által kizárt elemről nincs jelzés. A fájl a lemezen marad.
- **Saját index:** a commit ideiglenes indexben épül (HEAD + a szűrt, konkrét fájllista), és commit előtt az index pillanatképe
  (blobméret, gitlink) újra ellenőrzésre kerül – a szűrés után létrejövő vagy megnövő fájl sem kerülhet be. A közös `index.lock`-ot a
  mentés idejére az `ugy` tartja; sikeres commit után a közös indexben csak a commitolt utak frissülnek (mint `git commit --only`).
  **Elbukó commit (titokellenőr, időtúllépés) után a közös index bájtra változatlan** – korábban előkészített változás nem vész el.
- **Folyamatban lévő git-művelet:** merge, rebase, cherry-pick, revert, bisect vagy feloldatlan index mellett az ügy-commit
  visszautasítva (`COMMIT HIBA: folyamatban lévő git-művelet (…)`, 3-as kód) – a HEAD, a `MERGE_HEAD` és a közös index változatlan;
  a művelet lezárása után a következő mentés pótolja.
- **Valós eredmény:** a kimenet `push ok` csak akkor, ha a commit és a feltöltés is sikerült; különben `COMMIT HIBA: …` / `PUSH HIBA: …`
  és a parancs **3-as kilépési kóddal** ér véget (az ügyállapot a lemezen ekkor is rögzült; a következő sikeres mentés pótolja –
  3-as kód után előbb `ugy allapot`, nem vak ismétlés).
- **Gazdátlan `index.lock`:** ha 10 percnél régebbi (`UGY_ZAR_PERC`) és nincs a tárolón dolgozó git-folyamat (munkamappa, parancssor
  vagy `GIT_DIR`-környezet alapján; ami nem látható, élőnek számít), a commit előtt `index.lock.gazdatlan-<idő>-<pid>` néven
  félrekerül (nem törlődik), naplózva. Átnevezés előtt a zár azonossága (eszköz, inode, mtime) újra ellenőrzött; az `ugy` mentői
  egymást fájlzárral (`.git/ugy-commit.flock`) sorosítják. Élő vagy friss zárhoz nem nyúl – ekkor a mentés hibát jelez (3).
- Tesztek: `scripts/test_ugy_commit.py` (ideiglenes tároló, a valódi titokellenőr-hookkal).
- Ismert korlát: külső (nem `ugy`) git-folyamattal szemben a zár ellenőrzése és átnevezése között marad egy nagyon rövid ablak
  (a git nem ad feltételes átnevezést); a 10 perces küszöb miatt ehhez egy 10 percnél régebbi zárat épp abban a pillanatban kellene
  egy új git-folyamatnak lecserélnie. A szűrés csak az `ugy` parancs commitjaira hat; más úton (kézi `git add -A`, mentőszkript) bekerülő nagy fájl ellen a
  `.gitignore` szabály véd. Az ügygazda (`scripts/ugygazda.py`, védett) az `ugy uj` nem nulla kódját „nem jött létre” hibának veszi –
  javaslat: `docs/javaslat-ugygazda-ugy-kilepesi-kod.md`.
