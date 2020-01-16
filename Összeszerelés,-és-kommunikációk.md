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

A következő példában a pwm-el több állapotot váltunk egy képzeletbeli szervomotoron(, bár a működésben mi nem szervó motrot használunk, mivel a pontosság nem létszügség - a módszer azonos ).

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

I2C kommunikáció 
Az I2C egy 7 bites bus ez azt jelenti, hogy legfeljebb 127 szolgát(al ezközt/modult) tud címezni."

![](https://image.jimcdn.com/app/cms/image/transf/dimension=729x10000:format=png/path/s9044904ce8b43c5c/image/ibbe801ea0e6b8ab5/version/1505721709/image.png)

![](https://image.jimcdn.com/app/cms/image/transf/dimension=880x10000:format=png/path/s9044904ce8b43c5c/image/i9f339107a225d767/version/1505720863/image.png)

A raspberry-n a i2cdetect parancsal térképezhetjük fel az ezközöket.

![](https://i.imgur.com/GEpds2N.png)

A gyro- illetve az iránytű szenzor i2c-n kommikál. Megtáplálásukhoz csatlakoztatnunk kell a VCC csatlakozásukat a raspberry 5V-os csatlakozójához, illetve a GND csatlakozójukat a raspberry valamely GND csatlakozójához.
Továbbá a SDA, illetve az SCL csatalkozókat párhuzamosan kössük össze:

![](http://www.raspberrypirobotics.com/wp-content/uploads/2018/01/Raspberry-pi-I2C-pins-600x349.png)

![](https://tutorials-raspberrypi.de/wp-content/uploads/GY-521_accelerometer_Gyroscope_Steckplatine-524x500.png)

A DHT11 szenzor bekötése sem bonyolultabb a VCC  csatlakozóját csatlakoztassuk tápra, GND csatlakozóját csatlakoztassuk a raspberry földjére. Adatpinnek a BCM kiosztás szerinti 17-es pint választottam.

![](https://camo.githubusercontent.com/b4096b079514cae6c9f3d97720927ef6a993892d/68747470733a2f2f636f6d706f6e656e74733130312e636f6d2f73697465732f64656661756c742f66696c65732f636f6d706f6e656e745f70696e2f444854313125453225383025393354656d70657261747572652d53656e736f722d50696e6f75742e6a7067)

![](https://iotdesignpro.com/sites/default/files/inline-images/Circuit-Diagram-for-Sending-DHT11-Sensor-Data-to-IBM-Watson-Cloud-Platform-using-Raspberry-Pi.png)

A  hc-sr04 szenzor esetében
```python
VCC = 5v
GND = GND
GPIO_TRIGGER = 23 pin
GPIO_ECHO = 24 pin
```

![](https://stevieb9.github.io/rpi-hcsr04/hcsr04.png)

![](http://www.malnasuli.hu/wp-content/uploads/2018/07/Interfacing-Raspberry-Pi-with-HC-SR04.jpg)

A fentiek alapján a távolság a következő egyenlettel számíthatjuk ki:

![](http://www.malnasuli.hu/wp-content/uploads/2018/07/keplet_s.png)

a mi esetünkben:

![](http://www.malnasuli.hu/wp-content/uploads/2018/07/keplet_s_tof.png)

Az előbbiekből látható, hogy a pontos távolságméréshez két érték precíz ismeretére van szükségünk:

A hang terjedési sebessége az adott közegben és a kisugárzás és a vétel között eltelt pontos időre.


A motor vezérlése egy L298N h bridge modul segítségével történik:

![](https://www.electronicshub.org/wp-content/uploads/2018/02/Raspberry-Pi-L298N-Motor-Driver-Module-Imterface-Circuit.jpg)

![](https://howtomechatronics.com/wp-content/uploads/2017/08/L298N-Block-Diagram-Current-Flow-How-It-Works.png)
