<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Függetlenség az AI-tól – irányelv (toti jóváhagyta: 2026-12-31)
**Toti tétele:** az AI drágább és korlátozottabb lesz, most a rászoktatás megy; ne függjünk tőle teljesen. Sok a fejlesztés és a befejezetlen ötlet.
**Vita:** szoba `feb2effcce136e69b1b611fb` (Claude, Codex, DeepSeek, Gemini; két kör, 0,012 USD).

## Hol tartunk (mérve)
- 14 nap alatt 261 psx-feladat; a kész lépéseket 45%-ban CodeWhale, 28%-ban Codex, 17%-ban Claude, 7%-ban olcsó felhős, 3%-ban a saját modell végezte; OpenRouter-jellegű költség 42 USD.
- AI nélkül fut: mentés, szerver- és inverterfigyelés, reggeli lap, kész lekérdezések, panel, gyors út. AI nélkül nem megy: fejlesztés, hibajavítás, ismeretlen hiba megértése.
- 79 le nem zárt ügy (52 nyitott, 21 elfogadásra vár, 6 elakadt).

## Irányelv
1. **AI-val építünk, nem AI-ra.** Ami ismétlődik és szabállyal leírható, abból program legyen; a modell az ismeretlen hibához és a szövegíráshoz kell.
2. **Lépcső:** program → saját modell → olcsó felhős → előfizetéses. Feljebb csak akkor, ha az alsó bizonyítottan nem elég.
3. **Kritikus dolog (riasztás, mentés, gyári felügyelet) soha nem várhat modellre.**
4. **Minden kritikus rendszerhez egy oldal emberi nyelven:** mit csinál, honnan látszik a baj, hogyan indul újra, hol a mentése. AI nélkül is követhető legyen.
5. **Cserélhetőség:** egy szolgáltató kiesése egyetlen szerepet se állítson meg.

## Fél perces szabály új ötlethez
„Ha 90 napig nem csináljuk meg, lesz belőle üzemi kockázat, bevételkiesés vagy sok többletmunka?” Ha nem: ötlettár. Ha igen: mi záródik le helyette?

## 30 napos cél (javaslat)
A gyári rendszer dokumentált, önállóan üzemeltethető átvétele. Mellette a 79 ügyből legalább 45 lezárása vagy tudatos elengedése. Próba a végén: egy nap AI nélkül, benne egy riasztás kivizsgálása és egy visszaállítás mentésből.
