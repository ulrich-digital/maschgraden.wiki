# Maschgraden-Schaufenster
![maeschge_02](https://user-images.githubusercontent.com/12305781/210803281-307efd4b-7e10-4a18-9d71-525f7774512b.jpg)
Die Beschreibung des Projektes findet sich [hier](https://ulrich.digital/maschgraden-fenster-2/).

Setup für Maschgraden-Schaufenster

### Anweisung an Schaufenster-Scheibe
"Klopfe an die Scheibe und wecke die Maschgraden auf"

## Recherche
https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi

## Hardware
### Raspberry Pi

### Motoren
Blätz:
* 3x Oberkörper-Aufrichter (Rumpf) | DSS-M15S ca. 15 kg/cm bei 5V
* 1x Oberarm-Heber | TowerPro MG959 ca. 30 kg/cm bei 5V
* 1x Hand-Dreher | DSS-M15S ca. 15 kg/cm bei 5V
* 1x Kopf-Dreher | DSS-M15S ca. 15 kg/cm bei 5V

Domino:
* 3x Oberkörper-Aufrichter (Rumpf)| DSS-M15S ca. 15 kg/cm bei 5V
* 1x Oberarm-Heber | TowerPro MG959 ca. 30 kg/cm bei 5V
* 1x Kopf-Dreher | DSS-M15S ca. 15 kg/cm bei 5V

![421585-1-800x800](https://user-images.githubusercontent.com/12305781/169220252-3abe7192-a5f8-441b-b17a-e433a9a6a81a.jpg)

[15Kg 270° Servo DSS-M15S mit Metallgetriebe](https://www.bastelgarage.ch/15kg-270-servo-dss-m15s-mit-metallgetriebe) ca. 15 kg/cm bei 5V

![5298-03](https://user-images.githubusercontent.com/12305781/169220314-57b9665c-e048-4fe3-8fc5-07b4643e0922.jpg)

[TowerPro MG959](https://www.adafruit.com/product/5298): ca. 30 kg/cm bei 5V

Minikit zur Ansteuerung der Servos (bis zu 16 Servos)
[Adafruit 16-Channel PWM / Servo HAT for Raspberry Pi - Mini Kit](https://www.adafruit.com/product/2327?gclid=CjwKCAiAiKuOBhBQEiwAId_sKy79LMdK-uE22Mh_uo42yFC1nTC_CjwAPtGaj9K9wa9SpzszTgzfZxoC768QAvD_BwE)

### Lautsprecher
* 1x Narrentanz

### Licht
* 3x Scheinwerfer im Fenster
* https://learn.adafruit.com/adafruit-stemma-non-latching-mini-relay
* 1 Licht bei Orangen-Ausgabe

***********************

### Know How Motoren:
* DC Motor -> Gleichstrommotor dreht kontinuierlich (Einsatz: Lüfter, Autoräder)<br>
* Servo Motor -> Servomotor dreht sich nicht frei und kontinuierlich, hat Drehbegrenzung (Einsatz: Roboterarmen, -beinen)<br>
* Stepper Motor -> Grundsätzlich wird der Schrittmotor eingesetzt, wenn Gegenstände – beispielsweise im Rahmen von automatisierten Prozessen – präzise platziert und ausgerichtet werden müssen. <br>

### Know How Drehmoment:
Drehmoment (M) = Kraft (F) • Hebellänge (s) <br>
1 N = 0.1 kg<br>
Online berechnen: [https://www.wolfgang-frank.eu/drehmoment.php](https://www.wolfgang-frank.eu/drehmoment.php)
Ausführlich: [http://www.minicles.de/physik/arbeitundleistung/hebel%20drehmoment.htm](http://www.minicles.de/physik/arbeitundleistung/hebel%20drehmoment.htm)<br>
[https://www.maschinenbau-wissen.de/skript3/mechanik/kinetik/285-flaschenzug-berechnen](https://www.maschinenbau-wissen.de/skript3/mechanik/kinetik/285-flaschenzug-berechnen)

### Gearbox / Transmission 
Gearbox: [https://www.youtube.com/watch?v=JrIalYyNCE0](https://www.youtube.com/watch?v=JrIalYyNCE0)<br>
Nema 17 mit Planetengetriebe: [https://www.omc-stepperonline.com/de/nema-17-schrittmotore-bipolar-l-48mm-w-getriebeubersetzung-14-1-planetengetriebe.html](https://www.omc-stepperonline.com/de/nema-17-schrittmotore-bipolar-l-48mm-w-getriebeubersetzung-14-1-planetengetriebe.html)

### Vorhandenes Material:
* 6x Stepper motor - NEMA-17 size - 200 steps/rev, 12V 350mA
* 1x Nema 17 Schrittmotor - 1.2A - 0,2Nm (Usongshine)
* 1x Joy-it Schrittmotor Nema17-04 0.45 Nm 1.5 A Wellen-Durchmesser: 4.5 mm 
* 1x Stepping Motor Sy-
* 1x DC+Stepper Motor HAT (2 Steppers, 1.2A per motor, 3A max) 
* 3x Rasperry Pi 3 Model B 
* 1x Large Enclosed Piezo Element w/Wires [https://www.adafruit.com/product/1739]

### Zusätzlich benötigtes Material:
* 1x Mini External USB Stereo Speaker / USB Powered Speakers / Aktivboxen über Klinke
* 1x Halbleiterrelais 230V
* 2x LED / Spots
* 1x Nachtischlampe 230V
* 6x Stepper motor - NEMA-17 size - 200 steps/rev, 12V 350mA [https://www.adafruit.com/product/324] (1 Reserve)
  Anstatt Stepper eher Servo Motoren verwenden : Standard Size - High Torque - Metal Gear Servo Drehmoment: 10 kg-cm [https://www.adafruit.com/product/1142]
* 6x DC+Stepper Motor HAT (2 Steppers, 1.2A per motor, 3A max) [https://www.adafruit.com/product/2348] (1 Reserve)
* 8x GPIO Stacking Header, Extra-long 2x20 Pins [https://www.adafruit.com/product/2223] (2 Reserve)

### Controlling Stepper Motors:
https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/using-stepper-motors

### Mechanik / Verbindungen / Gelenke / Material
* Plastic Pop Rivets for Cardboard Crafts: [https://www.adafruit.com/product/3821](https://www.adafruit.com/product/3821)
* Cardboard / Karton 
* Heissleim
* Japanmesser/Schere
* Packfüllmaterial
* Watte / Holzwolle

### Ähnliche Projekte:
How to make Skeleton head look at you w/ Raspberry Pi & OpenCV
https://www.youtube.com/watch?v=7m1dUC_UUts

### Katze mit Kopfdrehung (Zeitl. Aufwand: 1.5 Wochen):
https://learn.adafruit.com/wizzy-a-needle-felted-cat?embeds=allow

### Skelett, welches die Armee (1 Achse) und Kopf (2 Achsen) bewegt:
https://www.raspberry-pi-geek.de/ausgaben/rpg/2017/12/gruselspass-zu-halloween-mit-dem-raspi/

### Flying Mask mit Riemenscheibe/Umlenkrolle
[https://www.dfrobot.com/blog-540.html](https://www.dfrobot.com/blog-540.html)

### Walking Hand
[https://learn.adafruit.com/crawling-hand-with-CPX-and-MakeCode](https://learn.adafruit.com/crawling-hand-with-CPX-and-MakeCode)

### Bisher:
- Beschreibung Idee / Anforderung (vorhanden): zwei lebengrosse Maskeraden, die an einem Tisch sitzen und sich individuell bewegen
- Inventar und Sortierung vorhandene Hardware (siehe Adafruit Order List)
- Recherche zus. Hardware bei Adafruit (vorbehaltliche Bestellliste)
- Schema vorbehaltliche Bauteile: https://app.creately.com/diagram/ivbgEmYebxK/
- Robot Servo Metal gear [https://www.aliexpress.com/item/692954479.html]
- Recherche Flaschenzug: https://www.maschinenbau-wissen.de/skript3/mechanik/kinetik/285-flaschenzug-berechnen
- Test Ansteuerung Stepper Motor NEMA-17 mit Python-Script (Thonny: Python IDE)
- Test versch. Netzteile / Speisung mit 12V/1A (Fibration Motor) und 5V/0.65A
- Test Sensor (ausstehend) 

### Vorgehensweise/Projektbeschreibung:
- Recherche: vorhandene/mögliche Projekte (wie umgesetzt?, was verwendet? wieviel Zeit benötigt?, Kompetenzen/Wissen?)
- Übersichtsplan/Skizze mit Abmessungen, Detail: Mechanik/Konstruktion, Beschreibung der Bewegungen/Mechanik (Umlenkung/Getriebe/Kraftübertragung)
- Detailbeschreibung Bewegungsabläufe (Achsen, Hub/Drehung, Umlenkung, Drehmomente)
- Zeitplan (Soll/Haben/Fokus Was bis wann?)
- Inventar Material/vorh. Material
- Recherche Hardware (Motoren: Servo, Stepper, Drehmoment, Speisung), Komponenten, mögl. Umsetzung, Materialien
- Prüfung Umsetzung / Anforderungen, abschl. Klärung Bauteile, Materialien 
- Bauteilliste
- Materialbezug, Bestellung der nötigen Teile/Hardware (10 - 15 Tage)
- Bau Skelett, Trägerkonstruktion mit Hardware, Wireframing 
- Zusammenbau Hardware (Löten, Stecken, Verkabeln)
- Programmierung der einzelnen Ansteuerungen (Bewegungen)
- Test Mechanik und Bewegungen (Geschwindigkeit) einzeln
- Fehlerkorrekturen, Anpassungen Mechanik 
- Scripte aneinanderhängen/zusammenführen und gesamter Ablauf testen
- Einpacken, Überziehen des Skeletts, Ausstopfen/polstern

### Detailbeschreibung Bewegungsabläufe (Achsen, Hub/Drehung, Umlenkung, Drehmomente):
- Oberkörper Hebel 30 Grad, Hebel ca. 60 cm, Gewicht 2000g: M = r x F, M = 0.6m x 10 N -> 12Nm (
- Unterarm Hebel 45 Grad, Hebel ca. 35 cm, Gewicht 1000g -> 3.5Nm
- Handgelenk Drehung 90 Grad, Gewicht 300g
- Kopf Hebel 30 Grad ca. 20 cm, Gewicht 250g -> 0.5Nm
- Kopf Drehung 120 Grad, Gewicht 250g

### Bezugsquellen Hardware
* [https://www.adafruit.com/](https://www.adafruit.com/)
* [https://www.amazon.de/](https://www.amazon.de/)
* [https://www.bastelgarage.ch/](https://www.bastelgarage.ch/)
* [https://www.omc-stepperonline.com/](https://www.omc-stepperonline.com/)
* [https://www.architekturbedarf.de/](https://www.architekturbedarf.de/)
* [https://www.berrybase.ch/](https://www.berrybase.ch/)

### Knock / Vibration Sensor 
* Interfacing Knock Sensor Module KY-031 in Raspberry Pi:
  [https://iot-guider.com/raspberrypi/interfacing-knock-sensor-module-ky-031-raspberry-pi/](https://iot-guider.com/raspberrypi/interfacing-knock-sensor-module-ky-031-raspberry-pi/)
* Interfacing Vibration Switch Module KY-002 in Raspberry Pi [https://iot-guider.com/raspberrypi/vibration-switch-module-ky-002-in-raspberry-pi/](https://iot-guider.com/raspberrypi/vibration-switch-module-ky-002-in-raspberry-pi/)
* [https://sensorkit.joy-it.net/de/sensors/ky-002](https://sensorkit.joy-it.net/de/sensors/ky-002)
* [https://tutorials-raspberrypi.de/raspberry-pi-mcp3008-analoge-signale-auslesen/](https://tutorials-raspberrypi.de/raspberry-pi-mcp3008-analoge-signale-auslesen/)
* [http://www.piddlerintheroot.com/vibration-sensor/](http://www.piddlerintheroot.com/vibration-sensor/)

### Raspberry Pi: Control Relay switch via GPIO SETUP
* [https://www.youtube.com/watch?v=a394nmfRlbg](https://www.youtube.com/watch?v=a394nmfRlbg)
* Adafruit Power Relay FeatherWing [https://learn.adafruit.com/adafruit-power-relay-featherwing](https://learn.adafruit.com/adafruit-power-relay-featherwing)
* Basic tutorial of how to setup a 5V Relay with the Raspberry Pi. [http://www.piddlerintheroot.com/5v-relay/](http://www.piddlerintheroot.com/5v-relay/)
* Der Aufbau ist sehr einfach, da alle Pins beschriftet sind. Links (GND) kommt auf Pin 6 des Pi (GND), der rechte Pin (VCC) kommt auf 3V3 (Pin 1) des Pis. Je nachdem, wie viele der Relais Sie steuern möchten, müssen Sie eine entsprechende Anzahl von GPIOs an die IN-Pins anschließen. Es wird empfohlen einen kleinen Widerstand zwischen Pi und Relais zu setzen, ist aber bei 3V3 nicht zwingend notwendig.
Stellt man 5V statt 3,3V auf VCC, sollte man unbedingt je einen Widerstand (~ 1kΩ) zwischen die GPIOs und die IN-Pins legen.
* Auf der anderen Seite befinden sich an jedem Relais 3 Anschlüsse (siehe Bild unten): Je nachdem ob am IN-Pin ein LOW (0V) oder HIGH (3,3V oder 5V) anliegt wird entweder der Schalter zwischen Mitte und rechts, oder Open center und links. Wenn Sie alle 3 Pins beschalten, können Sie das Relais als eine Art Schalter verwenden, links oder rechts frei lassen hat die Wirkung eines Ein-/Ausschalters. Wo VCC oder Masse angeschlossen sind (Mitte oder rechts/links) spielt keine Rolle.
* Wer Geräte mit hohen Spannungen anschließen möchte, sollte entweder genau wissen was er tut oder einen Elektriker fragen! 230V sind lebensgefährlich. Achten Sie besonders auf die Spezifikationen des Relais und nehmen Sie nach Möglichkeit keine zwielichtigen Teile aus China (was im Low-Power-Bereich egal ist, aber bei höheren Spannungen sollte man etwas mehr ausgeben und bewährte Produkte nehmen). Für Schäden übernehme ich keine Haftung!
* [https://tutorials-raspberrypi.com/raspberry-pi-control-relay-switch-via-gpio/](https://tutorials-raspberrypi.com/raspberry-pi-control-relay-switch-via-gpio/)

### Stacking HATs & Addressing the HATs
[https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/stacking-hats](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/stacking-hats)
* Board 0: Address = 0x60 Offset = binary 0000 (no jumpers required)
* Board 1: Address = 0x61 Offset = binary 0001 (bridge A0)
* Board 2: Address = 0x62 Offset = binary 0010 (bridge A1, the one above A0)
* Board 3: Address = 0x63 Offset = binary 0011 (bridge A0 & A1, two bottom jumpers)
* Board 4: Address = 0x64 Offset = binary 0100 (bridge A2, middle jumper)

![raspberry_pi_oneservo](https://user-images.githubusercontent.com/12305781/169220445-454b37ff-c06e-43e0-aebd-ae9a09d40a63.jpg)

# Raspberry Pi Belegung GPIO
[https://www.elektronik-kompendium.de/sites/raspberry-pi/1907101.htm](https://www.elektronik-kompendium.de/sites/raspberry-pi/1907101.htm)

### Datei Ablage NAS
* SD Karte Abbild Raspberry Pi
* \\ulrichdigital\Dateiablage\Aktuelle Projekte\Maschgraden-Schaufenster


### Tests
* 2 Steppers vor- und rückwärts: [https://github.com/matthiasulrich/maschgraden/blob/main/stepper.py](https://github.com/matthiasulrich/maschgraden/blob/main/stepper.py)
* Relais ein- und ausschalten: [https://github.com/matthiasulrich/maschgraden/blob/main/relais.py](https://github.com/matthiasulrich/maschgraden/blob/main/relais.py)

### Raspi vorbereiten
* Raspi aktualisieren: [https://helpdeskgeek.com/how-to/how-to-update-raspberry-pi/](https://helpdeskgeek.com/how-to/how-to-update-raspberry-pi/)
* Enable I2C Interface on the Raspberry Pi: [https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/]
(https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/)
* Installing Kernel Support (with Raspi-Config): [https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-spi](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-spi)
* Python Installation of MotorKit Library: [https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/installing-software](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/installing-software)

### Python
* [https://pythonexamples.org/](https://pythonexamples.org/)
* [https://www.python-lernen.de/](https://www.python-lernen.de/)
* A Python module to control the GPIO on a Raspberry Pi: [https://sourceforge.net/p/raspberry-gpio-python/wiki/Inputs/](https://sourceforge.net/p/raspberry-gpio-python/wiki/Inputs/)

### Seeed Wiki
* [https://wiki.seeedstudio.com/](https://wiki.seeedstudio.com/)

### Seeed Grove Base Hat for Raspberry Pi
* [https://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi/#installation](https://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi/#installation)

### Seeed Grove - Piezo Vibration Sensor (SW-420)
* [https://wiki.seeedstudio.com/Grove-Vibration_Sensor_SW-420/](https://wiki.seeedstudio.com/Grove-Vibration_Sensor_SW-420/)
* Potenziometer einstellen: je kleiner die Spannung zwischen 6 (GND) und 7 (Vsen), je höher die Sensibilität des Sensors

<img width="659" alt="SW-420_Potenziometer_einstellen" src="https://user-images.githubusercontent.com/12305781/169220560-95f20688-4840-43bd-8bb2-f3e8dbca0302.png">

* Wenn das Modul stabil ist, wird der Schaltkreis eingeschaltet und der Ausgang ist hoch (HIGH). Wenn eine Bewegung oder Vibration auftritt, wird der Stromkreis kurz unterbrochen und der Ausgang ist niedrig (LOW).

### KY-031, Klopfsensor Modul
* [https://sensorkit.joy-it.net/de/sensors/ky-031](https://sensorkit.joy-it.net/de/sensors/ky-031)

### Sound-Sensor (berrybase)
* [https://www.instructables.com/Sound-Sensor-Raspberry-Pi/](https://www.instructables.com/Sound-Sensor-Raspberry-Pi/)

### Linux Pi
* sudo pcmanfm (Dateimanager als root öffnen)
* i2cdetect -y 1 (angeschlosse Devices anzeigen)<br /> 
  mehr unter: [http://www.netzmafia.de/skripten/hardware/RasPi/RasPi_I2C.html](http://www.netzmafia.de/skripten/hardware/RasPi/RasPi_I2C.html)
* Autorun Python Script Raspberry Pi: [https://www.raspberrypi-spy.co.uk/2015/02/how-to-autorun-a-python-script-on-raspberry-pi-boot/](https://www.raspberrypi-spy.co.uk/2015/02/how-to-autorun-a-python-script-on-raspberry-pi-boot/)
* Benutzer und Passwort SD-Karte: hallovelo21
* Bildschirmauflösung PI wechseln unter: /boot/config.txt -> 
framebuffer_width=1920
framebuffer_height=1080
* Auszuführende Python-Datei: /home/pi/latest.py

### Remote access with Pi
* Download VNC Viewer: [https://www.realvnc.com/de/connect/download/viewer/windows/](https://www.realvnc.com/de/connect/download/viewer/windows/)
* Download PuTTY SSH-Client: [https://www.putty.org/](https://www.putty.org/) 

### Recap
* Wenig Erfahrung, resp. nur Grundkenntnisse in Elektronik und Motorentechnik -> Erarbeitung Grundkenntnisse -> Zuziehen von einer Fachperson
* Dokumentationsgrad, resp. Beispiele bei Adafruit betreffend Ansteuerung Servo-Motoren über Servo Hat eher rudimentär. 
* Verschiedene Bibliotheken betreffend Ansteuerung Motoren -> allenfalls andere Bibliothek für die Motorensteuerung als bestehende verwenden
* Messung der Spannung, resp. der Leistungsaufnahme der Motoren (Allenfalls Oszilloskop zur Fehlersuche anstatt Multimeter verwenden)
* Dimensionierung, Auslegung der Motoren (Drehmoment) erst nach Kenntnisse der Kräfte (Drehmomente) festlegen
* Servomotoren, wie Stepper verwenden
* Problem der Fehlersuche (Oszilloskop) -> Spannungsabfall wird durch was hervorgerufen? Lösungsansatz: 1. Netzteil mit mehr Leistung verwenden (5/6V mit > 10 A), 2. Kondensator für die Bufferung (min. 1000mF)
* Positionierung Servo, resp. Nullung/Reset Winkel (Speicherung des Nullpunkts) -> zusätzliche Recherche
* Statische IP-Adresse für Raspberry (anstatt dynamische) vergeben
* Servo-Hat: Cache/Memory Effekt?
* Zus. Recherche -> Motoren abschalten

### Kleinere Fehler bzw. mögliche Optimierungen
* Bei den Armen liegt das Ellbogen-Scharnier unten, dies klemmt den Stoff unschön ein. Evtl. Armen neu konstruieren mit Scharnier möglichst oben.
* Audio: Beginnt manchmal noch mit 1-2 Takten mitten des Narrentanzes, kurze Pause, dann von Beginn weg…
* Blätz-Hebe-Arm verliert manchmal Torque
* Easing-Effekt bei Bewegungen wäre noch nice.
* VNC/Thonny-Editor/Sevo-Hat/Raspberry Zwischenspeicher-Problematik (Cash) 

## Aufbau Bühnenbild

![IMG_6024](https://user-images.githubusercontent.com/12305781/210801139-b559a38f-6cd4-4c6f-a500-8dd73f9494a1.jpg)
![IMG_6025](https://user-images.githubusercontent.com/12305781/210801152-5a09bb9e-ef29-4b13-8137-32824c696b20.jpg)
![IMG_6026](https://user-images.githubusercontent.com/12305781/210801161-08498948-ab80-4642-a041-8564c907f0b3.jpg)
