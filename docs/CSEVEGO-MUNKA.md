<!-- Automatikus tükör a privát Projekt S műhelyrepóból (scripts/docs_tukor.py). Személyes és hálózati adatok kitakarva. Ne itt szerkeszd. -->

# Csevegőszoba – Oldjátok meg

A szoba az első munkakéréskor kap saját Főnök-szálat. A `scripts/csevego_munka.py` az aktuális résztvevőkből, a próba során mentett panelkínálatból és árakból, a psx elérhetőségéből és a [végrehajtók jogköreiből](VEGREHAJTO.md) készít képességkártyát. A kártya a beszélgetéshez is jár. A munkára képes, elérhető modellek sorrendje ingyenes, előfizetéses, majd fizetős. Egy kategórián belül a be- és kimeneti egységár összege dönt. A csak szöveges Saját és Helyi névre szóló átadáskor adhat tanácsot, közös klónt nem kap.

Egyszerre egy munkamenet futhat szobánként. A fájlzár a modellhívás alatt is él, a tagság és a leállítás külön záron intézhető. A munkás az eredeti kérdést toti üzeneteként, az előzményeket és átadásokat idézett szövegként adja a `beszelgetes.agy_fuggveny` által kiválasztott agynak. A műveleteket a `vegrehajt` dolgozza fel. Közös klónban új commit esetén a `kod_ellenorzes` indítja a szokásos átnézést. Automatikus élesítést a szoba nem kér.

A közös klónt az első rendes végrehajtó hozza létre. A `sajat-fonok` a mai zárjában a külön `<szál>-sajat` példányt használja. A szoba nem futtat ott Git-állapotmérést vagy átnézést. Másik résztvevő ne futtasson benne Gitet. Az átadó adjon teljes fájlutat, az átvevő olvassa és ellenőrizze a tartalmat, majd maga írja a közös klónba. Visszafelé az üzenetbe kerüljön a szükséges részlet.

## Szoba-banda és átadás

A `szoba-banda` ág `0ba55c9b` változatából átvett `scripts/szoba_banda.py` közös függvényei értelmezik az átadást (`atadas`), választanak tagot (`kovetkezo`) és állítják össze a körök időrendi előzményét (`elozmeny`). A csevegés az aktuális tagságot és költségsorrendet adja át. A banda külön parancssori futtatója megtartotta a saját Git-, zár- és ellenőrzési szabályait. Ezeket a csevegés nem hívja.

A válasz végén egy gépi sor áll, például

```text
SZOBA_JSON {"kinek":"Claude","allapot":"folytat","keres":"Ellenőrizd a leírt eltérést."}
```

A címzett bármelyik másik tag vagy toti. A `toti` címzett, illetve az `emberre_var` állapot megállítja az átadást. A `kesz` azonnal lezárja a kört. A felületen a címzett és a kérés olvasható. Ha nincs értelmezhető átadás, egy tag hibázik vagy kilép, a következő alkalmas résztvevő jön. Az üzenetben szereplő egyszerű @név a munkakört nem irányítja.

 Legfeljebb hat átadás és résztvevőnként két próbálkozás engedélyezett. A szoba a munkakörre a szabad fizetős keretet foglalja le, és a ténylegesen kapott költséggel számol el. Az OpenRouter körönként ellenőriz, a CodeWhale utólag becsül, ezért a futó hívás túllépheti a keretet. Külön psx-feladatok és átnézések költségét a saját nyilvántartásuk kezeli. A munkás egységének ideje 1500 másodperc, a beragadt kör 1530 másodperc után félbeszakadtként látszik.
