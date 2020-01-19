```python

# képmanipuláló modulok
from imutils.video import VideoStream
import imutils
import cv2
# webszerver
from flask import Response
from flask import Flask
from flask import render_template
from flask import request
# paraméterek, illesztőkhöz való modulok
import threading
import argparse
import datetime
import math
import time
import os.path
import Adafruit_DHT
import datetime
# levélküldő modulok
import smtplib, ssl
import configparser
from email.mime.text import MIMEText
from email.mime.image import MIMEImage
from email.mime.multipart import MIMEMultipart
```
### A **Fejlesztéshez:**

Modulok telepítése 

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

# Hálózat konfigurálás 

Terminálból való telepítés:

* A **raspi-config** a raspberry pi operációs rendszerének egy előre telepített terminálból futtatható parancsa.

```bash 
sudo raspi-config
```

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

### fontos hogy a hálózat erőssége nagyban befolyásolja a válaszidőt!!!
Ha ezek a lépések megtörténtek töltsük le a git repó-t:

```bash
git clone https://github.com/N7Remus/ThankProject-micro
```

A könyvtár felépítése a következő:

* v4.1 könyvtár tartalmazza a futtatáshoz szügséges fileokat.
* docs régebbi vázlatszerű dokumentáció
* OLD-files a projekt régebbi változatai, rengeteg kód több különböző implementációs forma

# Érdekesség a régebbi verziókról

A Flask-ra azután esett a választásunk, hogy kipróbáltuk a python pár HTTP-szerver modulját, ezek hátránya a gpio modulokkal történő anomáliák voltak.

* pl: nem működött a pwm időszakosan
* A több szálon való futtatás miatt összeburult a webszerver.
* A globális változók állapotai megváltoztak valami hibás rendszerhívás miatt, ezt a raspberry fórumokon már 1-2 éve próbálják javítani. (Threading, process, és pool modulokkal teszteltünk)

# Flask

A flask modul egy viszonylag új python modul, melynek lényege az egyszerű webes kiszolgálás.

Alapvető működése a következő
```python
@app.route("/") # definiálunk egy html kérést
def index(): # definiálunk hozzá egy függvényt, amely ezt a kérést kiszolgálja 
    # return the rendered template
    # return render_template("index.html")
    # return render_template("joystick.html")
    # visszaadja a render sablont           //new
    return render_template("index.html") # válaszolunk a kérésre a flask modul valamely beépített függvényével.
```

* a saved data könyvtár logokat tárol a futás közben lementett értékekről
* a template könyvtár html fileokat szolgál, amiket a felhasználó megtekinthet és használhat
* a főkönyvtárban (v4.1) találhatóak .js kiterjesztésű fileok, melyeket a böngésző lekér a html oldalakhoz 

Ha bővíteni szeretnénk akkor ide helyezzüka fileokat, a script .js .css és .html kiterjesztésű fileokat enged megnyitni.

* a config.ini a főbb beállításokat tartalmazza
```python
[EMAIL]
Email_user = tankdatatest@gmail.com
Email_password = passwd
```

Ezeket az értékeket a configprase modullal vesszük át a későbbiekben.

* a tank.py a program szíve, ebbe van a webszerver és az összes függvényhívás is.

A tank.py argumentumokat vár, melyeket az argprase modullal veszünk át.

* -i ipcím, amin a script figyel pl : -i 0.0.0.0
* -o port, amin a webszerver figyel pl : -o 9000

Ebben a fileban megtalálható az összes szenzor kódja.
példák:

distance() függvény, amely meghívja a HC-SR04 modul kódját majd frissíti a dist globális változót.

angle() függvény amely frissíti a szöget, ez a heading_angle változót frissíti.

Ezek a függvények a threading modul segítségével párhuzamosan futnak a szerverrel, ezzel is csökkentve a válaszidőt.

Ezek tipikus elvevezése a mySensor... class lett, melynek run fügvényébe vannak meghívva.
```python
class mySensors(threading.Thread):
    def __init__(self):
        threading.Thread.__init__(self)
        self.board = 1

    def run(self):
        while True:
            distance()
            time.sleep(1)
            save_data("distance", dist)
        pass
sensors = mySensors()

sensors.start()
```

A fő thread a flask modulban fut - ez **app** néven fut



