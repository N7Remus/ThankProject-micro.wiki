### Szügségünk van a tank főbb alkatrészeinek választására:**
## Vezérlőegység : 
* Raspberry pi (mi 3 b modelt választottunk, de a kód minimális átalakítással működik az új verziókkal is)
## A Váz, illetve a motrok : 
* A mi projektünkben egy kész vázat választottunk
                              a banggood.com-oldaláról ez 12V on vesz fel max 3A-t motronként
                              2 db dc motorral érkezett a ház.
                              Ennek lényege a tank mozgatása, főbb tulajdonságok amire érdemes figyelni:
                                                                Méretek - elférnek e a szenzorok
                                                                Alkatrész minőség - nem mindegy milyen motrokkal érkezik


Tápegység(ek) - a raspberry pi megtáplálásához fontos egy stabil tápegység.
                    a raspberry 5 volton ~2A áramot vesz fel a gyári tápjával (10W)

                    A vázunk 12v on működik. Ehhez egy külön tápegységet vásároltunk (12v 10000 mA max 6A, integrált töltésvezérlővel)
                    LM2596 DC-DC step down modullal képesek vagyunk ellátni a raspberry-t.
                    A tankot ellátjuk még egy további külső akkumulátorral is, mivel túl gyorsan merítették a motrok, illetve a vezérlő eggyütt.


Illesztő(k) - egy H-bridget használunk a motrok vezérlésére.
                    Ennek lényege a pólusok megcserélése, illetve a pwm jel alapjáni vezérlés biztosítása.
                    A dc motrok jellegzetessége hogy az irányuk vátoztatható a pólusok megcserélésével.

Szenzorok - A tank mostmár tudna mozogni van vezérlője, tápja, és egy váza motorral amihez van illesztőnk.

                De szenzorokkal sokkal érdekesebbé tehetjük a működését.
                Az első prioritás egy webcamera szenzor volt, amire gondoltunk. Míg a raspberry támogatja a kamera szenzorokat a saját portján,
                az usb-s kamerák olcsobb választásnak tűntek. A szalagkábellel való dolgozás nehézkes, ha nem áll rendelkezésre a megfelelő
                szerkezeti támasz.

                A tankhoz mindenképp szükségünk volt egy iránytűre és egy gyro szenzorra, ezeket a feladatokat
                egy MPU9250-as egység látja el (a mi szenzorunk meghibásodott tesztelés közben karácsonykor, és ez azt jelentette, hogy magyarországról kellett beszereznünk).
                Érdekesség, hogy az MPU9250 al egységeit külön is meg lehet vásárolni míg ezek ára nem oly olcsó, mit a kínai 3 az 1 ben megoldás, még így is olcsóbban jöttünk ki.
                GY-521 és GY-271 modulokból valósítottuk meg a működést.

                Távolságmérésre a hc-sr04 nevezetű szenzort használjuk, mivel ár-értékben egy kifejezetten jó válaszás.

                Hőmérsékletmérésre a DHT11- elnevezésű szenzort választottuk, ugyanakkor a DHT22 nagyobb precizitással működne.
