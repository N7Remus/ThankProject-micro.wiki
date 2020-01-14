# Raspberry python gpio kezelés
Alapvető gpio kezelés
```python
import time                   ## Az idözítéshez szükséges library importálása 
import RPi.GPIO as GPIO       ## A GPIO portot kezelő library importálása
GPIO.setmode(GPIO.BOARD)      ## Tüske számozási mód beállítása
GPIO.setup(33, GPIO.OUT)      ## A 33-as tüske beállítása kimenetnek
while True:                   ## ciklus indítása
  GPIO.output(33,True)  ## Led bekapcsolása
  time.sleep(1)         ## 1 másodperc várakozás
  GPIO.output(33,False) ## Led kikapcsolása
  time.sleep(1)         ## 1 másodperc várakozás
```