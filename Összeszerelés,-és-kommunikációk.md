### Rasbperry Pi pin kiosztás:

![](https://www.jameco.com/Jameco/workshop/circuitnotes/raspberry_pi_circuit_note_fig2.jpg)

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
