<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Project-S workshop

Saját szerveren futó, telefonról irányítható AI-munkarendszer: ügyek → végrehajtók (Claude, Codex, DeepSeek, saját helyi modell,
CodeWhale, OpenRouter-modellek) → végrehajtótól független ellenőrzés → emberi döntés → tartós ügyirat. Mellette önálló
irányítók (ügygazda, Főnök), személyi asszisztens (S Pilot), valódi böngésző és telefon-hozzáférés az ügynököknek.

**A teljes rendszer leírása: [`docs/RENDSZER.md`](docs/RENDSZER.md)** (önmagában érthető, AI-olvasónak is).
Hol tartunk: [`FOLYTATAS.md`](FOLYTATAS.md) (a legfrissebb „HOL TARTUNK” legfelül) · mért állapot: [`docs/KEPESSEGEK.md`](docs/KEPESSEGEK.md)
(napi generált) · munkaszabályok: [`CLAUDE.md`](CLAUDE.md).

> **Építés előtt:** keresd meg, mi létezik már (`git log … | grep`, `docs/RENDSZER.md`, a tesztek), és csak a mért hiányt javítsd –
> lásd a `FOLYTATAS.md` elején.

_Utolsó frissítés: 2026-12-23._

## Környezet
| Elem | Érték |
|---|---|
| Szerver | `toti-server` (HP DL380 Gen9, Ubuntu 24.04), munkafelhasználó `sagent` |
| Elérés | Tailscale `<tailnet-ip>` / `<tailnet-gép>`; LAN `<helyi-ip>` |
| Panel + Control Center | `https://<tailnet-gép>:8443` (`/cc` – Control Center, `/ugygazda`, `/pilot/`; csak tailnet) |
| Virtuális képernyő (néző) | `https://<tailnet-gép>:8899/vnc.html` (csak tailnet; jelszófájl: `~/.config/project-s/kepernyo-vnc.jelszo`) |
| MCP (ChatGPT) | `https://<tailnet-gép>/mcp` (Funnel + GitHub OAuth) |
| Munkamappa | `/home/sagent/project-s-workshop` · repó: `github.com/toti85/project-s-workshop` (privát) |

## Elérés
- **Panel / Control Center** (telefon, tailnet): ügyek, feladatok, beszélgetés, rendszerlépések, Böngésző-átvétel (emberi lépések:
  belépés, jelszó, kód), ügygazda döntési sora.
- **SSH**: `toti@<tailnet-ip>`, majd `sudo -iu sagent`; parancsok: `ugy`, `psx`, `uzenet`, `pilot`, `sbrowser`, `kepernyo`,
  `telefon`, `rendszerlepes`, `kepessegek`.
- **Claude Code Remote Control**: `project-s-rc.service` (**rendszerszintű** egység) → `toti-server-tmux` (`~/bin/project-s-rc.sh status`).
- **ChatGPT**: „Project S” plugin (MCP); közös munka a központi üzenetsoron (`uzenet lista --cimzett claude`).

## Ami fut (systemd, `sagent` user-egységek, ha nincs más jelölve)
| Mi | Egység | Ütem |
|---|---|---|
| Végrehajtó (psx) | `project-s-executor.service` | folyamatos |
| Panel, MCP | `project-s-panel.service`, `project-s-mcp.service` | folyamatos |
| Ügygazda (figyel, folytat, kezdeményez) | `project-s-ugygazda.timer` + psx-esemény | 5 percenként |
| Főnök automatikus körök (feladatsor) | `project-s-fonok.timer` | 10 percenként (üzenetnél csak tartalék) |
| Főnök-üzenet azonnali feldolgozása | `project-s-fonok-mcp.service` | új üzenetnél és minden Főnök-kör végén |
| Üzenetsor-útválasztó | `project-s-uzenet-utvalaszto.timer` | 3 percenként |
| S-Browser, S Bridge (telefon), Whisper, helyi llama | `project-s-sbrowser/-sbridge/-whisper/-llama.service` | folyamatos |
| Virtuális képernyő `:99` | `project-s-kepernyo{,-wm,-vnc,-web}.service` | folyamatos |
| Mentés, modellkutatás, NEAR-munkás | `project-s-mentes/-modellkutatas/-near.timer` | napi 03:17 / napi 05:23 / óránként |
| Metaculus-botok (`~/work/metaculus-bot-tpl`) | `metaculus-minibench/-fotorna/-animal-futures.timer`, `projekt-s-metaculus-*.timer` | 30 perc / heti / figyelő |
| BAND Desktop démon (Dark Factory verseny) | `jam.service` | folyamatos |

A pontos és teljes lista a `docs/RENDSZER.md`-ben; az ügygazda ezek közül csak a `ugygazda/szabalyzat.json`-ban felsoroltakat figyeli.

## Mappaszerkezet
- `executor/` – psx végrehajtó, saját ügynöki ciklus, elfogadási kapu, Landlock-zár, beszélgetés (Főnök), üzenetsor, Főnök-híd, S Pilot
- `scripts/` – `ugy`, `ugygazda`, `fonok_auto`, `lezarasi_kapu`, `elesites`, `probasor`, `kepernyo`, mentés, NEAR, segédek
- `mcp/` – panel (`panel.py`), Control Center, MCP-szerver (`server.py`)
- `ugygazda/` – az ügygazda szabályzata (`szabalyzat.json`, **védett**, módosítása toti döntése)
- `ugyek/` – ügyek (tartós állapot + eredmények) · `kozos/` – közös munkatér (`bejovo/`, `kimeno/`, `munka/`)
- `docs/` – leírások: `RENDSZER`, `UGYGAZDA`, `AUTONOM-CELVEZERLES`, `SZUPER-VEGREHAJTO`, `FONOK-BACKLOG`, `VEGREHAJTO`, `UGYKEZELES`,
  `S-BROWSER`, `S-BRIDGE`, `GYAR`, `SZAKASZ-2026-12`, `KEPESSEGEK` …
- `install/` – systemd-unitok és telepítő

## Szabály
Jelszó, token, privát kulcs **nem** kerülhet a repóba (`.gitignore`, `scripts/titok_ellenor.py` pre-commit hook).
Kritikus változás (jogosultság, zár, kapu, titok, pénz, külső beküldés, védett fájl) két független átnézővel; minden más
teszt + visszaállítási címke + közvetlen élesítés – részletek a `CLAUDE.md` „Kockázatalapú ellenőrzés” szakaszában.
