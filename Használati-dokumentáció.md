# A fűszerkert használati dokumentációja
## Üzembe helyezés
Helyezzünk a tárolórészbe három azonos nedvességigényű növényt majd fektessük rá az öntözőcsövet úgy, hogy mindegyik locsolófej egy-egy növény földje fölött legyen, és a lyuk a locsolófejen a növény földje fele nézzen. Szúrjuk bele a földjeikbe a nedvességérzékelőket, úgy hogy a lábai ne lásztanak ki a földből. Töltse fel a víztartályt a jelzésig és helyezze rá vissza a tetőt.
Az automata fűszerkertet be kell dugni egy konnektorba, majd kapcsolóval bekapcsolni. Bekapcsolás után három csippanással jelzi, hogy a program elindult, az üzemjelző led zölden világít és a kert elkezdi az üzemet.
## Működés
Először egy általános locsolással kezd, hogyha nem lenne víz a csőben mindenképpen feltöltse, ezután megkezdi a programját, azaz ellenőrzi a növény körülményeit, úgy mint nedvesség, környező fényviszonyok és száraz föld esetén locsol, túl kevés fény esetén felkapcsolja a lámpát. Fontos, hogy a fűszerkert tetején lévő fényszenzort ne takarjuk le, mert akkor bekapcsol a lámpa. A második lehetséges állapot, hogy kifogyott a víz. Ezen esetben folyamatos csippanásokkal és a hiba led-el jelzi, hogy a víz kifogyott (2 cm-nél alacsonyabb vízállást már kifogyásnak érzékel biztonsági okokból, hogy a szivattyú ne üzemeljen úgy, hogy nincs víz körülötte.)
## Jelmagyarázat
A fűszerkert elején található három led.
- Az első az üzemjelző led, ez akkor világít, ha a fűszerkert be van dugva a konnektorba, és a kapcsoló fel van kapcsolva. 
- A második led három féle képpen világíthat: 
   - pirosan, ha a nedvességérzékelők azt jelzik, hogy a föld túl száraz. 
   - Kéken, ha a föld épp megfelelő nedvességű. 
   - Zölden, ha túlöntözés történt.

- Az utolsó led a hiba led, ami akkor világít, ha kifogyott a víz.
## Hangjelzés
A fűszerkert három csippanással jelzi, az elindulást, illetve folyamatos csippanásokkal az alacsony vízszintet.