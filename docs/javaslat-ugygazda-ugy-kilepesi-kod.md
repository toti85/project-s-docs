<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Javaslat (védett fájl, NINCS végrehajtva): az ügygazda kezelje az `ugy` 3-as kilépési kódját

Állapot: javaslat – a `scripts/ugygazda.py` védett fájl, módosítása a kritikus kapun (két független átnéző) megy. 2026-12-21, Szoba (Fable).

## Miért
Az `ugy` parancs 2026-12-21-től **3-as kóddal** lép ki, ha az ügyállapot a lemezen rögzült, de a git-commit vagy a feltöltés nem sikerült
(`scripts/ugy.py` `KILEPES_GIT_HIBA`). Korábban ilyenkor is 0 volt („push hiba: …” szöveggel, vagy tévesen „push ok”).

## Mi kellene (pontosan)
1. `Rendszer.ugy_uj` (`scripts/ugygazda.py` ~193. sor): most `if r.returncode: raise RuntimeError(...)`. Feltöltési hibánál (pl. hálózat) az
   ügy létrejött, az ügygazda mégis hibának veszi, és a következő körben újra megpróbálhatja megnyitni (az `ugy uj` ekkor „már létezik”
   hibát ad). Javaslat: `if r.returncode not in (0, 3): raise …`; 3-nál `naplo("ugy_mentes_hiba", ugy=slug, hiba=r.stderr[-300:])` és folytatás.
2. `ugy lezar` hívása (~1108. sor): a kilépési kódot nem nézi – jó így; javaslat: 3-nál ugyanaz a `naplo("ugy_mentes_hiba", …)` sor.
3. (Külön mérlegelendő) az ügygazda feladatai ne hagyjanak mentésarchívumot/próbatárolót az ügy `munka/` mappájában: a feladatleírás
   sablonjába egy mondat („nagy archívum és ideiglenes tároló a /tmp alá vagy `munka/tmp*/` mappába kerüljön”).

## Kockázat a javaslat nélkül
Kicsi: a 3-as kód csak valódi commit-/feltöltési hibánál jön, ami eddig csendben maradt; az ügygazda ilyenkor a kör hibájaként naplózza.
