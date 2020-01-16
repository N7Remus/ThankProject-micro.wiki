### Működési és szerkezeti felépítés
# Vezérlőegység és Feladatai
A programlogika végrehajtása, és a felhasználó felé a kommunikációs csatorna biztosítása.

A projektünk során mi egy **"Raspberry pi 3 b"** modellt használtunk. 
Ennek főbb specifikációi, melyek alapján választottuk:
*	Processzor : Broadcom BCM2837B0, Cortex-A53 (ARMv8) 64-bit SoC @ 1.4GHz
*	Memória : 1GB LPDDR2 SDRAM
*	Beépített 802.11 b/g/n Wireless LAN és a Bluetooth 4.1 (Bluetooth Classic és Low Energy) interfész. 
*	Megszokott a dizájn, mint a Raspberry PI Model B+ és PI-2 esetén (PI-HAT kompatibilis) 
*	Extended 40-pin GPIO header
*	Kompatibilis a B+ / PI2 tartozékokkal, modulokkal
*	4 USB 2.0 port-al rendelkezik
*	CSI kamera port a Raspberry Pi kamera csatlakoztatásához
*	Adattárolásra Micro SD  kártyat használ
*	5V/2.5A DC bemeneti feszültségen üzemel
Raspberry pi (mi 3 b modelt választottunk, de a kód minimális átalakítással működik az új verziókkal is)
![](https://www.rpibolt.hu/img/15922/RPI-3141592/RPI-3141592.jpg?time=1575151362)


# Váz, illetve a motrok : 

Ennek az elemnek a lényege a tank mozgatása, illetve a rá épülő komponensek elhelyezése és rögzítése.
A tank vázának egy **"3V-9V DIY Shock Absorbed Smart Robot Tank Chassis Car Kit"**-et használtunk.
Ennek főbb specifikációi, melyek alapján választottuk:
*	Ár-érték arány
*	Méret
*	2 db dc motorral szerelt
*	A váz összeszerelve érkezett meg
*	Épp volt egy kéznél

Fontos kiemelni azonban, ahogyan az a képen is látható,hogy a tank váza gyári állapotát tekintve nyitott "tetővel" érkezik. Ez felveti a benne lévő komponensek sérülésének a lehetőségét, illetve ilyen módon lényegesen kevesebb
hellyel rendelkezünk az alkatrészek és a szenzorok számára. Éppen ezért úgy véltük hogy a legjobb megoldás az lenne,
ha a tank vázának tetejét lefednénk egy méretre vágott (mi esetünkben víztiszta) műanyag plexi lemezzel.
Ilyen módon tehát részben védjük a belső alkatrészeket az esetleges külső behatásoktól, illetve nem utolsó
sorban, így már a tank vázának tetejére is képesek vagyunk komponenseket elhelyezni. Példának okáért, többek között
itt kapott helyet a két akkumulátor, illetve maga a raspberry pi is.
![](https://imgaz2.staticbg.com/thumb/large/oaupload/banggood/images/F5/F9/8d2e3ea0-e572-4ccf-947e-07791e2efa3d.jpg)


# Tápegység(ek)

A vezérlő, illetve a többi alkatrész áram és feszültségfelvételének biztosítása.
Mi egy **"DC 12V 8000mAh Super Rechargeable Portable Lithium - ion Battery Pack"**-ot, illetve egy
**Lenovo 5000mAh** (Itt a márka nem számít nekünk ez volt elérhető) külső akumlátort használunk.
Ennek főbb specifikációi, melyek alapján választottuk:

*	Kapacitás
*	Integrált töltésvezérlő
* 	Ár

A Raspberry Pi megtáplálásához fontos egy stabil tápegység.
A vázunk 12v on működik. Ehhez egy külön tápegységet vásároltunk (12v 8000 mA max 6A, integrált töltésvezérlővel)
** LM2596 DC-DC step down ** modullal képesek vagyunk ellátni a raspberry-t.
A tankot ellátjuk még egy további külső akkumulátorral is, mivel túl gyorsan merítették a motrok, illetve a vezérlő eggyütt.
![](https://img.banggood.com/images/upload/2014/01/SKU204060/1.jpg)

# Illesztő(k)
Feladata különbözö feszültségen működő áramkörök összekötése, illesztése.
Egy H-bridget használunk a motrok vezérlésére. (**L298N Dual H Bridge Stepper Motor Driver Board Geekcreit **)
*	Ennek lényege a pólusok megcserélése, illetve a pwm jel alapjáni vezérlés biztosítása.
A dc motrok jellegzetessége hogy az irányuk vátoztatható a pólusok megcserélésével.
![](https://imgaz1.staticbg.com/thumb/large/upload/SKU030020/20120331100352718.JPG)

# Szenzorok 

A tank mostmár tudna mozogni van vezérlője, tápja, és egy váza motorral amihez van illesztőnk.

De szenzorokkal sokkal érdekesebbé tehetjük a működését.

Az érzékelő vagy szenzor olyan elem, amely egy mérendő tulajdonságtól függő jelet szolgáltat.	

Az első prioritás egy webcamera szenzor volt, amire gondoltunk. Míg a raspberry támogatja a kamera szenzorokat a saját portján,
az usb-s kamerák olcsobb választásnak tűntek. A szalagkábellel való dolgozás nehézkes, ha nem áll rendelkezésre a megfelelő
szerkezeti támasz.

A tankhoz mindenképp szükségünk volt egy iránytűre és egy gyro szenzorra, ezeket a feladatokategy **MPU9250**-as egység látja el (a mi szenzorunk meghibásodott tesztelés közben karácsonykor, és ez azt jelentette, hogy magyarországról kellett beszereznünk).
Érdekesség, hogy az **MPU9250** al egységeit külön is meg lehet vásárolni míg ezek ára nem oly olcsó, mit a kínai 3 az 1 ben megoldás, még így is olcsóbban jöttünk ki.
**GY-521** és **GY-271** modulokból valósítottuk meg a működést.

* GY-521 (MPU6050) gyroszkóp, gyorsulás szenzor

![](https://img.gkbcdn.com/s3/p/2015-04-23/gy-521-mpu-6050-module-three-axis-accelerometer-sensor-module-for-arduino-raspberry-pi-avr-arm-1571984729622.jpg)

* GY-271 (HMC5883L) 3 tengelyes digitális iránytű

![](http://rassoft.net/rassoftshop/426-large_default/arduino-gy-271-3-axis-magnetic-electronic-compass.jpg)

Távolságmérésre a **HC-SR04** nevezetű szenzort használjuk, mivel ár-értékben egy kifejezetten jó válaszás.

* HC-SR04 Ultrahang-szenzor
![](http://www.malnasuli.hu/wp-content/uploads/2018/07/Interfacing-Raspberry-Pi-with-HC-SR04.jpg)
Hőmérsékletmérésre a **DHT11**- elnevezésű szenzort választottuk, ugyanakkor a **DHT22** nagyobb precizitással működne.

* DHT11 Hőmérséklet és páratartalom szenzor
![](https://components101.com/sites/default/files/component_pin/DHT11%E2%80%93Temperature-Sensor-Pinout.jpg)

