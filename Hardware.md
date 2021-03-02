# Hardware
* Raspberry Pi
* [Motor Hat by Adafruit](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi)
* Sensor (Distanz, Erschütterung oder Helligkeit)
* 6 Motoren (Servo oder ...)

## Hardware-Topologie
### Variante 1
* IN
  * Sensor
* OUT
  * Licht
  * M1 > Alle Bewegungen bei M1 werden mechanisch gelöst
  * M2 > Alle Bewegungen bei M2 werden mechanisch gelöst

### Variante 2
* IN:
  * Sensor
* OUT:
  * Licht
  * M1 koerper_aufrichten
  * M1 kopf_dreher
  * M1 arm_heber
  * M2 koerper_aufrichten
  * M2 kopf_dreher
  * M2 arm_heber