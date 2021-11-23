Bevor die Software / der Code getestet werden kann, muss der Adafruit Hat verlötet werden.

# Raspberry Pi aufsetzen
* [Raspberry Pi aufsetzen](https://www.elektronik-kompendium.de/sites/raspberry-pi/1906291.htm)
* [Adafruit-Blinka](https://pypi.org/project/Adafruit-Blinka/) auf Raspberry Pi systemweit installieren mit `sudo pip3 install Adafruit-Blinka`
* Circuit-Python auf Raspberry Pi systemweit installieren mit `sudo pip3 install adafruit-circuitpython-motorkit`

### Default Python Version umstellen
* Python Version abfragen mit `python --version`
* Die Datei .bashrc öffnen mit `nano ~/.bashrc`
* am Ende folgendes dazufügen `alias python='/usr/bin/python3'` und `alias pip=pip3`
* Mit `ctrl+o` speichern
* Mit `ctrl+x` schliessen
* Mit `source ~/.bashrc` aktualisieren und mit `python --version` kontrollieren
* [Quelle](https://learn.sparkfun.com/tutorials/python-programming-tutorial-getting-started-with-the-raspberry-pi/configure-your-pi)

# Externer Zugriff
* IP am Raspberry Pi abfragen mit `hostname -I`
* über ssh: `ssh pi@192.168.1.xxx`
* Verbindung beenden mit `$ ~.`



# Repository verwenden
* Abfragen, ob Git bereits installiert ist mit: `$ which git`
* Wenn nötig, [Github auf Pi installieren](https://geektechstuff.com/2019/09/09/introduction-to-github-raspberry-pi/)
### Navigieren [Ausführliche Anleitung](https://git-scm.com/book/de/v2/Git-Grundlagen-%C3%84nderungen-nachverfolgen-und-im-Repository-speichern)
* mit `$ cd` in das gewünschte Verzeichnis navigieren: `$ cd mein_ordner` 
* von dort aus, gewünschtes Repository holen: `$ git clone https://github.com/matthiasulrich/maschgraden`

## Aktualisierung von Lokal zu Github
Wenn auf der lokalen Arbeitsstation Änderungen am Code vorgenommen worden sind, sollen diese dem Repository hinzugefügt werden.
* mit `$ git add` Datei für den Commit vormerken, also zum Beispiel `$ git add README.md`
* mit `$ git status` wird die vorgemerkte Datei nun angezeigt.
* mit `$ git commit -m "Hier könnte Ihr Kommentar stehen"` einen Kommentar zu den Änderungen verfassen
* mit `$ git push` Änderungen hochladen

## Aktualisierung von Github zu Lokal
Mit dem Befehl `$ git pull` werden die Inhalte aus dem Repository heruntergeladen.

## Dateien löschen
* `$ git rm <Datei>`
* `$ git add <Datei>`
* `$ git commit -m "Kommentar"`
* `$git push`

# Python - erste Schritte
* Python-File über Kommandozeile ausführen mit `$ python filename.py`

# Terminal-Befehle
* `rm` - Remove
* `cd` - Change Directory
* `sudo` - Befehl als root ausführen

## Kleiner Spass für zwischendurch
* `$ alias bitte="sudo"`
* `$ bitte apt-get update`
* `$ bitte shutdown -h now`


# Motoren ansteuern
* [Adafruit HAT adressieren](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/stacking-hats)
* [Motoren ansteuern](https://learn.adafruit.com/adafruit-raspberry-pi-lesson-9-controlling-a-dc-motor)

![Raspberry Pi mit Adafruit Hat](http://www.ulrich.digital/maschgraden_fenster/raspberry_pi_Motor_Hat_iso_demo_03B_ORIG.jpg)

## Breadboard Schaltplan
![](https://www.smarthome-tricks.de/wp-content/uploads/2018/06/arduiono_breadboard.png)
![Breadboard](https://starthardware.org/wp-content/uploads/2014/10/4_2_breadboard1.png)

## Allgemeines zur Hardware
[Stacking Hats von Adafruit](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/stacking-hats)

![Stepper gross](http://www.ulrich.digital/files/g3d10131_gr_2.jpg)