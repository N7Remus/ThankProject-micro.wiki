### Rasbperry Pi pin kiosztás:

![](https://www.jameco.com/Jameco/workshop/circuitnotes/raspberry_pi_circuit_note_fig2.jpg)

A gyro- illetve az iránytű szenzor i2c-n kommikál. Megtáplálásukhoz csatlakoztatnunk kell a VCC csatlakozásukat a raspberry 5V-os csatlakozójához, illetve a GND csatlakozójukat a raspberry valamely GND csatlakozójához.
Továbbá a SDA, illetve az SCL csatalkozókat párhuzamosan kössük össze:

![](http://www.raspberrypirobotics.com/wp-content/uploads/2018/01/Raspberry-pi-I2C-pins-600x349.png)

![](https://tutorials-raspberrypi.de/wp-content/uploads/GY-521_accelerometer_Gyroscope_Steckplatine-524x500.png)