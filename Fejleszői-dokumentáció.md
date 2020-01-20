![](https://scontent.fbud7-1.fna.fbcdn.net/v/t1.15752-9/82432396_2683320295117811_1682258743321952256_n.jpg?_nc_cat=101&_nc_oc=AQmcthV6KCQKb2QyCTu6k8IEz0voihrXNTzyjL0RvogyhrypU2r_TjK78ieMNe-AmqU&_nc_ht=scontent.fbud7-1.fna&oh=9b7269b00254655ba8578891089e79e2&oe=5E9ED3FE)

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

## A modulok főbb működése:
# Összeszerelés, és kommunikációk

### Rasbperry Pi pin kiosztás:

![](https://www.jameco.com/Jameco/workshop/circuitnotes/raspberry_pi_circuit_note_fig2.jpg)


# Raspberry python gpio kezelés
Alapvető gpio kezelés
```python
import time                   ## Az idözítéshez szükséges library importálása 
import RPi.GPIO as GPIO       ## A GPIO portot kezelő library importálása
GPIO.setmode(GPIO.BCM)      ## Tüske számozási mód beállítása
GPIO.setup(33, GPIO.OUT)      ## A 33-as tüske beállítása kimenetnek
while True:                   ## ciklus indítása
  GPIO.output(33,True)  ## Led bekapcsolása
  time.sleep(1)         ## 1 másodperc várakozás
  GPIO.output(33,False) ## Led kikapcsolása
  time.sleep(1)         ## 1 másodperc várakozás
```
RPi.GPIO könyvtár csak raspberry és hozzá hasonló boardok esetében telepíthető, így amint ez implementálva van nem tesztelhető asztali számítógép vagy laptoppal, mivel a modulokat nem tudjuk majd importálni/inicializálni.
Személy szerint mi a BCM módot használjuk, a különböző borard címzések a kód pinjeinek átírását követelik.

# PWM

![](http://www.malnasuli.hu/wp-content/uploads/2018/08/pwm_pelda.png)


A következő példában a pwm-mel több állapotot váltunk egy képzeletbeli szervomotoron (bár a működésben mi nem szervomotort használunk, mivel a pontosság nem szempont, de a módszer azonos).

A pwm impulzusai alapján visszafogható a bridge nyitásának sűrűsége, ezzel a sebesség állítható.

```python
# micro-servo teszt-1 program
# szükséges library-k importálása
import RPi.GPIO as GPIO
import time
#GPIO számozás beállítása
GPIO.setmode (GPIO.BOARD)
#12-es tüske beállítása kimenetnek 
GPIO.setup (12, GPIO.OUT)
#PWM frekvencia beállít
p = GPIO.PWM(12,50)
#alaphelyzet
p.start(0)
dc1 = 7.5
dc2 = 2.5
dc3 = 12.5
try:
    while True:
        p.ChangeDutyCycle(dc1) #90 fok
        time.sleep(1)
        p.ChangeDutyCycle(dc2) #0 fok
        time.sleep(1)
        p.ChangeDutyCycle(dc3) #180 fok
        time.sleep(1)
except KeyboardInterrupt:
    p.stop()
    GPIO.cleanup()
```

# I2C kommunikáció 

I2C kommunikáció: az I2C egy 7 bites bus, ez azt jelenti, hogy legfeljebb 127 eszközt/modult tud címezni.

![](https://image.jimcdn.com/app/cms/image/transf/dimension=729x10000:format=png/path/s9044904ce8b43c5c/image/ibbe801ea0e6b8ab5/version/1505721709/image.png)

![](https://image.jimcdn.com/app/cms/image/transf/dimension=880x10000:format=png/path/s9044904ce8b43c5c/image/i9f339107a225d767/version/1505720863/image.png)

A raspberry-n a i2cdetect parancsal térképezhetjük fel az ezközöket.

![](https://i.imgur.com/GEpds2N.png)

# Gyro

A gyro- illetve az iránytű szenzor i2c-n kommikál. Megtáplálásukhoz csatlakoztatnunk kell a VCC csatlakozásukat a raspberry 5V-os csatlakozójához, illetve a GND csatlakozójukat a raspberry valamely GND csatlakozójához.
Továbbá a SDA, illetve az SCL csatalkozókat párhuzamosan kössük össze:

![](http://www.raspberrypirobotics.com/wp-content/uploads/2018/01/Raspberry-pi-I2C-pins-600x349.png)

![](https://tutorials-raspberrypi.de/wp-content/uploads/GY-521_accelerometer_Gyroscope_Steckplatine-524x500.png)

Ezen szenzorok címzése és használata kissé komplikáltabb:

```python

# some MPU6050 Registers and their Address
Device_Address_MPU = 0x1e  # HMC5883L magnetometer device address

PWR_MGMT_1 = 0x6B
SMPLRT_DIV = 0x19
CONFIG = 0x1A
GYRO_CONFIG = 0x1B
INT_ENABLE = 0x38
ACCEL_XOUT_H = 0x3B
ACCEL_YOUT_H = 0x3D
ACCEL_ZOUT_H = 0x3F
GYRO_XOUT_H = 0x43
GYRO_YOUT_H = 0x45
GYRO_ZOUT_H = 0x47

Ax = 0
Ay = 0
Az = 0

Gx = 0
Gy = 0
Gz = 0


def MPU_Init():
    # write to sample rate register
    bus.write_byte_data(Device_Address, SMPLRT_DIV, 7)

    # Write to power management register
    bus.write_byte_data(Device_Address, PWR_MGMT_1, 1)

    # Write to Configuration register
    bus.write_byte_data(Device_Address, CONFIG, 0)

    # Write to Gyro configuration register
    bus.write_byte_data(Device_Address, GYRO_CONFIG, 24)

    # Write to interrupt enable register
    bus.write_byte_data(Device_Address, INT_ENABLE, 1)


def read_raw_data(addr):
    # Accelero and Gyro value are 16-bit
    high = bus.read_byte_data(Device_Address, addr)
    low = bus.read_byte_data(Device_Address, addr + 1)

    # concatenate higher and lower value
    value = ((high << 8) | low)

    # to get signed value from mpu6050
    if (value > 32768):
        value = value - 65536
    return value


def gyro():
    global Ax, Ay, Az, Gx, Gy, Gz
    # Read Accelerometer raw value
    # A gyorsulásmérő nyers adatainak beolvasása            //new
    acc_x = read_raw_data(ACCEL_XOUT_H)
    acc_y = read_raw_data(ACCEL_YOUT_H)
    acc_z = read_raw_data(ACCEL_ZOUT_H)

    # Read Gyroscope raw value
    # A giroszkóp nyers adatainak beolvasása            //new
    gyro_x = read_raw_data(GYRO_XOUT_H)
    gyro_y = read_raw_data(GYRO_YOUT_H)
    gyro_z = read_raw_data(GYRO_ZOUT_H)

    # Full scale range +/- 250 degree/C as per sensitivity scale factor
    # A teljes mérési tartománya +- 250 °C érzékenységi skála tényezőnként          //new
    Ax = acc_x / 16384.0
    Ay = acc_y / 16384.0
    Az = acc_z / 16384.0

    Gx = gyro_x / 131.0
    Gy = gyro_y / 131.0
    Gz = gyro_z / 131.0
    print("Gx=%.2f" % Gx, u'\u00b0' + "/s", "\tGy=%.2f" % Gy, u'\u00b0' + "/s", "\tGz=%.2f" % Gz, u'\u00b0' + "/s",
          "\tAx=%.2f g" % Ax, "\tAy=%.2f g" % Ay, "\tAz=%.2f g" % Az)


bus = smbus.SMBus(1)  # or bus = smbus.SMBus(0) for older version boards
Device_Address = 0x68  # MPU6050 device address
MPU_Init()

```

A kód alacsony szintű smbus kommunikációra épül. A gyro függvényben találtakat egy német fórumon találtam, majd a későbbiekben egy angol fórumon is megjelent egy változata, ezt módosítva jutottunk el a jelenlegi verzióhoz.

A DHT11 szenzor bekötése sem bonyolultabb a VCC  csatlakozóját csatlakoztassuk tápra, GND csatlakozóját csatlakoztassuk a raspberry földjére. Adatpinnek a BCM kiosztás szerinti 17-es pint választottam.

![](https://camo.githubusercontent.com/b4096b079514cae6c9f3d97720927ef6a993892d/68747470733a2f2f636f6d706f6e656e74733130312e636f6d2f73697465732f64656661756c742f66696c65732f636f6d706f6e656e745f70696e2f444854313125453225383025393354656d70657261747572652d53656e736f722d50696e6f75742e6a7067)

![](https://iotdesignpro.com/sites/default/files/inline-images/Circuit-Diagram-for-Sending-DHT11-Sensor-Data-to-IBM-Watson-Cloud-Platform-using-Raspberry-Pi.png)

```python
def DHT11_read():
  # Érzékelő típusának beállítása : DHT11,DHT22 vagy AM2302
    # A szenzorunk a következő GPIO-ra van kötve:
    global temp, hum
    gpio = 17

    # Ha a read_retry eljárást használjuk. Akkor akár 15x is megpróbálja kiolvasni az érzékelőből az adatot (és minden olvasás előtt 2 másodpercet vár).
    # humidity, temperature = Adafruit_DHT.read_retry(Adafruit_DHT.DHT11, gpio)
    humidity, temperature = Adafruit_DHT.read(Adafruit_DHT.DHT11, gpio)
    # A DHT11 kiolvasása nagyon érzékeny az időzítésre és a Pi alkalmanként
    # nem tud helyes értéket kiolvasni. Ezért megnézzük, hogy helyesek-e a kiolvasott értékek.
    if humidity is not None and temperature is not None:
        temp = temperature # hőmérséklet
        hum = humidity # páratartalom
    else:
        return "", ""

```


A  hc-sr04 szenzor esetében
```python
VCC = 5v
GND = GND
GPIO_TRIGGER = 23 pin
GPIO_ECHO = 24 pin
```

![](https://stevieb9.github.io/rpi-hcsr04/hcsr04.png)

![](http://www.malnasuli.hu/wp-content/uploads/2018/07/Interfacing-Raspberry-Pi-with-HC-SR04.jpg)

```python
def distance():
    global dist # globális változó a távolság számára
    # set Trigger to HIGH
    GPIO.output(GPIO_TRIGGER, True)

    # set Trigger after 0.01ms to LOW
    time.sleep(0.00001)
    GPIO.output(GPIO_TRIGGER, False)

    StartTime = time.time()
    StopTime = time.time()

    # save StartTime
    # kezdési idő elmentése         //new
    while GPIO.input(GPIO_ECHO) == 0:
        StartTime = time.time()

    # save time of arrival
    # érkezési idő elmentése            //new
    while GPIO.input(GPIO_ECHO) == 1:
        StopTime = time.time()

    # time difference between start and arrival
    # időkülönbség indulás és érkezés között            //new
    TimeElapsed = StopTime - StartTime
    # multiply with the sonic speed (34300 cm/s)
    # szorzás a szonikus sebességgel (34300 cm/s)           //new
    # and divide by 2, because there and back
    # és osztás kettővel az oda vissza út miatt         //new
    distance = (TimeElapsed * 34300) / 2

    dist = int(distance)


```

A fentiek alapján a távolság a következő egyenlettel számíthatjuk ki:

![](http://www.malnasuli.hu/wp-content/uploads/2018/07/keplet_s.png)

a mi esetünkben:

![](http://www.malnasuli.hu/wp-content/uploads/2018/07/keplet_s_tof.png)

Az előbbiekből látható, hogy a pontos távolságméréshez két érték precíz ismeretére van szükségünk:

A hang terjedési sebessége az adott közegben és a kisugárzás és a vétel között eltelt pontos időre.


A motor vezérlése egy L298N h bridge modul segítségével történik:

![](https://www.electronicshub.org/wp-content/uploads/2018/02/Raspberry-Pi-L298N-Motor-Driver-Module-Imterface-Circuit.jpg)

![](https://howtomechatronics.com/wp-content/uploads/2017/08/L298N-Block-Diagram-Current-Flow-How-It-Works.png)

Hasznos ismeretek : http://www.mogi.bme.hu/letoltes/FINOMMECHANIKAI%20&%20M%C3%89R%C3%89STECHNIKAI%20T%C3%81RGYAK/AKTU%C3%81TORTECHNIKA/El%C5%91ad%C3%A1s%20seg%C3%A9dlet/seg%C3%A9dlet1.pdf

# Flask

A webes kommunikáció Flask modul segítségével történik.
A Flask egy könnyű WSGI webalkalmazási keret. Úgy tervezték, hogy az indulás gyors és egyszerű legyen, lehetővé téve a komplex alkalmazások méretezését. A Werkzeug és a Jinja körüli egyszerű wrapperként/csomagolóként kezdődött, és a Python egyik legkedveltebb webalkalmazási keretévé vált.

```python
from flask import Flask, escape, request

app = Flask(__name__)

@app.route('/')  # itt definiáljuk az url erlérését 
def hello(): # itt a hozzá tartózó funkciót
    name = request.args.get("name", "World") # átveszünk egy paramétert 
    return f'Hello, {escape(name)}!' # majd visszaadjuk
```

# Párhuzamosítás 

```python
class mySensors(threading.Thread):
    def __init__(self):
        threading.Thread.__init__(self)
        self.board = 1

    def run(self):
        while True:
            distance() # függvényhívás a távolság meghatározás miatt
            gyro() # gyro adatok frissítése
            time.sleep(1)
            DHT11_read() # hőmérséklet
            time.sleep(1)
        pass


sensors = mySensors()
sensors.start()

```

A párhuzamosítás a Flask modul mellett szügséges, mivel a szenzorok olvasásának lefutási ideje belassítaná, illetve használhatatlanná tenné a webes kiszolgálást.



