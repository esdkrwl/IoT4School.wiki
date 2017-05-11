# Setup
Es werden mindestens benötigt:
* Rechner mit dem MQTT Broker [Mosquitto](https://mosquitto.org/) und [Pyrhon3](https://www.python.org/downloads/)
* WLAN Router
* Dinge

Zunächst muss der WLAN-Router eingerichtet werden. Dazu gehört u.a. ein sehr sicherer WLAN-Schlüssel. Im Anschluss verbindet man den Rechner mit dem Router und erhält von diesem eine IP. Diese lokale IP Adresse ist für den späteren Verlauf wichtig.

Nun startet man das Skript [saymyname.py](https://github.com/esdkrwl/IoT2School/blob/master/Software/Raspberry/Namensvergabe/saymyname.py), welches den Dingen einen eindeutigen Namen zuweist und den Status dieser in einer sqlite3 Datenbank dokumentiert. Falls noch [Yeelights](https://www.yeelight.com/) integriert werden sollen, muss zusätzlich das Skript [wrapper.py](https://github.com/esdkrwl/IoT2School/tree/master/Software/Raspberry/Yeelight-Wrapper) ausgeführt werden. Damit werden die Yeelights kompatibel zu den anderen Dingen und können u.a. mit den Selben Befehlen gesteuert werden.

Da der Rechner nun eingerichtet ist, kann man sich den Dingen widmen.

Um ein Ding im Netzwerk anzumelden, muss dieses mit Strom versorgen. Meldet sich das Gerät erstmalig im Netzwerk an, erstell es eine AccessPoint mit der SSID 'IoT2School' und einen Webserver. Verbindet man sich dann mit einem Smartphone, kann man in einer Eingabemaske die SSID und den WLAN-Schlüssel eingeben. Weiter muss man den Server des MQTT-Brokers und den Port eintragen. Der Port ist standardmäßig 1883 und die IP ist die lokale IP des Rechners auf dem der Broker installiert ist.

Wenn sämtliche Daten korrekt sind, befindet sich das Gerät nun im Netzwerk und kann verwendet werden. 