# Benötigte Hardware

* Raspberry Pi 2 oder neuer* -> [Hersteller Homepage](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/)
* Micro SD Karte min. 4 GB
* Ethernet Kabel

*getestet mit Raspberry 3B+, Treiber für andere Raspberry Versionen sind im Image enthalten sein

# Vorbereitung

Laden Sie das Image von [Mega.nz](https://mega.nz/folder/aMsQmYiI#wA3YkpwC0eikdYVLwUACZg), entpacken es mit einem Zip Programm (z.B [7-Zip](https://www.7-zip.de/)) und übertragen es auf die Micro SD-Karte. Für das Formatieren der SD-Karte kann [SD Card Formatter](https://www.sdcard.org/downloads/formatter/) verwendet werden, für das Flashen des Image auf die SD-Karte wird [Etcher](https://www.balena.io/etcher/) empfohlen. Für beide Vorgänge kann auch der [Win32 DiskImager](https://sourceforge.net/projects/win32diskimager/) verwendet werden.

## SD Formatter (SD Formatierung)

![SD Formatter](https://github.com/Glopsch/dashboard/blob/main/media/SD_Formatter.png) 

## Etcher (Neues Image flashen)

![Etcher](https://github.com/Glopsch/dashboard/blob/main/media/Etcher.PNG) 

## Win32 DiskImager (Formatierung und neues Image flashen)

![Win32 DiskImager](https://github.com/Glopsch/dashboard/blob/main/media/DiskImager32.png)

# Installation

## Inbetriebnahme Raspberry-Server

Stecken Sie das Power-Kabel des Raspberry Pi ein und legen Sie die Micro-SD Karte ein. Verbinden Sie das Raspberry Pi via Ethernet-Kabel mit Ihrem Netzwerk.

## Änderung des Default-Password

Rufen Sie auf einem anderen mit Ihrem Netwerk verbundenen Gerät [http://dashboard](http://dashboard) über einen Browser auf. Sie sollten nun den folgenden Screen sehen:

![Anmeldebildschirm](https://github.com/Glopsch/dashboard/blob/main/media/Anmeldebildschirm.png)

Klicken Sie auf "Zur Ersteinrichtung". Nun sehen Sie folgenden Bildschirm:

![Ersteinrichtung](https://github.com/Glopsch/dashboard/blob/main/media/Ersteinrichtung.png) 

Geben Sie nun unter "Initialpassword" _web-dashboard_ ein. Nun legen Sie ein eigenes Password für sich fest. Hier können Sie sich ein sicheres Password generieren: [Password-Generator](https://1password.com/de/password-generator/). Sie sind nun angemeldet und sehen das Dashboard. Ab sofort können Sie sich mit dem soeben von Ihnen festgelegten Password über den normalen Anmeldebildschirm einloggen.

Zur Orientierung auf der Website siehe auch [Website](https://github.com/Glopsch/dashboard/wiki/Website)