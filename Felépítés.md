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


# Váz, illetve a motrok : 

Ennek az elemnek a lényege a tank mozgatása.
A tank vázának egy **"3V-9V DIY Shock Absorbed Smart Robot Tank Chassis Car Kit"**-et használtunk.
Ennek főbb specifikációi, melyek alapján választottuk:
*	Ár-érték arány
*	Méret
*	2 db dc motorral szerelt
*	A váz összeszerelve érkezett meg
*	Épp volt egy kéznél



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

# Illesztő(k)
Feladata különbözö feszültségen működő áramkörök összekötése, illesztése.
Egy H-bridget használunk a motrok vezérlésére. (**L298N Dual H Bridge Stepper Motor Driver Board Geekcreit **)
*	Ennek lényege a pólusok megcserélése, illetve a pwm jel alapjáni vezérlés biztosítása.
A dc motrok jellegzetessége hogy az irányuk vátoztatható a pólusok megcserélésével.
![](https://imgaz1.staticbg.com/thumb/large/upload/SKU030020/20120331100352718.JPG)