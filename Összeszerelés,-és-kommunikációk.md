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
