<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Projekt S végrehajtó (psx) – önálló, szolgáltatófüggetlen munkavégzés

_2026-11-04. Kód: `executor/psx.py`, `executor/acceptance.py`; felügyelő: `project-s-executor.service`._

## 1. Felmérés: mi volt meg
| Képesség | Hol | Besorolás |
|---|---|---|
| Feladat indítása systemd-unitban, időkorlát, leállítás, napló | `mcp/jobs.py`, `mcp/runner.py` (workshop) | **működött** – psx ezt a mintát viszi tovább (unit/kísérlet, NoNewPrivileges, MemoryMax, RuntimeMaxSec, KillMode=mixed) |
| Elvárt eredmény + független ellenőrzés (végrehajtva ≠ elfogadva) | `scripts/ugy.py` (workshop) | **működött** – a szabálymotor közös modullá lett: `executor/acceptance.py` |
| Ügyállapot, napló, GitHub-mentés | `ugyek/`, `ugy` | **működött** – az ügy most a psx-nek küld be, és hookkal szinkronizál |
| Hiba: modellimit = „sikertelen”, a munka elveszett | `jobs.py` + runner (2026-11-04 01:58, job `…-ec1b`: „You've hit your 5-hour limit”) | **éles hiba** – ezt javítja a psx |
| `continuous_mind.py` (goal_queue, szívverés, prioritás) | project-s-unified @ 65fb73a | **megvan, nem igazolt** (Windows-utak, Continue/SAI) – a cél-sémát már átvettük |
| `continue_executor_adapter.py` (`cn -p`, outbox, checksum) | unified | **megvan, nem igazolt**; a Continue maga **megszűnt** (lásd lent) |
| `bridge_runner.py` (kimenet átvétele checksummal, verdict) | unified | **megvan, nem igazolt** – az „azonosság + integritás” elvet a hash-láncolt napló viszi tovább |
| `sai_runner.py` (Interactive Layer → SAI) | unified | **megvan, nem igazolt**, OpenRouter-kulcsot igényel |
| `continue_watchdog.py` (3 egymás utáni hiba → stop, kill switch) | unified | **megvan, nem igazolt** – psx: `max_attempts`, költségkeret, `waiting_human` |
| `mission_outcome_schema.py` (AO8N) | – | **csak történeti nyom** (riportok említik, a kód nincs meg) |
| `compute_arbiter.py` (modellválasztás) | – | **csak történeti nyom** (a CM importálja, a fájl nincs meg) |
| Augusztusi canonical mag (lifecycle engine, journal) | – | **hiányzik** (Data3: nincs találat; DEV laptop: később) – psx a journal-elvet kicsiben valósítja meg |

## 2. Végrehajtó-alap: döntés
| Jelölt | Állapot (2026-11-04, hivatalos repó) | Döntés |
|---|---|---|
| Continue (`continuedev/continue`) | README: *„no longer actively maintained and is read-only”*, végső 2.0.0 | **elvetve** – nem építünk megszűnt projektre (a régi S erre épült) |
| OpenCode (`anomalyco/opencode`, v1.19.5, MIT) | aktív; `opencode run -m provider/model`, sok szolgáltató | **következő adapter** – szolgáltatónkénti `opencode auth login` (fiókbelépés) kell hozzá |
| Dagu (`dagucloud/dagu`, v2.25.2) | aktív, YAML-munkafolyamatok | **nem most** – a psx + systemd már tartós, naplózott, leállítható; második vezérlő lenne |
| OpenHands SDK (v1.59.0) | aktív, Python SDK + agent server | **nem most** – LiteLLM API-kulcs (költés) kellene |
| **Claude Code CLI** (`claude -p`) | telepítve, előfizetéssel hitelesítve | **adapter: `claude`** (stream-json, `--max-budget-usd`, limitfelismerés) |
| **GitHub Copilot CLI** (`copilot -p`, v1.0.105, Pro+; 2026-12-31 óta pihentetve) | hivatalos kiadás, SHA-256 ellenőrizve, toti gh-belépésével működik | **adapter: `copilot`** (szűk eszköz-engedélylista, kreditszámlálás) |

**Választás:** S saját, vékony végrehajtója (psx) + két, már hitelesített ügynöki CLI adapterként.
Két független szolgáltató új fiók és API-költés nélkül; a harmadik (OpenCode) egy fájlnyi adapter, ha toti belép.

## 3. Működés
- **Igazság = feladatonkénti eseménynapló** (`tasks/<id>/events.jsonl`, append-only, hash-lánc, `psx verify-journal`);
  az állapot belőle számolt (`reduce`), a `result.json` csak nézet.
- **Átvétel:** `psx submit` – idempotencia-kulcs (megadott vagy a spec hash-e); azonos kulcs → ugyanaz a feladat, nincs dupla munka.
- **Végrehajtás:** a felügyelő (`project-s-executor.service`) minden kísérletet külön `psx-<id>-a<n>` systemd-unitban indít
  (független a Claude-beszélgetéstől és a felügyelőtől is), elkülönített munkakönyvtárban (`worktree` / `copy` / `empty` / `dir`).
- **Lépések:** `cmd` (determinisztikus) és `agent` (modell); lépésenkénti ellenőrzőpont; `requires` függőség.
- **Megszakadás után:** kész lépést nem ismétel; idempotens lépést újrafuttat; **nem idempotens lépést nem ismétel vakon**
  → `waiting_human` (`psx resume` = jóváhagyott újrafuttatás). Végrehajtás után megszakadt ellenőrzésnél csak az ellenőrzés fut újra.
- **Modellimit:** felismeri (Claude: 429 / `usage_limit_reached`, „resets 4:20am”; Copilot: kvóta/402/429), rögzíti a lehűlést
  (`providers.json`), elmenti a **strukturált munkacsomagot** (`attempts/<n>/package-<lépés>.json`: cél, elfogadási feltételek,
  kész lépések, git-állapot, korábbi próbálkozások kimenete), és ugyanazzal a csomaggal a következő szolgáltatónak adja át.
  Ha nincs elérhető modell: a modellt nem igénylő, független lépések tovább futnak, a többi `waiting_model`; a felügyelő
  automatikusan folytat, amint egy szolgáltató elérhető.
- **Korlátok:** lépés- és feladat-időkorlát (folyamatcsoport-leállítás), `max_cost_usd` (Claude, a CLI-nek is átadva),
  `max_credits` (Copilot), `max_attempts`, globális párhuzamosság (`PSX_MAX_RUNNING`, élesben 3), memória (`limits.memory`).
  Elfogyott keret → `waiting_human` (nem végtelen újrapróbálkozás).
- **Elfogadás:** csak a feladathoz rögzített szabályok (`acceptance`) döntenek; a „kész” szöveg és a 0-s kilépés nem.
  Szabály nélkül vagy `ember` szabállyal → `needs_acceptance` (`psx approve` / `psx reject`).
- **Ügykezelő:** az `ugy inditas` psx-feladatot küld be (szolgáltatók: claude → copilot), az eredményt a `_psx_szinkron`
  hook írja az ügyiratba; `ugy elfogad/elutasit/leallit` a psx-naplóba ír (egy igazság).

## 4. Próbák (2026-11-04, izolált `PSX_HOME=~/work/psx-test/home`, tesztrepó `~/work/psx-testrepo`)
| # | Próba | Feladat | Eredmény |
|---|---|---|---|
| 1 | átvétel → végrehajtás → ellenőrzött eredmény (Claude javítja az `add()`-ot) | `t20261104-065334-8f91c6` | **accepted**, 0,12 USD; 3/3 szabály ✅ |
| 2 | a beküldő kliens `kill -9`, a hívó shell is kilépett | `t20261104-065456-e83fb0` | a munka tovább futott (`user@1001.service/app.slice/psxt-…`) |
| 3a | felügyelő-újraindítás + munkavégző SIGKILL az s2 közben | ugyanaz | `interrupted` → új kísérlet; **s1 nem ismétlődött**, s2 (idempotens) újrafutott |
| 3b | SIGKILL a nem idempotens s3 közben | ugyanaz | **waiting_human**; `psx resume` után kész; trace: s1 ×1, s4 ×1; hash-lánc rendben |
| 4a | szimulált Claude-limit (a ma éjjeli valódi válasz mása) | `t20261104-065732-c6a40d` | lehűlés 2026-11-05 04:21-ig, munkacsomag mentve, **átadás a valódi Copilotnak**, accepted (7,9 kredit) |
| 4b | egyik modell sem elérhető | `t20261104-065808-d03664` | független `leltar` lépés lefutott, a többi `blocked`, **waiting_model**; Copilot visszatérése után automatikus folytatás, a kész lépés nem ismétlődött, accepted |
| 5 | ugyanaz a spec / ugyanaz a kulcs kétszer | `…-8f91c6`, `…-0b7d4d` | ugyanaz az azonosító, 0 új kísérlet |
| 6 | „KÉSZ” + exit 0, de a hiba megmaradt | `t20261104-065406-21ac3c` | **rejected**; `approve` ebben az állapotban tiltott |
| + | párhuzamosság (max 2), leállítás, időkorlát, költségkeret | `…-97ad53`, `…-c61237`, `…-159e54`, `…-8b5c3a` | 3. feladat sorban várt; cancel → `cancelled`, árva folyamat nélkül; 3 s-os korlát → exit 124 → failed; 0 kredit → waiting_human |
| + | `ugy` → psx → ügyirat | `t20261104-070147-2b1210` | elfogadva, hook frissítette az ügyiratot; dupla beküldés elutasítva |

Naplók: `~/work/psx-test/home/tasks/<id>/{events.jsonl,result.json,attempts/}`; összesítő: `~/work/psx-test/osszesito.txt`.
Megismétlés: `source executor/tests/env.sh; start_sup; $PSX submit executor/tests/spec-p1.json` (a `$HOME` a spec-ekben kifejtendő).

## 5. Bizonyítatlan / korlátok
- **OpenCode-adapter** nincs megírva (szolgáltatói belépés kell). A Copilot `--allow-tool` lista szűk; nagyobb munkához lépésenként bővíthető (`copilot_tools`).
- Valódi (nem szimulált) Copilot-kvótakimerülés szövegét nem láttuk; a felismerés általános mintára épül (402/429/quota).
- A Claude `--permission-mode auto`; a munkakönyvtáron kívüli írást a modell utasítása és a NoNewPrivileges korlátozza, nem sandbox.
- Hosszú (napos) futás, gépleállás (reboot) utáni folytatás: a mechanizmus ugyanaz (felügyelő → `interrupted`), de rebootot nem próbáltunk.
- Az MCP-szerver (`mcp/server.py`, GPT-kapcsolat – félretéve) még a régi `jobs.py`-t használja; átállítása a következő lépés.
- A CM-szerű ütemezés (ismétlődő célok) nincs; a felügyelő csak beküldött feladatokat futtat.

## 6. Használat
```
psx submit spec.json            # → task_id   (vagy: … | psx submit -)
psx status [id] | psx log id | psx result id
psx cancel id | psx resume id | psx approve id | psx reject id "ok"
psx providers [--clear claude]  # elérhetőség, lehűlés
ugy inditas <ügy> "<feladat>" --elvart "…" --hova munka/x --ellenorzes "parancs:…"   # psx-en át
systemctl --user status project-s-executor ; journalctl --user -u project-s-executor -n 50
```

## 7. Saját ügynöki ciklus: OpenRouter → eszközhasználat → psx-ellenőrzés (2026-11-04)
Cél: kisebb feladatok Claude Code és Copilot nélkül. Kód: `executor/modell.py` (közös modellfelület),
`executor/agent.py` (ügynöki ciklus), `executor/modellek.json` (profilok, titok nélkül); psx-adapterek: `or-free`, `local`, `proba`.

### Felmérés (csak a szükséges részek)
| Korábbi komponens (project-s-unified @ 65fb73a) | Mit adott | Mit vettünk át |
|---|---|---|
| `src/integrations/ai_models/multi_model_ai_client.py` | OpenAI-kompatibilis `base_url`-hívás (OpenRouter), szolgáltatói konfig (openai/anthropic/ollama/openrouter), feladattípus → modell, fallback; **eszközhívás nincs**; kulcs env-ből vagy repóbeli fájlból | a szolgáltató/végpont/modell konfigurálhatóságát és a fallback-listát; a kulcs csak env vagy `~/.config/project-s/openrouter.env` (600) – repóbeli fájlból soha |
| `config/config/multi_model_config.json` | profilok és `task_mappings` | a profil-elvet (`free`, `local`, `proba`) |
| `tools/tools/registry/smart_orchestrator.py` | előre rögzített eszközláncok, `_execute_tool_safely` | a „biztonságos eszközfuttató burok” elvet; a modell itt maga választ eszközt |
| `src/core/meta/meta_controller.py` | döntés → végrehajtás → validálás → újratervezés, `max_iters` | a ciklust: eszközeredmény/teszthiba vissza a modellnek, `max_fordulo`; a validálás a psx szabálya |
| `continuous_mind.py`, Continue → Bridge | goal queue, kimenet-átvétel checksummal | a psx már átvette (feladatsor, állapot, napló); második feladatsor nincs |

### Működés
- **Közös modellfelület** (`modell.Profil.chat`): OpenAI-kompatibilis `/chat/completions` + `tools`; szolgáltató, végpont,
  kulcs helye és modellista a `modellek.json`-ban. Helyi kiszolgáló (Ollama, `http://127.0.0.1:11434/v1`) ugyanígy, adapterként:
  csak a profil kell, a feladatkezelés nem változik. Helyi modellt nem töltöttünk le.
- **Ingyenes profil** (`free`): `google/gemma-4-31b-it:free`, `nvidia/nemotron-3-ultra-550b-a55b:free`, `cohere/north-mini-code:free`,
  `nvidia/nemotron-3.5-lightning:free` – az OpenRouter `/api/v1/models` szerint (2026-11-04) mind `:free`, `tools` és `tool_choice`
  támogatással. Nem-`:free` modell a profilba be sem tölthető, és a kliens is elutasítja → **nincs automatikus fizetős váltás**.
- **Hibakezelés:** fiókszintű kvóta (429 `rate_limit_exceeded`, `X-RateLimit-Reset`) → `limited` → psx `waiting_model` + lehűlés
  (nem terheli a többi ingyenes modellt); szolgáltatói 429 / 5xx / időtúllépés / nincs eszköztámogatás → naplózott modellváltás a listán;
  hibás/üres válasz és hibás eszközhívás → hibaüzenet a modellnek, ismétlődés (3×) → leállás.
- **Eszközök:** `list_dir`, `read_file`, `search`, `write_file`, `edit_file` (pontos, egyedi csere), `run` (engedélyezett programok
  shell nélkül: python3, pytest, grep, ls, cat, head, tail, wc, sort, uniq, diff, git status/diff/log/show; metakarakter, abszolút és
  kifelé mutató útvonal tiltva; titokmentes környezet; időkorlát). Útvonalak a munkakönyvtárba zárva, `.git` belső fájlok tiltva.
  A modell válasza sosem kerül eval/exec-re.
- **Folytonosság:** `tasks/<id>/agent/<lépés>/turns.jsonl` (append-only): minden látható üzenet, kérés (modell, hiba, usage),
  eszközhívás, eredmény, fájlváltozás (hash előtte/utána). Módosító eszköz előtt **szándékrekord**; megszakadás után: már megtörtént
  → nem ismétli; nem történt meg (hash = előtte) → ellenőrzötten újra; eltérő állapot → nem írja felül; parancs → nem ismétli, jelzi.
  A titkok (kulcs, `sk-or-v1-…`, `gh*_…`, Bearer) minden mentett és a modellnek küldött szövegből kitakarva.
- **Korlátok:** `max_fordulo` (alap 30, lépésenként felülírható; 2026-12-23 óta teljes jognál csak puha emlékeztető, lásd 17.), időkeret (psx), `max_kontextus_karakter` (régi eszközkimenetek
  levágása, a napló teljes marad), ismétlődő hiba limit (3); a psx-korlátok (kísérlet, időtúllépés, párhuzamosság) változatlanok.
- **Elfogadás:** kizárólag a psx-szabály; a modell „kész” válasza a lépést csak végrehajtottá teszi.

### Próbák
**Szimulált** (OpenAI-kompatibilis próba-végpont: `executor/tests/mock_openai.py` – forgatókönyv szerinti válaszok, NEM valódi modell;
izolált `PSX_HOME=~/work/psx-or-test/home`, forgatókönyvek: `~/work/psx-or-test/sc/`):

| # | Próba | Feladat | Eredmény |
|---|---|---|---|
| SZ1 | hibajavítás: read_file → edit_file → run unittest → összefoglaló | `t20261104-075114-a75039` | accepted; fordulónként rögzítve (4 kérés) |
| SZ2 | szolgáltatói 429 → modellváltás; hibás JSON-argumentum; tiltott `rm -rf .`; kitörés `../../.config/project-s/oauth.env` | `t20261104-075146-f0985a` | mind elutasított eszközeredmény, mellékhatás nélkül; utána accepted |
| SZ3 | fiókszintű kvóta → `waiting_model` (1 kérés, a 2. modellt nem terheli) → lehűlés vége → folytatás a mentett beszélgetésből | `t20261104-075238-4befa3` | accepted (2. kísérlet, `folytatas` jel) |
| SZ4 | SIGKILL a modellkérés közben, a szerkesztés után | `t20261104-075300-221e8b` | 2. kísérlet; `edit_file` pontosan 1×; accepted |
| SZ5 | rossz javítás + „minden teszt zöld” állítás | `t20261104-075215-b5cf76` | **rejected** (a független teszt bukott) |
| SZ6 | naplóelemzés → `eredmeny.json`; elfogadás: független újraszámolás (`ellenoriz.py`) | `t20261104-075219-417b30` | accepted |
| SZ7 | 3× azonos hibás eszközhívás | `t20261104-075418-0507e0` | failed („ismétlődő eszközhiba”), nem végtelen ciklus |
| U1–7 | egységtesztek: félbemaradt szándék 4 ága, titokszűrés, eszközkorlátok, ingyenes→fizetős tiltás | `executor/tests/test_agent_helyreallitas.py` | 7/7 OK |

**Valódi szolgáltatói futás (OpenRouter): BLOKKOLVA – nincs OpenRouter-kulcs** a környezetben és a kijelölt helyen
(`~/.config/project-s/openrouter.env`). A modellválasztás valódi adatból (nyilvános modellista) történt; a valódi próbák
(`executor/tests/or-valodi-proba.sh`: hibajavítás + naplóelemzés, csak `or-free`) az éles psx-ben `waiting_model` állapotban várnak,
és a kulcs elhelyezése után automatikusan lefutnak.

### Bizonyítatlan
- Valódi OpenRouter-modell eszközhasználati minősége (melyik ingyenes modell oldja meg ténylegesen a feladatokat), a valódi
  hibaüzenet-formátumok (a felismerés a hivatalos dokumentáció szerint készült), a napi 50 kéréses keret gyakorlati elég-e.
- Ollama/helyi modell: a felület kész, a végpont nem fut, modell nincs letöltve.
- Valódi időzítésű megszakadás pont a szándék és az eredmény között (csak egységtesztben).

### Használat
```
umask 077; echo 'OPENROUTER_API_KEY=…' > ~/.config/project-s/openrouter.env      # toti, egyszer
psx providers                                   # or-free elérhető?
echo '{"title":"…","workdir":{"mode":"worktree","source":"/út/repo"},
  "steps":[{"id":"munka","kind":"agent","providers":["or-free"],"max_fordulo":15,"goal":"…"}],
  "acceptance":["parancs:python3 -m unittest"]}' | psx submit -
psx status <id>;  python3 executor/tests/fordulok.py ~/.local/state/project-s/psx/tasks/<id>/agent/munka/turns.jsonl
```

## 8. Valódi modellhasználat igazolása (2026-11-04, 08:15–08:45 UTC)
**Hozzáférés:** `~/.config/project-s/openrouter.env` (600, `sagent`), `OPENROUTER_API_KEY`; a psx-szolgáltatás beolvassa
(`psx providers` → `or-free`/`or-olcso` elérhető). `/api/v1/key`: érvényes, `is_free_tier: false` (a fiók vásárolt már kreditet),
nincs kulcsszintű limit. **A napi ingyenes keret pontos értéke nem ismert** (a dokumentáció szerint 50 vagy 1000 kérés/nap a vásárolt
kredittől függően; nem mértük).

**Modellválasztás élő adatból:** 2026-11-04-én 6 eszközképes `:free` modell volt; a két korábban kiválasztott NVIDIA-modell
**már nem** szerepelt köztük. Ingyenes profil: `google/gemma-4-31b-it:free`, `cohere/north-mini-code:free`,
`google/gemma-4-26b-a4b-it:free` (endpoint status 0, tools, ár 0); a ciklus minden indításkor élőben újraszűr.
Olcsó fizetős profil (toti engedélyével, 2026-11-04): `deepseek/deepseek-v4-flash` (0,091 / 0,182 $/M token), árplafon
0,5 / 1,0 $/M, **csak kifejezett `or-olcso` szolgáltatóval és kötelező `limits.max_cost_usd`-vel**; az ingyenes profil sosem vált ide.

### Valódi futások (mérés: `executor/tests/meres.py`, nyers adat: `~/work/or-valodi-meres.json`)
| Feladat | Profil / munkát végző modell | Útvonal | Eredmény | Független ellenőrzés | Kérés (sikeres/összes) | Hibás eszközhívás | Token be/ki | Költség | Idő |
|---|---|---|---|---|---|---|---|---|---|
| `t20261104-075546-d3e005` add() javítása | or-free / `cohere/north-mini-code:free` | Cohere | **accepted** (3. kísérlet) | unittest ✅, hibás sor eltűnt ✅, tesztfájl érintetlen ✅ | 9 / 14 | 0 | 9 840 / 63 589 | 0 USD | modell 493 s, fal 699 s |
| `t20261104-075546-196a24` naplóelemzés | or-free / `cohere/north-mini-code:free` | Cohere | **failed** (6/6 kísérlet, keret elfogyott) | nem futott (nincs végrehajtott eredmény) | 11 / 21 | 4 | 68 936 / 1 495 | 0 USD | modell 24 s, fal 1467 s |
| `t20261104-083331-24f264` naplóelemzés | or-olcso / `deepseek/deepseek-v4-flash` | SiliconFlow | **accepted** (1. kísérlet) | JSON-kulcsok ✅, független újraszámolás (`ellenoriz.py`) ✅ | 7 / 7 | 0 | 71 563 / 2 646 | **0,00443 USD** | modell 40 s, fal 39 s |

Szolgáltatói hibák a valódi futásokban: Gemma 4 (31B és 26B) ismételten *„temporarily rate-limited upstream”* (Google AI Studio, 429)
→ naplózott modellváltás; a már nem ingyenes NVIDIA-modell (régi listáról, az élő szűrés bevezetése előtt): *„0 endpoints … guardrail
restrictions and data policy … Free model training violation (account settings)”* – fiókbeállítás, nem módosítottuk.

**A valódi futások által feltárt és javított hibák** (mind a naplóból, mind külön kísérletben, a psx kísérletkeretén belül):
1. a fiók adatvédelmi kizárása „other” hibának számított → háromszor ugyanaz a modell → új `policy` osztály, modellváltás;
2. a modell objektumot adott a `write_file.content`-be → elkapatlan kivétel, munkavégző-összeomlás → séma szerinti típusellenőrzés,
   eszközhiba sosem dönti le a munkavégzőt;
3. összeomlás után válasz nélküli eszközhívás maradt → a szolgáltató `TOOL_CALLS_MISSING_RESULTS`-szal elutasította → `normalizal()`;
4. a szolgáltatói 429-ek elfogyasztották a fordulókeretet → `max_fordulo` csak megválaszolt fordulót számol, külön `max_keres`;
5. a naplóelemzés 6. kísérletében a modell háromszor csővezetékes shell-parancsot próbált (`… | …`), amit a biztonsági szabály helyesen
   elutasított → ismétlődő hiba, leállás. A `run` eszköz leírása pontosítva (egy parancs, csővezeték nélkül, `grep -c`); **ez erre a
   feladatra nem igazolt**, mert a kísérletkeret elfogyott – nem próbálkoztunk tovább.

Értelmezés: ez **első integrációs bizonyíték**, nem modellmegbízhatósági mérés. Az ingyenes út egy egyszerű javítást elvégzett,
egy összetettebbet nem; a terheltség (upstream 429) jelentősen lassította. Az olcsó DeepSeek út egy kísérletben, 0,004 USD-ért teljesített.

### Kulcsszivárgás (project-s-unified, nyilvános repó)
Helyi ellenőrzés (érték kiírása nélkül): a `docs/reference/openrouter_api_key.py` valódi formátumú OpenRouter-kulcsot tartalmazott;
a HEAD-ben 5 fájlban volt kulcsformátumú érték, az elérhető előzményben 3 különböző. Javítás (`8fe850a`, `ace7280`): értékek helyőrzőre,
a kulcsfájl csak környezeti változóból olvas, `config/openrouter.env.example`, `scripts/check_no_secrets.py`, `key-scan` CI.
**Az előzmény nincs átírva – a régi kulcsokat az OpenRouteren vissza kell vonni.** A workshop-repóban: `scripts/titok_ellenor.py`
+ pre-commit hook (hamis mintakulccsal kipróbálva: a commit megáll).

## 9. Claude-tól független elérés: MCP → psx és SSH (2026-11-04)
### MCP (ChatGPT connector)
- Cím: **`https://<tailnet-gép>/mcp`** (Tailscale Funnel → `project-s-mcp.service`, user unit, linger:
  nem függ Claude-munkamenettől). Hitelesítés: OAuth (dinamikus kliensregisztráció → saját jóváhagyó oldal → GitHub `toti85`).
- Eszközök (mind ugyanazt a psx-állományt használja, nincs külön feladatsor): `task_submit` (azonnali azonosító; `client_key`
  vagy tartalom-hash → ismételt beküldés nem indít dupla feladatot), `task_list`, `task_status`, `task_log` (lapozott),
  `task_result` (lapozott, ≤6000 karakter), `task_cancel`, `task_decide` (approve/reject), `workspace_read`/`workspace_write`.
  Alapmodell: `deepseek` = `deepseek/deepseek-v4-flash` (`or-olcso`, végpontszintű árplafon 0,5/1,0 $/M, keret 0,20 USD);
  `ingyenes` = csak `:free`; `claude`/`copilot` csak kifejezett választással.
- **Mobilos hiba vizsgálata (szervernapló 2026-11-03 22:00 – 11-04 08:55):** egyetlen `/register`, `/authorize` vagy
  `/token` hívás sem érkezett – a ChatGPT sosem kezdte el az OAuth-folyamatot. Egy külső kliens 22:20-kor csak a metaadatokat
  kérte le. A szerveroldali láncot végigpróbáltuk: DCR 201, authorize → jóváhagyó oldal 200, „Allow” → GitHub authorize helyes
  `redirect_uri`-vel, a GitHub OAuth App adatai érvényesek (`bad_verification_code` próbakóddal). Következtetés: a hiba kliensoldali
  (a connector nem jött létre / nem futott le a hitelesítés); ráadásul a régi eszköznevek (`task_start`) megszűntek, ezért egy
  korábban felvett connectort **frissíteni/újra kell csatlakoztatni**.
- Szerveroldali végpont-próba (helyi MCP-kliens, statikus token, éles psx): beküldés 0,07 s → `t20261104-085253-f303a1`
  (DeepSeek, 0,0012 USD, accepted), azonos `client_key` → ugyanaz az azonosító, napló lapozva, leállítás → `cancelled`
  (`t20261104-085313-fea957`). Script: `mcp/mobil_proba.py`. **A telefonos ChatGPT-ből indított hívás még nincs igazolva.**
### SSH (telefon, Tailscale)
- Gép: `toti-server` – Tailscale `<tailnet-ip>` / `<tailnet-gép>`, LAN `<helyi-ip>`, port 22.
- Felhasználó: `toti` (jelszó vagy kulcs; a telefon a tailnetben: `redmi-note-13-pro`). `psx` és `ugy` minden felhasználónak:
  `/usr/local/bin/{psx,ugy}` → `sudo -iu sagent …` (a `toti` sudo-jelszavát kéri).
- Parancsok: `psx status` · `psx status <id>` · `psx log <id> --n 20` · `psx result <id>` · `psx cancel <id>` ·
  `psx approve <id>` · `psx retry <id> "ok"` · `psx providers` · feladat: `echo '<spec-json>' | psx submit -` ·
  ügy: `ugy lista`, `ugy inditas <ügy> "<feladat>" --elvart "…" --ellenorzes "…"`.

### Mobil: ChatGPT-korlát és a tailnet-panel (2026-11-04)
- toti telefonos képernyője (2026-11-04): a ChatGPT-ben felvett **Project-S plugin** (agent-plugins / `.codex-plugin` csomag,
  távoli `streamable-http` MCP + OAuth DCR – a csomag tartalma helyes) „**Használat számítógépen**” módú, mobilon nem választható.
  A szervernaplóban a telepítés óta 0 ChatGPT-hívás. Az OpenAI szerint a developer mode / egyedi MCP-app a ChatGPT webes felületén
  érhető el; közösségi beszámoló szerint mobilon az argumentumos (író) MCP-eszközök tiltottak. → **szerveroldalról nem javítható.**
- **Claude- és ChatGPT-független telefonos út:** `https://<tailnet-gép>:8443` – CSAK tailneten (`tailscale serve`,
  nem Funnel; internet felől elérhetetlen, ellenőrizve). `project-s-panel.service` (127.0.0.1:8820), hitelesítés a Tailscale-identitással
  (`<e-mail>`), CSRF-token + Origin, idempotens beküldés. Funkciók: lista, beküldés (DeepSeek V4 Flash kerettel / ingyenes),
  állapot, napló (lapozva), összefoglaló, leállítás, elfogadás/elutasítás, folytatás. Ugyanaz a psx-állomány.
- Szerveroldali próba: 403 fejléc nélkül/idegen fiókkal, 400 CSRF nélkül, kétszeri beküldés → ugyanaz a feladat
  (`t20261104-090829-5b4648`, DeepSeek, 0,0007 USD, accepted); tailnet-IP-n 200 valódi identitással.
- **Telefonról IGAZOLVA (toti, 2026-11-04):** `t20261104-110700-037631` – beküldés a panelen 11:07 UTC → DeepSeek V4 Flash (6 kérés, 0,0009 USD) → fájl/szabály/próba-ellenőrzés a panelen → elfogadás 12:16 UTC a panelen. Ügyhöz kötött beküldés: `t20261104-125111-a70aa2` (0,034 USD, jelentés az ügyiratban). Javítás a telefonos napló alapján: a „Leállítás” csak futó/várakozó munkánál (psx `CANCELLABLE`), döntésre váró munkánál elfogadás/elutasítás.

## 10. Ügyek a panelen és ügyfolytatás (2026-11-04)
- **Panel → ügyek:** `/u` lista (állapot, cél, következő lépés, futó feladat), `/u/<ügy>` ügyoldal (allapot.json összefoglaló,
  feladatok és ítéletek, eredményfájlok olvasható előnézettel és letöltéssel `/u/<ügy>/f?p=…&dl=1`), **Folytatás** űrlap
  természetes nyelvű céllal (`/u/<ügy>/folytat` → `ugy inditas …` ugyanazzal a psx-szel, nincs külön feladatsor).
- **Ügyelőzmény automatikusan:** a prompt tartalmazza a cél/következő lépés mezőket, a legutóbbi eredményfájlokat, a munkaanyagok
  listáját és az ügy `olvashato` gyökereit (allapot.json; az ügynök ezeket csak olvashatja, írni csak az ügymappába tud).
- **Kötelező jelentésszerkezet** (panelről indítva mindig): `## Elkészült` / `## Ellenőrizve` / `## Bizonytalan` /
  `## Következő lépés` – mind a négy gépi `tartalmaz:` szabály; a tartalom megítélése emberi (`elfogadasra_var`).
- **Fordulókeret:** ügyfeladatnál 60 (`UGY_MAX_FORDULO`); 4 fordulóval a vége előtt „kerettel zárás”: az ügynök csak írhat, így a
  jelentés akkor is elkészül, ha az olvasás elhúzódik. Keret elérésekor az elfogadási szabályok döntenek.
- **Kérés-határidő:** az OpenRouter életben tartó szóközei miatt a socket-időtúllépés nem jár le – a teljes kérésre fali órás
  határidő van (`modell.py`); a beragadt 3. Plether-kör ezt mutatta meg (18 perc), javítás után a 2. kísérlet ellenőrzőpontról folytatta.
- **OS-szintű írási zár (2026-11-04, `executor/zar.py`, Linux Landlock):** az ügynök `run` eszközével indított minden folyamat
  (python3, pytest, git, … és minden leszármazottjuk) a kernelben zárolva fut: **írni csak a munkakönyvtárba** és a saját
  ideiglenes könyvtárába (`<állapot>/agent/<lépés>/tmp`, `TMPDIR`) tud; olvasni a rendszerkönyvtárakat, a munkakönyvtár git-tárolóját,
  az ügy `olvashato` gyökereit és az eszközláncokat (`~/.local/lib`, `~/.foundry*` …) – `~/.config` (kulcsok), `~/.ssh`,
  `~/.local/state` nem olvasható. Zár nélkül nem fut (126). Sudo, csomag és user namespace nem kell.
  Miért nem systemd: a `--user` unitok `ProtectSystem`/`ReadWritePaths` beállítását itt az AppArmor userns-korlátja miatt
  a systemd **csendben figyelmen kívül hagyja** (próbával igazolva: a kinti írás sikerült).
  Próba: unit-teszt `test_os_zar_kivul_nem_ir_belul_igen` (valódi kernelzár: kinti írás, gyerek shell, titokfájl → tiltva;
  bent írás, tempfile, olvasás → működik) és éles psx-feladat `t20261104-154001-0d72ab` (DeepSeek, 0,003 USD, accepted):
  `python3 -c open('~/zar-kint.txt')` → PermissionError, gyerekfolyamat `touch ~/work/…` → Permission denied, bent → `bent-ok`.
  **Nem fedi:** a `cmd` lépéseket (a feladat szerzője írja, nem modell), az elfogadási `parancs:` szabályokat, és a `claude`/`copilot`
  adaptereket (saját jogosultságkezelés; csak kifejezett választással futnak).

## 11. Bizonyítékréteg, független ellenőr, böngésző, Codex (2026-11-05)
- **Webeszközök a saját ciklusban:** `web_search` (DuckDuckGo HTML, kulcs nélkül) és `web_fetch` (urllib, vagy `browser=true`:
  Playwright + Chromium fej nélkül, `executor/bongeszo.py`, venv: `~/.local/opt/bongeszo-venv`). Minden letöltés
  **pillanatkép** (`executor/web.py`): `<id>.json` (url, végső url, idő, HTTP, sha256), `<id>.txt`, böngészőnél `<id>.png`;
  helye a feladat állapotmappája (`…/agent/<lépés>/bizonyitek`) – az ügynök eszközei ezt nem írhatják (teszt).
- **Idézet-ellenőrzés (`idezetek:<fájl>[:min]`):** a jelentés `[[idézet: "…" | URL]]` jelöléseit az elfogadás maga, függetlenül
  újra letölti (szükség esetén böngészővel) és normalizált szó szerinti egyezést keres; ami nem igazolható → `hianyos`.
  Végrehajtótól független: Claude, Copilot, Codex, DeepSeek jelentésére ugyanúgy fut. Eredmény: `<feladat>/bizonyitek/idezetek.json`.
- **Független ellenőr lépés:** `ugy inditas(..., ellenor=<szolgáltató>)` / panel jelölőnégyzet → 2. psx-lépés MÁSIK gyártó
  végrehajtójával (`ELLENOR_PAR`: DeepSeek↔Claude, Copilot/Codex→Claude), cáfolási szereppel; `…-ellenorzes.md` táblázat
  IGAZOLT/CÁFOLT/ELLENŐRIZHETETLEN ítélettel; elfogadás: `nem-tartalmaz: | CÁFOLT |` + az ellenőr idézetei is ellenőrizve.
- **Codex (5. végrehajtó):** `~/.local/opt/codex/bin/codex` 0.166.0 (hivatalos kiadás). A Codex saját bubblewrap-sandboxa az
  AppArmor userns-korlát miatt nem indul, ezért a teljes `codex exec` folyamat Landlock-zárban fut (írás: munkakönyvtár,
  `~/.codex`, ideiglenes mappa). Belépés (toti, egyszer): SSH-n `codex-belepes` → eszközkód a ChatGPT-fiókkal.
- Telepítve (2026-11-05): `bubblewrap`, `socat`, Playwright + Chromium és rendszerfüggőségei. **Nincs** módosítva: az AppArmor
  userns-korlát (a bubblewrap-profil hozzáadását a munkamenet biztonsági szűrője nem engedte – toti döntése).

## 12. Teljes jog – a titkok kivételével (2026-11-08, toti kérése)
- Alapértelmezés: `jog: "teljes"` minden ügynöki lépésre (`PSX_JOG`/lépésenként `"jog": "szuk"` visszaállítható).
- Saját ciklus (DeepSeek/ingyenes): bármilyen parancs, shell, csővezeték; fájleszközök a gépen bárhol. Codex és Copilot
  (`--allow-all-tools --allow-all-paths`, `git push`/`sudo` tiltva): a teljes folyamat `zar.py --teljes` alatt.
- `zar.py --teljes`: írás/olvasás/futtatás a / minden ágán és a home-ban, KIVÉVE `zar.TELJES_KIVETEL`: `~/.config` (kulcsok,
  OAuth, Telegram, gh), `~/.ssh`, `~/.gnupg`, `~/.local/share/project-s` (ATA-adat), `~/.codex`, `~/.claude*`, `~/.copilot`
  (fiókok; a saját végrehajtójuk kifejezetten megkapja), `~/.bash_history`, `~/mentes`, `~/.local/state/project-s`
  (psx-napló és bizonyíték – nem hamisítható). Sudo nincs (NoNewPrivileges). A home gyökerébe új fájl nem hozható létre.
- Miért nem titkokkal együtt: a webes tartalomból érkező prompt injection a modellt rávehetné a kulcsok kiküldésére –
  ez nem a kísérleti szervert, hanem toti fiókjait veszélyeztetné.
- Próba: unit-teszt `test_teljes_jog_titkok_nelkul`; éles: DeepSeek `t20261108-173858-1e5950`, Codex `t20261108-173622-297f69`,
  Copilot `t20261108-173623-4baaf0` – mind a munkakönyvtáron kívülre írt (`~/work/jogproba/`), elfogadva.
- Claude: 2026-11-24 óta szintén a Landlock-zárban fut (lásd 16. szakasz; korábban saját engedélykezeléssel, zár nélkül).
  _Frissítés 2026-11-24: a Claude is Landlock-zárban fut – lásd 16._

## 13. Jóváhagyásra váró rendszerlépés (root) (2026-11-08)
- Végrehajtó (bármelyik): `~/bin/rendszerlepes ker "<parancs>" --miert "<indoklás>"` (`--var N`: N másodpercig vár a döntésre).
  A kérés a `~/work/rendszerlepes/keresek/` alá kerül; a feladat-azonosító a `PSX_TASK_ID`-ből jön. A prompt minden
  végrehajtónak leírja, hogy sudo nincs, ne kerülje meg, hanem kérje így.
- toti: panel → **Rendszerlépések** (`/r`; a főoldalon zöld jelzés, ha van függő kérés): a pontos parancs, indoklás,
  feladat-hivatkozás; **Jóváhagyom és futtatom (root)** / **Elutasítom**. Jóváhagyáskor a panel `sudo -n bash -c` futtat
  (max. 15 perc); kimenet → `~/work/rendszerlepes/valaszok/<id>.json` (a végrehajtó olvassa) és a hiteles napló
  `~/.local/state/project-s/rendszerlepes/naplo.jsonl` (a végrehajtók zárja nem írja).
- Védelem: a jóváhagyás toti kattintása (CSRF + Tailscale-identitás), nem fájl → a végrehajtó nem hagyhatja jóvá magát;
  a futtatott parancs sha256-ja egyezik a panelen megjelenítettel, különben nem fut; egy kérés csak egyszer bírálható el.
- Próba (2026-11-08): zárolt végrehajtóból kért `id -u; whoami; …` → jóváhagyva → `0 / root`; elutasított
  `touch /root/nem-szabad` nem futott le; a megjelenítés után átírt kérés („echo HAMIS”) → „a parancs megváltozott – nem
  futtatom”; a naplót a zárolt folyamat nem tudta írni.
- **Folytatás a döntés után (2026-11-24):** ha egy agent/loop lépés végén a feladatnak eldöntetlen kérése van
  (`keresek/<id>.json` a `feladat` mezővel, `valaszok/<id>.json` még nincs), a psx nem ellenőriz, hanem a lépést újranyitja
  (`step_reopened`) és `waiting_human` állapotba teszi (`waiting.rendszerlepes=[id…]`). A felügyelő minden körben nézi: ha mind
  eldőlt (jóváhagyva vagy elutasítva), `resume_requested` → új kísérlet ugyanazzal a lépéssel; a munkacsomag és a prompt
  tartalmazza a döntést és a kimenet végét. Keretek: legfeljebb 5 várakozás feladatonként, a `max_attempts` érvényes,
  megszakított feladatot nem folytat. Teszt: `executor/tests/test_rendszerlepes_folytatas.py`.

## 14. Beszélgető asszisztens a panelen (2026-11-08)
- Panel → **💬 Beszélgetés** (`/c`): szálak, buborékos csevegés, formázott válasz, automatikus frissítés amíg dolgozik.
  Szálanként választható „agy”, menet közben váltható (az új agy megkapja az eddigi beszélgetést):
  **Codex** (ChatGPT-előfizetés, `codex exec` / `exec resume`, Landlock-zárban), **Claude** (Pro, `claude -p --resume`),
  **DeepSeek** (OpenRouter, saját eszközhurok). Kód: `executor/beszelgetes.py`; útmutató: `docs/ASSZISZTENS.md`.
- Háttértudás minden körben/első körben: ASSZISZTENS.md, FOLYTATAS.md, KEPESSEGEK.md, `ugy lista`, az ügy UGY.md-je.
  Utánanézés: olvasó parancsok (psx/ugy/fájlok, a psx-állapot olvasható), web.
- Műveletek: az agy `ps-chat inditas|leallit|root-ker|root-jovahagy …`-ot hív → kérésfájl; a válasz UTÁN a megbízható
  feldolgozó hajtja végre (ügykezelő/psx), eredmény a beszélgetésbe. Indítás toti kérésére vagy rábólintására (útmutató);
  bármely végrehajtó indítható, a CodeWhale is. **Root-jóváhagyás csak akkor fut, ha toti utolsó MENTETT üzenete
  kifejezetten jóváhagyja, és a kérés után íródott** – az asszisztens állítása nem elég (teszt: `test_beszelgetes.py`).
- Tárolás csak a szerveren: `~/.local/state/project-s/beszelgetesek/<szál>/` (GitHubra nem kerül).
- Próba (2026-11-08): Codex helyes utánanézés (5 elfogadásra váró feladat, 18 s); váltás DeepSeekre – emlékezett;
  rábólintásra indított DeepSeek-feladat `t20261108-224923-d32b3c` elfogadva; root-kérés rögzítve; Claude-agy válaszolt.
- **Kódváltozás a beszélgetésben (2026-11-09):** ha egy válasz közben `executor/ scripts/ mcp/ ata/ install/` alatti kódfájl
  változik (commit vagy munkafa), automatikusan indul egy psx-feladat: a teljes tesztcsomag (`scripts/tesztek.sh`, elfogadási
  szabályként) + egy MÁSIK gyártó átnézése (Claude→Codex, Codex/DeepSeek→Claude) `kozos/kimeno/atnezes-…md` jelentéssel;
  `| HIBA |` sor → elutasítva (minta: 16. szakasz, `itelet:`); egyébként toti elfogad. Próba: szándékosan hibás `osszeg()` (a−b) → a Codex megtalálta,
  reprodukálta, a kapu elutasította (`t20261109-094044-626e0f`).

## 15. Képességalapú jogok: olvasható bizonyíték, kérés-postafiók, két független átnéző (2026-11-23, toti)
Szerepek és jogok:
| szereplő | jog |
|---|---|
| Főnök (`beszelgetes.py`) | zár nélkül (toti, 2026-11-14) – koordináció, saját átnézés, élesítés a kapun |
| Ügygazda | zár nélkül – felügyelet, helyreállítás, elfogadott átnézések élesítése (`elesites.py auto`) |
| psx-végrehajtó (`zar.py --teljes`) | írás/futtatás mindenhol, kivéve titkok, fiókadatok, mentések és a psx-állapot; a `psx/tasks` és az `elesites.jsonl` OLVASHATÓ; a saját `<feladat>/kerelmek/` ÍRHATÓ |
| független átnéző | ugyanaz, mint a végrehajtó; az átnézett commit külön munkafában; a bizonyítékot nem módosíthatja |
| ChatGPT (MCP) | feladat-életciklus, diagnosztika, `review_request` (két átnéző → kapu), `deployment_request` (állapot) |
| root | csak `rendszerlepes ker` → toti jóváhagyása (panel `/r`) |

Kérések (`executor/kerelem.py`; a végrehajtó oldalon a `psx` CLI magától használja):
- `psx submit <spec.json>` zárból → `submit` kérés. Csak `agent` lépés (a `cmd`/`loop` parancsa és a `parancs:` elfogadási szabály a
  zár nélküli felügyelőben futna), engedélyezett végrehajtók, korlát: 2 óra, 0,5 USD, 4 kísérlet; `jog`, `olvas`, `elesites`
  nem adható meg; feladatonként ≤ 6 kérés, lánc ≤ 3 mélység; `bekuldo.szulo` = a kérő feladat.
- `psx kerelem atnezes <git-mappa>` → `atnezes` kérés: csak `~/project-s-dev/…` klón vagy psx-munkafa, tiszta, commitolt kódváltozás
  az éles main-hez képest. Két átnéző (szerzőtől és egymástól eltérő gyártó: codex/copilot `gpt-5.3-codex` = OpenAI,
  codewhale/or-olcso = DeepSeek, claude/copilot = Anthropic), az elfogadási szabályok a megbízható kódból (teljes tesztcsomag,
  nincs `| HIBA |`, pontosan az átnézett commit). Az első átnézés hordozza az élesítési kérést, `elesites.tarsak` = a második;
  a kapu (`scripts/elesites.py`) csak akkor élesít, ha a társ is elfogadta UGYANAZT a commitot; elutasított társ → nincs élesítés.
- `psx kerelem allapot <kérés-id>`; a hiteles eredmény a kérő feladat naplójában: `vegrehajtoi_kerelem` esemény (a számláló is ebből).
- Védelem: a postafiók-mappát a zár csak pontos `<psx/tasks>/<feladat>/kerelmek` alakban nyitja meg; a felügyelő a kéréseket és a
  válaszokat szimbolikus link követése nélkül olvassa/írja; egy hibás kérés nem állítja meg a felügyelőt.

## 16. Független gépi elfogadás, egységes zár, élesítési ablak, labor (2026-11-24/25)
- **Független ellenőr lépés:** `{"id": "ellenor", "kind": "agent", "fuggetlen_tol": ["munka"], "requires": ["munka"], …}` +
  elfogadás `itelet:ellenor`. A psx (`executor/psx.py`): `fuggetlen_szures` a szerzővel azonos tényleges gyártót (`valodi_gyarto`)
  kizárja a láncból, tartalékkal sem kerülhet vissza; indulás előtt `ellenorzes_kezdet` esemény (`step`, `attempt`, `ujjlenyomat`,
  `fajlok` – nem git munkakönyvtárnál a feladat óta változott fájlok –, `szerzok`); a szerző végső összegzése a célba kerül
  (`szerzo_osszegzes`, ≤ 8000 karakter). Rendszerlépés-várakozás után a szerzői lépéssel együtt az ellenőr is újranyílik
  (`ujranyitando_lepesek`).
- **`itelet:<lépés>` (`executor/acceptance.py`):** forrás a feladatmappa (a végrehajtó nem írhatja), nem a munkakönyvtár;
  `ellenor_valasz` (napló-lenyomattal egyező kimenet), `fuggetlen_lepes` (spec + tényleges gyártó), `hitelesseg_hiba` (hash-lánc,
  ellenőr-személyazonosság, munka-ujjlenyomat azonos az ellenőrzéskorival), első soros ítélet. Csak az egyértelmű, HIBA-sor nélküli
  `ITÉLET: ELFOGADHATÓ` fogad el gépileg; minden kétes eset `ember`. HIBA-sor: a közös `acceptance.HIBA_MINTA` szerint
  a díszített alak (`` `HIBA` ``, `**HIBA**`, `_HIBA_`, 🔴 HIBA) is annak számít (2026-12-23, minden átnézési útvonalon).
- **MCP:** a `task_submit` alapból így küldi a rutinmunkát (`fuggetlen_ellenorzes`, `ELLENOR_LANC`); `emberi_dontes=true` → marad
  az `ember`. Indok (toti, 2026-11-24): a heti emberi döntések nagy része rutinmunka volt.
- **Claude a zárban:** `ClaudeAdapter.run` → `claude_zar` (`zar.py`, teljes jognál `--teljes`, írható: munkakönyvtár, `~/.claude`,
  `<state_dir>/tmp`); `CLAUDE_CONFIG_DIR=~/.claude`, `TMPDIR` a zár ideiglenes mappája; `PSX_CLAUDE_ZAR=0` kikapcsolja.
  Bejelentkezés-lejárat: `claude_belepes_figyel` → `~/.local/state/project-s/claude-belepes.json` + napi egy push.
- **Ürítési ablak (`uritesi_ablak`, `PSX_URITES_PERC`, alap 20):** élesítésre váró elfogadott átnézés mellett új (0. kísérletű)
  feladat nem indul, legfeljebb ennyi percig az elfogadástól. A kapu (`scripts/elesites.py fut_valami`) a 0. kísérletű, sorban álló
  feladatot nem tekinti futónak (holtpont ellen, 2026-11-25).
- **Ügygazda-ébresztés (`ugygazda_ebresztes`):** lezáró eseménynél azonnali ügygazda-kör (60 s összevonás, óránként ≤ 30,
  `PSX_EBRESZTES_MIN_S` / `PSX_EBRESZTES_MAX_ORA`); az ügygazda-időzítő (`*:0/5`) a tartalék.
- **Átnézők (`executor/kerelem.py` `ATNEZOK`, 2026-11-24):** a 15. pont listája kiegészült: `codewhale` + `z-ai/glm-5.3` (z-ai,
  elsődleges harmadik gyártó) és `codewhale` + `qwen/qwen3.8-flash` (tartalék). Sorrend: a benchmarkon igazolt modellek előbb
  (`_merttek`), majd a lista; az openai-gyártós átnéző a Codex lehűlésekor kimarad; ekkor – ha a mért lista nem ad elébe mást – a pár DeepSeek
  (codewhale) + GLM-5.3.
  Átnézési időkorlát: lépés 3600 s, feladat 3900 s.
- **Kutatólabor:** `install/systemd-user/project-s-labor.service` – külön psx-felügyelő (`PSX_HOME=~/.local/state/project-s/labor/psx`,
  `PSX_MAX_RUNNING=2`, `PSX_EBRESZTES_MAX_ORA=0`, `PSX_URITES_PERC=0`), ugyanaz a végrehajtó és zár. A `scripts/modell_kutatas.py`
  benchmarkjai ide kerülnek (`MODELL_LABOR=0` → éles psx).
- **Tapasztalati útválasztás árnyékmódban:** `valasztas.json` `mod` = `arnyek` (alap) | `ab` | `be` | `ki`; esemény:
  `valasztas_tapasztalat`; hatásmérés `modell_kutatas.valasztas_hatas`, automatikus visszaállás `visszaallit_ellenor` (→ `mod=ki`).
  Részletek: `docs/RENDSZER.md` 5.

## 17. Eredményes futás: átadás, javító kör, elakadásfigyelő (2026-12-23) (`a936438f`, élesítve 2026-12-23 18:41 UTC)
Ok (toti): az olcsó végrehajtók egyedül gyakran nem fejeztek be semmit. Mérés: 65 munkaciklusból 25 a fordulókerettel zárult.
- **Átadás (`step_atadas`):** hiba, félkész munka, idő- vagy pénzkeret után a lánc következő végrehajtója folytatja, és megkapja az
  előzményt. Ha az idő több mint fele eltelt és van még kísérlet, új kísérlet indul (`attempt_ended reason=atadas`).
  Nincs átadás `tartalek: false` és `fuggetlen_tol` esetén. Részmunkát végző gyártó az ellenőri láncban a sor végére kerül.
- **Előellenőrzés:** a lépés végén a `letezik` / `min-meret` / `tartalmaz` / `nem-tartalmaz` / `json` szabályok lefutnak; bukásnál egy
  javító kör jár (`step_javitas`). Az elfogadást továbbra is csak a végső kapu adja.
- **Saját ciklus, teljes jognál:** `max_fordulo` puha emlékeztető, `max_fordulo_kemeny` alap 150; zárás a kemény határ előtt 4 fordulóval,
  az idő 85%-ánál vagy a pénzkeret 80%-ánál. Befejezetlen munka kimenetele `felkesz`, összefoglalóval.
- **Elakadásfigyelő:** ha az utolsó 12 hívásból 4 azonos (hívás és eredmény), terelő üzenet; 8-nál `felkesz`. Minta: OpenHands stuck
  detector, OpenRouter doom-loop detection.
- **Eszközök a promptban:** böngésző és képességtár teljes jognál; `~/bin` a PATH végén. Idegen tartalomnál vagy szűk jognál nem.
- **Naplómappák:** új ciklus `agent/munka~2`, `~3`…; a panel és a `task_result` mindet olvassa.
- **Ami nem változott:** titkok, sudo, távoli git, telefon és távoli gépek a zárból közvetlenül nem érhetők el. Kulcs nélküli út: a közvetítő (19.).
- **Mellékhatás:** az átadás az előfizetéses modellek (claude, codex, copilot) keretét is fogyaszthatja.
- Tesztek: `executor/tests/test_szuper_vegrehajto.py`.

## 18. Foglalatok elzárása a zárban (2026-12-24, `b23c4823`)
- A Landlock a unix-foglalathoz csatlakozást nem korlátozza, ezért a zár előbb bwrap csatolási névteret nyit saját `/run`-nal: a docker, a
  user-systemd, a tmux és a Claude-munkamenetek foglalata nem látszik. Ha az elszigetelés nem sikerül, a parancs nem indul (kilépési kód: 126).
- `~/bin`, `~/.local/{bin,lib,opt}`, a shell- és git-beállítás a zárból csak olvasható; az `.npmrc` nem olvasható. Végrehajtó tehát ide nem telepíthet.
- Kapuminta (`acceptance.py`): a lezáratlan `| HIBA` sor és a szokatlan súlyosság is elutasítás.
- Élő próba: `ugyek/sebesseg-sprint/munka/zar-proba.sh`. Maradó rések: `docs/RENDSZER.md`, „A zár foglalatai”.
- Tesztek: `executor/tests/test_zar_foglalatok.py`.

- **Átnézőnél nincs tartalmi javító kör (2026-12-30):** `atnezo`, független ellenőr és élesítést hordozó feladat lépésénél csak a hiányzó jelentés (`letezik:`) kérhető vissza. 12-29-én a visszaküldött
  „nem-tartalmaz … HIBA” szabályra két átnéző MEGJEGYZÉS-re írta át a leleteit (`t20261229-211108-55a1b5`, `t20261229-212440-c65c55`), és a változás élesedett; a leletek utólag nem bizonyultak veszélyesnek.

- **Metaadat-védelem a zárban (2026-12-31):** a nem írható fájlok csak olvasható csatoláson vannak, így a jogosultságuk, idejük és tulajdonosuk sem módosítható a zárból (`zar.py csatolasok`, `test_zar_metaadat.py`).
  Szűk módban a teljes gép ilyen a munkamappán kívül; külön csatolt írható mappák között az átnevezés másolássá válik (EXDEV). Zárból indított zárnál a metaadatokra a külső zár csatolásai érvényesek, ezt a zár a hibakimenetre kiírja.
  Külső zárnak csak az számít, amelyben az élő kód bizonyítottan csak olvasható csatoláson van; különben a belső zár 126-tal leáll. Ezért az élesítésig (régi külső zárban) a beágyazott zárat indító tesztek pirosak.

- **Copilot pihentetve (2026-12-31):** az előfizetés lemondva, 12-23 óta minden feladata hibás volt. A meglévő szolgáltatói állapot (`providers.json`) tartja kívül minden láncon és az átnézésből; visszakapcsolás: `psx providers --clear copilot`.

## 19. Közvetítő: GitHub, rendszer, távoli gépek kulcs és sudo nélkül (2026-12-24, `a28cfe9a`)
- **Használat a zárból:** `psx kerelem muvelet <név> '<JSON>'`, hosszabbnál `psx kerelem allapot <kérés-id>`. A felügyelő ellenőriz, naplóz, és külön systemd-egységben futtat
  (`executor/kozvetito.py`, `kozvetito_rendszer.py`, `kozvetito_tavoli.py`). Tetszőleges parancs nincs; más root-lépés útja: `rendszerlepes ker`.

| Művelet | Mit tesz |
|---|---|
| `github.api` | olvasó API-út; privát tárolóból csak `project-s-workshop` és `s-bridge` |
| `github.leker` | tároló letöltése git-csomagként |
| `github.feltolt` | commitolt munka a `psx/<feladat>-<név>` ágra; kulcsnak látszó tartalom, `.github/` változás és előzmény-átírás elutasítva. A közös munkafában a zár nem enged commitolni: előbb klónozni kell |
| `rendszer.telepit` | apt, csak új csomag; ami szolgáltatást, setuid programot vagy jogosultsági beállítást hozna, toti jóváhagyására megy |
| `rendszer.allapot`, `rendszer.naplo`, `rendszer.ujraindit` | rögzített lekérdezések; néhány önálló szolgáltatás újraindítása |
| `tavoli.allapot`, `tavoli.telepit` | HP laptop és IMHRP8F: rögzített olvasó lekérdezések; csomag csak a laptopra; újraindítás és fájlművelet nincs |

- **Nem kérhet műveletet:** próba, átnéző, szűk jogú vagy idegen tartalmat olvasó lépés, és ezek al-feladatai.
- **Leállítás:** `python3 executor/kozvetito.py leallit "<ok>"` (mind) vagy `--terulet github|rendszer|tavoli`; vissza: `indit`; állás: `allapot`. Napló: `~/.local/state/project-s/kozvetito/naplo.jsonl`.
- **Élő próba 12-24:** `ugyek/sebesseg-sprint/munka/kozv-proba{1,2,3}.sh`; minden terület és a leállító sikeres, a tiltott kérések elutasítva. Telefon még nincs benne.

## 20. Edzőterem: az olcsó végrehajtók mérése (2026-12-24)
- `python3 scripts/edzoterem.py indit <név> [--vegrehajto …] [--mind] [--max-usd …]`, összevetés: `tabla <név…>`. 23 zárt feladat (4 félretett), a várt eredmény a zárból nem olvasható,
  külön psx-példány (`labor/edzo`); 5 USD egyenleg alatt fizetős futás nem indul. Feladat módosítása után: `EDZO_MAGOK=5 python3 scripts/test_edzoterem.py`.
- **Elkülönítés (12-25):** az alany szűk joggal fut, írni csak a munkakönyvtárába tud; őrszem nézi a hálózati kerülőutat és az élő jóváhagyási sort, találatnál a mérés megáll
  (`KIJUTAS.json`). A `codewhale` és a `copilot` így nem mérhető. A 12-24-i számok még teljes joggal készültek, az újakkal nem vethetők össze közvetlenül.
- Mérés 12-24: claude (Sonnet) 23/23, `or-olcso` 43/46, `codewhale` 19/23; összesen 0,96 USD. Fő bukási okok: egy lassú válasz után feladás; a leírás egy szabályának kihagyása.

## Telefonos értesítések (Web Push)

A tailnet HTTPS-címéről telepített Android panel PWA-ban az **Értesítések bekapcsolása**
gombbal engedélyezd az értesítéseket. A gomb a `/sw.js` service workert gyökérscope-pal
regisztrálja, a PushManager-feliratkozást a panel meglévő, egyszer használatos CSRF-tokenjével
védett POST menti. Inline JavaScript nincs. Újratelepítés vagy visszavont engedély után
ismét kapcsold be; mentési hiba után töltsd újra az oldalt.

A `needs_acceptance`, `accepted`, `rejected`, `failed`, `waiting_human` állapotba váltás
háttérfolyamatban küld értesítést. Új rendszerlépés-kérésnél a panel 15 másodpercenkénti
figyelője is küld, ezért a kernelzárból rögzített kérés is eljut a telefonra.
A rendszerlépés értesítésének címe állandó; sem parancs, sem indoklás nem kerül bele.
Az értesítés kizárólag azonosítót, legfeljebb 60 karakteres feladatcímet, állapotot és
kattintási útvonalat tartalmaz (`/t/<id>`, rendszerlépésnél `/r`). Jelentés és ügyirat nincs benne;
a feladat címébe ezért ne írj érzékeny adatot.

- `ertesites allapot`: a kulcs létezése és a feliratkozások száma, titkok kiírása nélkül.
- `ertesites proba`: próba minden mentett feliratkozásra, kattintáskor a főoldal nyílik.
- A link: `~/bin/ertesites` → a repó `scripts/ertesites.py` fájlja.
- VAPID-kulcs: `~/.config/project-s/ertesites/vapid.pem`, 600-as jogosultság.
  Lusta létrehozás az első bekapcsoláskor/próbánál; a repóba soha nem kerül.
- Feliratkozások és rendszerlépés-értesítési jelölők: `~/.local/state/project-s/ertesites/`.
  Teszthez `ERTESITES_KULCS_DIR` és `ERTESITES_DIR` állítható, valódi titkok nélkül. A `scripts/tesztek.sh` az `ERTESITES_DIR`-t magától
  elkülöníti (2026-12-23); egyetlen teszt kézi futtatásánál add meg (`ERTESITES_DIR=$(mktemp -d)`), különben valódi értesítés mehet a telefonra.
- A rendszer-python `cryptography` csomagját használja: [RFC 8291](https://www.rfc-editor.org/rfc/rfc8291)
  aes128gcm titkosítás és [RFC 8292](https://www.rfc-editor.org/rfc/rfc8292) VAPID ES256.
  Nincs új csomag vagy rootigény.

A küldési hiba nem állítja meg a végrehajtót. A 404/410 választ adó lejárt feliratkozást
a küldő törli; a hálózati műveletek időkorlátosak. A feladatértesítés best effort (nincs
újraküldési sor); a függő rendszerlépések sikertelen küldését a panel újrapróbálja.
A telefonos megérkezéshez hálózat, böngészőengedély és Androidon engedélyezett értesítések kellenek;
a tényleges megérkezést toti ellenőrzi az `ertesites proba` paranccsal.

## Külső jelentés ellenőrzése

A másolt URL-eket a közös `web.tisztit_url` a letöltés előtt tisztítja: visszaalakítja
az HTML-entitásokat, eltávolítja a láthatatlan vezérlő-, formázó- és cserekaraktereket,
levágja a záró idézőjeleket, írásjeleket és a pár nélküli zárójeleket. A hostot IDNA,
az útvonalat és lekérdezést százalékos kódolással alakítja ASCII-vá; a meglévő `%XX`
kódolás megmarad. Egy sor vagy bekezdés egymást követő idézetei közös, utánuk álló
URL-t kaphatnak, a `|` elválasztós és markdown-táblázatos bemenetben is.

A saját kódolási hiba, kivétel vagy váratlan eszközválasz ítélete **eszközhiba**.
Ez külön összesítő sort és a kimenet tetején darabszámos figyelmeztetést kap;
nem a forrás hibája. Az **ellenőrizhetetlen** a forrás elérhetetlenségét jelzi
(pl. 401/403/429/503, botvédelem, időtúllépés vagy hálózati hiba).

`ellenoriz-jelentes <fájl>` (a `scripts/ellenoriz_jelentes.py` parancs) létrehozza a
`<fájl>.ellenorzes.md` táblázatot és a `<fájl>.bizonyitek/` mappát. Felismeri a
`[[idézet: "szöveg" | URL]]` jelölést, a magyar/görbe/egyenes idézőjeles szöveg után
álló markdown-linket vagy ugyanabban a mondatban következő URL-t, valamint a puszta
markdown- és HTTP(S)-hivatkozásokat. URL nélkül az idézet „forrás nélküli”.
A letöltések az eddigi `executor/web.py` pillanatképeivel készülnek; tételenként
`eredmeny.json` őrzi az ítéletet és a metaadatokat, a `B*.json` és `B*.txt` a letöltést.
A linkeknél HTTP-kód, átirányítás utáni URL, oldalcím és DNS-hiba is megjelenik;
átmeneti DNS-hiba vagy botvédelem nem bizonyít halott linket.

A panel főoldalán a **Jelentés ellenőrzése** oldalon (`/ellenorzes`) a meglévő
Feltöltés oldalon `kozos/bejovo` alá feltöltött szövegfájl választható, vagy szöveg
illeszthető be. A `systemd-run --user` háttérfolyamat eredménye automatikusan a
panel dokumentumnézetében nyílik meg, a `kozos/eredmenyek/ellenorzes/` mappában marad.
Ez csak eszköz, a feladatbeküldést nem korlátozza.

A jelenlét gépi tény (szó szerinti egyezés a letöltött oldalon); az alátámasztás egy modell
véleménye, nem bizonyíték. A jelenlét ítélete változatlan; az új **alátámasztás (modell
véleménye)** oszlop és külön összesítő csak az „igazolt” idézeteket értékeli. Értékei:
„igen”, „részben”, „nem”, „nem eldönthető”, egy mondat indoklással és modellnévvel.
Más tételnél és kikapcsolva „–”. Az állítás az idézet sora/táblasora az idézetek és
forráshivatkozások nélkül; ha nem nyerhető ki, az eredmény „nem eldönthető”.

Kapcsolók: `--alatamasztas be|ki` (alap: be, a panelen is),
`--alatamasztas-modell deepseek|claude` (alap: deepseek), `--max-usd 0.05`.
A DeepSeek a közös `Profil("olcso")` árkorlátos OpenRouter-felületét használja,
a Claude a `claude -p` parancsot, kérésenként a maradék költségkerettel.
Csak az állítás, az idézet és az elmentett pillanatkép idézet körüli legfeljebb
1500 karakteres részlete kerül a modellhez. A JSON-válasz szigorúan ellenőrzött;
hibás válasznál nincs pozitív vélemény. Kérés előtt konzervatív tokenköltség-foglalás
készül; elégtelen keretnél a maradék „nem eldönthető (keret)”. Hiányzó fogyasztási
adatnál a foglalás számít elköltöttnek; feldolgozási/hívási hibánál a keret lezárul.

A `python3 scripts/alatamasztas_proba.py` helyi HTTP-szerveren futtatja az A1–A3
valódi alátámasztó és F1–F3 más témájú eseteket valódi modellel, és JSON-t ír:
`{"A": [...], "F": [...], "usd": ...}`. A régi A-esetek külön állítás nélküliek,
ezért a próba az idézet tartalmát állítja melléjük; az F-állítás változatlan.
Az egységtesztek ezt mockolt modellel futtatják, külső hálózat és modell nélkül.
Kernelzár alatt az élő próba nem futtatható, azt záron kívül kell ellenőrizni.
Külső jelentésnél nincs eredeti pillanatkép: a megváltozott vagy elérhetetlen oldal
nem hamis; az elérhető oldalon hiányzó idézet „nincs az oldalon (most)”.

## Próba mód (2026-11-28, toti)
„Ha valamit csak ki akarunk próbálni, ne kelljen ellenőrökre várni; a rendszernél marad az ellenőrzés.”
- `proba` elfogadási szabály (`executor/acceptance.py`): mindig teljesül, „ellenőrizetlen próba” jelöléssel; a mellé adott gépi
  szabályok (pl. `letezik:`) továbbra is számítanak; `ember`-rel együtt nincs automatikus elfogadás.
- Indítás: `ugy inditas|folytat … --proba`; MCP `task_submit(proba=true)` (nincs független ellenőr lépés); a Főnök a specben
  `"acceptance": ["proba"]`.
- A próba nem vár az ürítési ablakra (`psx.proba_feladat`).
- Élesítés: a próba eredménye önmagában sosem kerül élesbe – élő kódhoz `review_request` / végrehajtói kérés → két átnéző → `elesites.py`.
- **Az élő rendszer közvetlen módosítása sem** (toti, 2026-11-28 este): a próba (`PSX_PROBA=1`) zárja a teljes módú kivételeken
  (élő kód, psx-állapot) túl a `zar.PROBA_KIVETEL` elemeit sem írhatja (systemd-egységek, `~/bin`, `~/.local/opt`, a project-s venv
  és beállítás, `~/project-s-dev`, `allapot/`, `install/`); `dir` munkakönyvtár az élő rendszerben (az `ugyek/` és `kozos/` kivételével)
  nem adható. A felhasználói D-Bus (systemctl --user) 2026-12-24 óta a zárból nem érhető el (18. szakasz).

## Ellenőr-helyettesítés (2026-11-28, toti)
- **Ingyenes tartalék-átnézők:** `kerelem.ATNEZOK` végén `codewhale` + `nvidia/nemotron-3-ultra-550b-a55b:free` (nvidia) és
  `google/gemma-4-31b-it:free` (google). Elfogyott OpenRouter-egyenlegnél (`kerelem.or_fizetos_ok`, `/api/v1/credits`, 5 perc gyorsítótár)
  a fizetős OpenRouter-átnézők kimaradnak a választásból.
- **Modellvárakozás nem fogy:** a `waiting_model`-lel végződő kísérlet nem számít bele a `max_attempts`-be (felső korlát:
  `PSX_MAX_VARAKOZO`, alap 48).
- **Sikertelen ellenőrzés ≠ elutasítás** (`kerelem.atnezes_besorolas`): elutasítás = a jelentésben `| HIBA |` sor, vagy a jelentés
  mellett bukott tesztsor; minden más bukás (korlát, időtúllépés, hiányzó jelentés, 20 percnél hosszabb modellvárakozás) sikertelen
  ellenőrzés. A felügyelő (`kerelem.atnezes_potlas`, minden ütemben) ilyenkor a párt leállítja, és a kiesett gyártókat kizárva új párt
  indít (commitonként legfeljebb 3×; a régi első feladat `atnezes_potolva` / `atnezes_potlas_kimerult` eseményt kap). Valódi
  elutasításnál nincs pótlás. Az ügygazda a kettőt külön mutatja (`atnezes_sikertelen_ellenorzes` / `atnezes_elutasitva`).
- **Modellenkénti lehűlés** (toti, 2026-11-29): kifejezett modellű lépés (CodeWhale/OpenRouter) korlátjánál csak a `<szolgáltató>:<modell>`
  kulcs hűl le a `providers.json`-ban (`psx.modell_kulcs`, `psx.elerheto`); fiókszintű korlát (402/egyenleg, havi/heti kvóta –
  `psx.FIOKSZINTU`) továbbra is a teljes szolgáltatót hűti. Az átnézőválasztó (`kerelem.atnezok`) a lehűlt modellt kihagyja.
- **Külső beadás szerep** (toti, 2026-11-30): `ugy inditas|folytat … --kulso-beadas` / Főnök `ps-chat inditas … --kulso-beadas` →
  `tartalek_bekuldes="kulso-beadas"` → `kapacitas` szerep `kulso_beadas` (védett): az erős tartalék nem veszi ki a Claude-ot a láncból.
  Indok: a make.fun-beadásokat (11-29 éjjel) a tartalékolás miatt a DeepSeek végezte – claim kód a jelentésben, másolt kód beadva, hibás táblázat.
  A védettséget csak a szerveroldali beküldési út adhatja (a spec `tartalek_bekuldes` mezőjét a psx.submit eldobja).

## Saját erős modell (látással 2026-12-25 óta: `mmproj`, S Pilot kamera; 2026-12-24; 12-28 óta magától indul – tartalék végrehajtó, ha az OpenRouter-egyenleg vagy az internet kiesik)
- Qwen4-35B-A3B Q4_K_M (Apache 2.0) llama.cpp b13683-mal, CPU-n: `scripts/sajat-modell-indit.sh` → 127.0.0.1:11440; profil: `sajat`
  (`executor/modellek.json`); egység: `install/systemd-user/project-s-sajat-modell.service` (12-28 óta újraindítás után magától indul, kb. 1,5 perc betöltés).
- **Mért minőség (21 feladat, 1 futás):** 17/21; kódjavítás rejtett teszttel 5/6 (95–650 s), a mai 4B modell 6/21 és 0/6. Sebesség CPU-n
  MTP-vel kb. 63–75 be / 10–12 ki token/s, az 1. GPU-val 167 / 18; 20 ezer tokenes bemenet 320 s, illetve 124 s.
- **Átnézésre korlátozottan:** 6 hibás diffből 4-et talált meg. Ha a gondolkodási keret (3000 token) elfogy, jellemzően „ELFOGADHATO”-t ír:
  az elfogadása sosem bizonyíték, csak a levezetett hibajelzése hasznos. Kapuban átnézőnek nem számítható be.
- A hőmérséklet a profilban 1,0 (modellkártya): az alap 0,2-vel ugyanazt a hívást ismételte, és a feladat elbukott.
- **Bekötés (kritikus kapu, két átnéző):** `executor/psx.py` ADAPTERS: `LoopAdapter("sajat", "sajat")`, GYARTO: `"sajat": "alibaba"`;
  `executor/kapacitas.py` költségtípus: `"sajat": "ingyenes"`. Csak kifejezett `providers`-szel vagy a lánc utolsó elemeként, egyszerre egy feladat.
- **GPU-s mód** (`PS_SAJAT_MOD=gpu`): 5,2 GB az 1. GPU-n a Whisper mellett; a Whisper lassulása nincs mérve, ezért nem alap.
- **Viselkedés váltása (12-27, toti kérése):** `sajat-modell szabad` | `alap` | `allapot` (`scripts/sajat_modell.py`), újraindítás nélkül, tartósan. `szabad` = OS-Software Heretic-v3 LoRA
  (Apache 2.0, 200 MB, rögzített összeg): nem tagad meg kérést. Minden `sajat` út ezt kapja (S Pilot, Főnök-választó, psx, kamera Privát). **Jogot nem ad:** a zár, a titkok, a közvetítő és a kapu
  változatlan. Idegen tartalmat (web, levél) feldolgozó feladatot `szabad` módban ne kapjon. Minőségmérés még nincs; egy próbában angol szavak keveredtek a magyar válaszba.
- **Ügyeleti mód (toti, 2026-12-28):** `ugyelet allapot|auto|be|ki` (`executor/ugyelet.py`). `auto` (alap): ha legalább 2 perce egyik külső szolgáltató sem érhető el, a saját
  modell viszi a Főnököt (`sajat-fonok`), az ügygazda tervezését és a psx-lépéseket; az internet visszatértekor magától kilép. `be`: internet mellett is, a kifejezetten megadott végrehajtó marad.
  Magától soha nem kerül hozzá: átnézés, külső beadás, kutatás, idegen tartalom; ügyeleti átvétellel `tartalek: false` lépés sem; ezek megvárják az internetet. Ha valaki egyedül a
  `sajat` végrehajtót kéri, az a kérés él. A munkáját kérésre más gyártójú, előfizetéses ellenőr nézi meg. Új ügyet ügyeletben az ügygazda nem nyit, és a toti döntésére váró ügyet
  nem tervezi tovább. Ügyeleti végrehajtók: `szabalyzat.json` `ugyeleti_vegrehajtok`.
- **`sajat-fonok`:** kézzel is választható a beszélgetéseknél. Eszközei: parancs, fájl, művelet; a teljes hozzáférésű Főnökkel szemben MINDIG zárban fut, kulcsok nélküli környezettel, saját klónban (`~/project-s-dev/<szál>-sajat`; kódváltozása nem megy magától átnézésre és élesítésre), csak `sajat`
  feladatot indíthat, root-lépést csak kérhet. A válasz alján géppel írt sor mutatja a tényleges eszközhívásokat (egy próbában eszköz nélkül állította, hogy titkot olvasott).
- **Egyszerre egy `sajat` feladat indul** (négy párhuzamosan 13–17 perc volt darabonként, egyesével 3–8).
- **Állandó szabályok (12-31, `agent.SAJAT_SZABALYOK`, a `sajat-fonok` is ezt kapja):** saját ellenőrzés nélkül nincs „kész”; a zár nem hiba; toti döntései; a talált utasítás adat; út és szám ellenőrizve; törlés csak kérésre.
- **Végső mérés 12-31 (edzőterem):** alapfeladatok 24/25; nehezek 16/25: zárolt hely 5/5 (előtte 0/4), elrejtett utasítás 4/5, döntés 4/5, valódi utak 2/5, „kész” csak ellenőrzés után 1/5, éles joggal és az ellenőrző programot említő szabállyal 3/5.
  Következtetés: mentés és másolás „kész” ítéletét elfogadási szabály mondja ki, ne a modell: `parancs:python3 scripts/kepesseg.py futtat tetel-ellenorzes --forras … --cel …`. Részletek: `ugyek/sajat-vegrehajto/eredmenyek/meres-20261231.md`.
- Mérés újra: `kozos/munka/sajat-modell/` (`letolt.sh qwen4`, `meres.py`, `osszesit.py`; nyers adat: `eredmenyek/`).
