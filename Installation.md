# Benötigte Hardware

* Raspberry Pi 3 oder neuer* -> [Hersteller Homepage](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)
* Micro SD Karte min. 2,7 GB

*getestet mit Raspberry 3B+, Treiber für andere Raspberry Versionen müssten aber im Image enthalten sein

# Vorbereitung

Laden Sie das Image von [Mega.nz](https://mega.nz/folder/aMsQmYiI#wA3YkpwC0eikdYVLwUACZg), entpacken es und übertragen es auf die Micro SD-Karte. Für das Formatieren der SD-Karte kann [SD Card Formatter](https://www.sdcard.org/downloads/formatter/) verwendet werden, für das Flashen des Image auf die SD-Karte wird [Etcher](https://www.balena.io/etcher/) empfohlen.

![SD Formatter](https://github.com/Glopsch/dashboard/blob/main/media/SD_Formatter.png) ![Etcher](https://github.com/Glopsch/dashboard/blob/main/media/Etcher.PNG)

# Installation

## Inbetriebnahme Raspberry-Server

Stecken Sie das Power-Kabel des Raspberry Pi ein und legen Sie die Micro-SD Karte ein. Verbinden Sie das Raspberry Pi via Kabel über USB oder über Wifi mit Ihrem Netzwerk ([Anleitung: Raspberry Pi mit Wifi verbinden](https://www.elektronik-kompendium.de/sites/raspberry-pi/1912221.htm)). 

## Änderung des Default-Password

Rufen Sie auf einem anderen mit Ihrem Netwerk verbundenen Gerät [http://dashboard](http://dashboard) über einen Browser auf. Sie sollten nun den folgenden Screen sehen:

![Anmeldebildschirm](https://github.com/Glopsch/dashboard/blob/main/media/Anmeldebildschirm.png)

Klicken Sie auf "Zur Ersteinrichtung". Nun sehen Sie folgenden Bildschirm: 

![Ersteinrichtung](https://github.com/Glopsch/dashboard/blob/main/media/Ersteinrichtung.png) 

Geben Sie nun unter "Initialpassword" _web-dashboard_ ein. Nun legen Sie ein eigenes Password für sich fest. Hier können Sie sich ein sicheres Password generieren: [Password-Generator](https://1password.com/de/password-generator/). Sie sind nun angemeldet und sehen das Dashboard. Ab sofort können Sie sich mit dem soeben von Ihnen festgelegten Password über den normalen Anmeldebildschirm einloggen.

Zur Orientierung auf der Website siehe auch [Website](https://github.com/Glopsch/dashboard/wiki/Website)