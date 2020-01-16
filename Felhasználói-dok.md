# Projektleírás
A projekt tanulást segítő, jellegéből adódóan.

A hardverek melyeket használtunk az anyagi kereteink miatt nem a legmegbízhatóbbak,

viszont a működés elvét képesek bemutatni és igazolni.

A projektünk több fontos területen is érinti, és bővíti a felhasználó ismereteit.

## Összekonfigurálás:
* **Szügségünk van a tank főbb alkatrészeinek választására:**
*  **Vezérlőegység : Raspberry pi (mi 3 b modelt választottunk, de a kód minimális átalakítással működik az új verziókkal is)**
* **A Váz, illetve a motrok :**
A mi projektünkben egy kész vázat választottunk

a banggood.com-oldaláról ez 12V on vesz fel max 3A-t motronként

2 db dc motorral érkezett a ház.

Ennek lényege a tank mozgatása, főbb tulajdonságok amire érdemes figyelni:

        Méretek - elférnek e a szenzorok

        Alkatrész minőség - nem mindegy milyen motrokkal érkezik

* **Tápegység(ek) - a raspberry pi megtáplálásához fontos egy stabil tápegység.**

a raspberry 5 volton ~2A áramot vesz fel a gyári tápjával (10W)

A vázunk 12v on működik. Ehhez egy külön tápegységet vásároltunk (12v 10000 mA max 6A, integrált töltésvezérlővel)

LM2596 DC-DC step down modullal képesek vagyunk ellátni a raspberry-t.

A tankot ellátjuk még egy további külső akkumulátorral is, mivel túl gyorsan merítették a motrok, illetve a vezérlő eggyütt.

*  **Illesztő(k) - egy H-bridget használunk a motrok vezérlésére.**

Ennek lényege a pólusok megcserélése, illetve a pwm jel alapjáni vezérlés biztosítása.

A dc motrok jellegzetessége hogy az irányuk vátoztatható a pólusok megcserélésével.

* **Szenzorok - A tank mostmár tudna mozogni van vezérlője, tápja, és egy váza motorral amihez van illesztőnk.**

