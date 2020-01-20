# Projektleírás
A projekt tanulást segítő, jellegéből adódóan.

A hardverek melyeket használtunk az anyagi kereteink miatt nem a legmegbízhatóbbak,

viszont a működés elvét képesek bemutatni és igazolni.

A projektünk több fontos területen is érinti, és bővíti a felhasználó ismereteit.

## Összekonfigurálás:
* **Szügségünk van a tank főbb alkatrészeinek választására:**
*  **Vezérlőegység :** Raspberry pi (mi 3 b modelt választottunk, de a kód minimális átalakítással működik az új verziókkal is)
* **A Váz, illetve a motrok :**
A mi projektünkben egy kész vázat választottunk

a banggood.com-oldaláról ez 12V on vesz fel max 3A-t motronként

2 db dc motorral érkezett a ház.

Ennek lényege a tank mozgatása, főbb tulajdonságok amire érdemes figyelni:

        Méretek - elférnek e a szenzorok

        Alkatrész minőség - nem mindegy milyen motrokkal érkezik

* **Tápegység(ek) - a raspberry pi megtáplálásához fontos egy stabil tápegység.**

a raspberry 5 volton ~2A áramot vesz fel a gyári tápjával (10W)

A vázunk 12v on működik. Ehhez egy külön tápegységet vásároltunk (12v 10000 mA max 6A, integrált töltésvezérlővel) LM2596 DC-DC step down modullal képesek vagyunk ellátni a raspberry-t. A tankot ellátjuk még egy további külső akkumulátorral is, mivel túl gyorsan merítették a motrok, illetve a vezérlő eggyütt.

*  **Illesztő(k) - egy H-bridget használunk a motrok vezérlésére.**

Ennek lényege a pólusok megcserélése, illetve a pwm jel alapjáni vezérlés biztosítása.

A dc motrok jellegzetessége hogy az irányuk vátoztatható a pólusok megcserélésével.

* **Szenzorok - A tank mostmár tudna mozogni van vezérlője, tápja, és egy váza motorral amihez van illesztőnk.**

De szenzorokkal sokkal érdekesebbé tehetjük a működését.
Az első prioritás egy webcamera szenzor volt, amire gondoltunk. Míg a raspberry támogatja a kamera szenzorokat a saját portján, az usb-s kamerák olcsobb választásnak tűntek. A szalagkábellel való dolgozás nehézkes, ha nem áll rendelkezésre a megfelelő szerkezeti támasz.

A tankhoz mindenképp szükségünk volt egy iránytűre és egy gyro szenzorra, ezeket a feladatokat jelentette, hogy magyarországról kellett beszereznünk). Érdekesség, hogy az MPU9250 al egységeit külön is meg lehet vásárolni míg ezek ára nem oly olcsó, mit a kínai 3 az 1 ben megoldás, még így is olcsóbban jöttünk ki. GY-521 és GY-271 modulokból valósítottuk meg a működést.

Távolságmérésre a hc-sr04 nevezetű szenzort használjuk, mivel ár-értékben egy kifejezetten jó válaszás.

Hőmérsékletmérésre a DHT11- elnevezésű szenzort választottuk, ugyanakkor a DHT22 nagyobb precizitással működne.

## Hardveres rész:
### Váz és motorok

A tank vázát mi az alábbi linkről szereztük be, melyet [ide kattintva](https://www.banggood.com/3V-9V-DIY-Shock-Absorbed-Smart-Robot-Tank-Chassis-Car-Kit-With-260-Motor-p-1155264.html?akmClientCountry=HU&rmmds=myorder&cur_warehouse=CN) lehet
megtekinteni. A vázban gyárilag beépítésre került a két 260-as motor amely hajtja a szerkezezetünket. Felhívjuk amúgy a figyelmet arra, hogy ez a szett nem tartalmaz akkumulátort, tehát azt utólag kell beszereznünk hozzá. Viszont amennyiben igény van rá, ez a modell rendelhető zöld helyett sárga színű kerekekkel is ugyan ebben az árban. A tank paraméter szerint a következő tulajdonságokkal rendelkezik:

* Súly: 550g
* Kerék szélessége: 2.3cm
* Méretek: 30cm*15cm*7.6cm

### Kamera

A tankot egy Logitech QuickCam C500-as típusú webkamerával is elláttuk, hogy 
a tank kezelője könnyebben és nagyobb távolságból is hatékonyan tudja irányítani az eszközt.
A kamera nem képes sem digitális, sem pedig optikai zoomra, azonban beépített mikrofonnal 
rendelkezik, így akár a tank irányítása alatt könnyebben oda tudunk figyelni a környezetére.
A kamera maximális **képfrissítése 30fps**, felbontása pedig **1,3 megapixel** azaz
egészen pontosan **1280 x 1024-es videófelbontásra** képes. Sajnos ez a kamera típus jelenleg kereskedelmi forgalomban már nem kapható, azonban a teljesség kedvéért a kameráról készült kép illetve a technikai paraméterek megtalálhatóak az [alábbi linkre kattintva.](https://www.arukereso.hu/webkamera-c3113/logitech/quickcam-c500-p38564465/)

### Akkumulátor
Az általunk használt 8000 mAh-val rendelkező akkumulátor a következő linken érhető el, [ide kattintva.](https://www.banggood.com/DC-12V-8000mAh-Super-Rechargeable-Protable-Lithium-ion-Battery-Pack-p-969148.html?rmmds=myorder&cur_warehouse=CN) Paramétereit tekintve a következő tulajdonságokkal rendelkezik:
* Méret: 127 x 65 x 23mm
* Típusa: Lítium-ION
* Bemeneti feszültség: 12.6V
* Kimeneti feszültség: 10.8 - 12.6 DC
* Várható élettartam: több mint 500 töltés

### Illesztők

Az általunk kiválasztott illesztő ezen a linken [érhető el.](https://www.banggood.com/Wholesale-L298N-Dual-H-Bridge-Stepper-Motor-Driver-Board-p-42826.html?akmClientCountry=HU&rmmds=search&cur_warehouse=CN) 

## Telepítés :

A raspberry pi-ok álalában kitekben vásárolhatóak, ahol kapunk az ezközhöz egy micro SD kártyát, mejre a Rasbian, vagy a NOOBS operációs rendszer ki van írva.
A Raspbian nem más, mint egy Raspberry-re fejlesztett operációs rendszer. (A NOOBS egy raspbian rendszer előre telepített programokkal)

Amennyiben nem kaptunk volna előre írt sd kártyát készíthetünk magunk is.
Kezdjük a letöltéssel https://www.raspberrypi.org/downloads/ oldalon találhatjuk a letölthető fileokat.
A letöltött fileokat ki kell csomagolnunk, mielött használhatnánk.

7-Zip (Windows)

The Unarchiver (Mac)

Unzip (Linux)

Az így letölttt fileokat ki kell írni egy sd kártyára (Lehetőleg a Class 10 -es vagy jobb besorolású kártyára, legalább 8GB kapacitással).

A kártyát az sdcardformater programmal tudjuk leformázni : (Figyelem elveszik minden adat az SD kártyáról!)

[https://www.sdcard.org/downloads/formatter/](https://www.sdcard.org/downloads/formatter/)

balenaEtcher programmal kiiíjuk a fájlokat a kártyára.
Miután véztünk a microSD-t behelyezzük a raspberry pi ba.

Ezután szügségünk lesz egy monitorra, és egy billenytűzetre hogy beállítsuk a hálózatot a raspberry-n.

miután van hálózatunk le kell töltenünk a git repó tartalmát, ezt legegyszerűbben egy terminálból vitelezhetjük:
Ctrl + alt + t billenytűkombinációval vagy a terminál ikonra kattintva tetjük meg.

sudo raspi-config   segítségével beállíthatjuk a rendszerbeállításokat.

be tudjuk állítani a hálózatot.
bővítsük ki a filerendszer méretét.
az interface beállításokba kapcsoljuk be az i2c kommunikációt.

wget [https://github.com/N7Remus/ThankProject-micro/archive/master.zip](//github.com/N7Remus/ThankProject-micro/archive/master.zip)

vagy a

git clone [https://github.com/N7Remus/ThankProject-micro](//github.com/N7Remus/ThankProject-micro)
parancsal tehetjük meg.

* wget várt eredmény :
```bash
--2020-01-11 18:34:58--  https://github.com/N7Remus/ThankProject-micro/archive/master.zip
github.com (github.com) feloldása… 140.82.118.4
Csatlakozás a következőhöz: github.com (github.com)[140.82.118.4]:443… kapcsolódva.
HTTP kérés elküldve, várakozás válaszra… 302 Found
Hely: https://codeload.github.com/N7Remus/ThankProject-micro/zip/master [következik]
--2020-01-11 18:34:58--  https://codeload.github.com/N7Remus/ThankProject-micro/zip/master
codeload.github.com (codeload.github.com) feloldása… 192.30.253.120
Csatlakozás a következőhöz: codeload.github.com (codeload.github.com)[192.30.253.120]:443… kapcsolódva.
HTTP kérés elküldve, várakozás válaszra… 200 OK
Hossz: nincs megadva [application/zip]
Mentés ide: „master.zip”

master.zip              [  <=>               ]  51,97K   168KB/s    idő 0,3s

2020-01-11 18:34:59 (168 KB/s) -- „master.zip” mentve [53214]
```
git parancs eredménye:
```bash
Cloning into 'ThankProject-micro'...
remote: Enumerating objects: 193, done.
remote: Counting objects: 100% (193/193), done.
remote: Compressing objects: 100% (150/150), done.
remote: Total 193 (delta 98), reused 80 (delta 38), pack-reused 0
Receiving objects: 100% (193/193), 140.43 KiB | 866.00 KiB/s, done.
Resolving deltas: 100% (98/98), done.
```

Az alkalmazás python3- al futtathatjuk, viszont ehhez további modulok szügségesek.

ezen modulok a python csomagban benne vannak:

math

time

datetime

os

threading

* Telepítsük a pip3 csomagot, mivel a modulokat ezzel fogjuk telepíteni

 ```bash
sudo apt install python3-pip
```
* flask
```bash
 sudo pip3 install flask
```
* argparse
```bash
pip3 install argparse

```
* imutils
```bash
pip3 install imgutils

```
* cv2
```bash
pip3 install opencv-contrib-python

```
* Adafruit_DHT
```bash
git clone [https://github.com/adafruit/Adafruit_Python_DHT.git](https://github.com/adafruit/Adafruit_Python_DHT.git)

cd Adafruit_Python_DHT

sudo apt-get install build-essential python-dev

sudo python3 setup.py install
```
1. Nyiassa meg a [hivatalos BusterOS weboldalt](https://www.raspberrypi.org/downloads/raspbian/) majd kezdje meg
a letöltést. Javasoljuk a **“Raspbian Buster with Desktop and recommended software”** verzió letöltését.
![](https://www.pyimagesearch.com/wp-content/uploads/2019/09/install_opencv4_buster_download_os.jpg)

2. Töltse le a [ Balena Etcher](https://www.balena.io/etcher/) szoftvert a memóriakártya flasheléséhez. Minden ismertebb
operációs rendszeren működik.

3. Használja az Etchert az operációs rendszer memóriakártyára történő telepítéséhez.
![](https://www.pyimagesearch.com/wp-content/uploads/2019/09/install_opencv4_buster_etcher.jpg)

A telepítésnek néhány percen belül be kell fejeződnie. Ezután helyezze be a memóriakártyát a Raspberrybe, majd bootoljon
a memóriakártyáról.


Az i2c kommunikációhoz kapcsoljuk be az interface-t

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/83821452_2628383330729446_3183241721832013824_n.png?_nc_cat=100&_nc_oc=AQkpZwIq4ipmWHjJvu44zK3Yx9Nz2KBwuLKIBlu1X_UKhIsHR0WulaQNoY86-OF_YXA&_nc_ht=scontent.fbud4-1.fna&oh=b223324d5a39d6ae5a59c219e6eb745b&oe=5EA42E1B)

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/82827884_168636467787524_7258037449366962176_n.png?_nc_cat=101&_nc_oc=AQmOz_b83ts8UYoTRFWwK2sPEROAXMWysPiuaPqmwq_7zQGfbj-RvB1n2_RcQo674t0&_nc_ht=scontent.fbud4-1.fna&oh=17394b396b0a935479427025acabbd67&oe=5ED29ABA)

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/82376166_1463467777142152_1318185622749315072_n.png?_nc_cat=104&_nc_oc=AQnjwbvJ7wi69XBEelBeV1U5dRV9LrXaD-TU-a1uPaXpRheXuHzeCM1r-V5WC_fe80Q&_nc_ht=scontent.fbud4-1.fna&oh=813ee8b566efb38ed49c27ed997454eb&oe=5E9605D7)

Majd állítsuk be a wifi hálózatot is.

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/82778678_937919136603412_8700118413156024320_n.png?_nc_cat=105&_nc_oc=AQmuuXyJakAnnm2QmZoyqq8EdINcspylJQbAMQ1FIPEY_svec5I0SljM2bExyp4Tlms&_nc_ht=scontent.fbud4-1.fna&oh=09989be24e7eb59d43ecbbcbdee7e7b0&oe=5E9342F1)

* SSID - a wifi hálozat neve
* Password - a  wifi hálózat jelszava

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/82207399_181662729866779_7086605844086784_n.png?_nc_cat=107&_nc_oc=AQmP4Vz2kKErNr8M0Ig_Oo_riBNe1pN0T6HuatMMkFxj6GISCIywkAjFlQ63nZqZayk&_nc_ht=scontent.fbud4-1.fna&oh=16113e3c8ae56e982733c3c35ad25e84&oe=5EA13B61)

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/83057895_507978330072767_1729026259956006912_n.png?_nc_cat=107&_nc_oc=AQnkXrzSB0cN5YAd4Ao3EllSwxreGi72QeOJmjdhpWXIvA2vWv35BFY39FswOBPaAB8&_nc_ht=scontent.fbud4-1.fna&oh=29204dcd9f7b8cf5e07504fb2e22e64b&oe=5E9FEB4F)

Miután végeztünk a hálózat beállításával váltsunk vissza a fő git könyvtárba.

A v4.1 könyvtába található a tank.py, melyet adminisztrátorként/rootként kell futtatnunk.

```bash
cd gitkonyvtartneve/v4.1/
sudo python3 tank.py -i 0.0.0.0 -o 9000
```

Ha minden igaz azt kell látnunk, hogy elindult a flask modul.

Ezt követően egy böngészővel navigáljuk a raspberry ip címére :

* http://raspberrypi.local:9000/

amennyiben nem működik a névfeloldás lokálisan az ipcímet kell megadnunk:
 
* http://192.168.1.234:9000/ (ez csak egy példa cím!)

A következő weboldalt fogjuk látni:

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/82822818_1037263673320616_1522906518813409280_n.png?_nc_cat=102&_nc_oc=AQnE1BUoCZ3HxKJ5JHQrE4maEx6PRICiiVF9s300AGcjh_adWQjDqo_7t4RpqRGWilg&_nc_ht=scontent.fbud4-1.fna&oh=7a2909cc7914629058da071d091e9ee4&oe=5ED58421)

* **irányítás oldal** - itt a kijelzőt megérintve vagy kattintva feltűnik egy vitrtuális joystick, amivel vezérelhetjük a tankot (csak akkor jelennek meg és frissülnek a statisztikák, ha épp vezéreljük a tankot)

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/82542864_148159303296208_5910044465820598272_n.png?_nc_cat=107&_nc_oc=AQmOM9zQ0VxU1HF7hk-fnhBjwsHvKvNhioqa22OuKrI0xsgq_iY4t-RPj9SJGVl1Vjg&_nc_ht=scontent.fbud4-1.fna&oh=64f556a9df71b2b3c5ecf7b876269c28&oe=5ECE4990)

* **irányítás oldal kamera nélkül**

![](https://scontent.fbud7-2.fna.fbcdn.net/v/t1.15752-9/83686673_485456669020146_5965536641580793856_n.png?_nc_cat=110&_nc_oc=AQmYHrGAZt-eEQi2RoiKd1ftBwWIwVJ6aoLu6VBEVFJDPfewZmga4rzFsXz5kvAgS4Y&_nc_ht=scontent.fbud7-2.fna&oh=7a78e5c7f3a81e911a8b80e07506040c&oe=5E971BFB)

* **statisztika oldal** - itt megtekinthetjük a futó statisztikákat. (az alsó két gombbal emailt küldhetünk magunknak, ehhez az adatokat módosítanunk kell a config.ini fileban -> kulcs = érték)

![](https://scontent.fbud4-1.fna.fbcdn.net/v/t1.15752-9/82485406_1437645623070639_6984662484623818752_n.png?_nc_cat=100&_nc_oc=AQnmiQkjgt1lxAGUHyHckllnPu_GmcWhd44VA_6s7sEpYIA68eLSZGLxppIsbZPja48&_nc_ht=scontent.fbud4-1.fna&oh=c07f716eb9db4ba058b8e4888f17b725&oe=5E9A0E24)

