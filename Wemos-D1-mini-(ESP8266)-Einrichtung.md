# Wemos D1 mini Ersteinrichtung und Aktualisierung

Diese Anleitung beschreibt den Vorgang der Ersteinrichtung des Wemos D1 mini Mikrocontrollers mithilfe von [Thonny][1],  
einer integrierten Entwicklungsumgebung für Python.  

Voraussetzung dieser Anleitung ist ein für IoT4School vorbereiteter Raspberry Pi.  

Um ihren Raspberry Pi für IoT4School vorzubereiten, folgen Sie den Schritten einer der beiden Anleitungen:  
- [Raspberry Einrichtung mit Image [Für Einsteigende]](https://github.com/esdkrwl/IoT4School/wiki/Raspberry-Pi-Einrichtung-mit-Image)  
- [Raspberry Einrichtung ohne Image [Für erfahrene Anwendende]](https://github.com/esdkrwl/IoT4School/wiki/Raspberry-Pi-Einrichtung-ohne-Image)  

Wurde das IoT4School-Abbild verwendet, ist [Thonny][1] bereits auf dem Raspberry Pi installiert.  
Auch müssen keine USB-Treiber installiert werden, da diese schon im Betriebssystem integriert sind.  

Die Anleitung bezieht beschreibt daher die Erstkonfiguration und die Aktualisierung mithilfe des Raspberry Pis.  
Für Windows- und Mac-Systeme sollte die Anleitung analog durchzuführen sein, jedoch sind hier folgende, zusätzliche Schritte auszuführen:  
- Installation von Thonny ([LINK][1]), falls nicht installiert (Für weitere Informationen zur Installation siehe [hier][2])  
- Installation des USB-Treibers (Windows: [Download][3])  
(Für Mac nur nötig, falls die Betriebssystem Version älter als 10.14 Mojave. Siehe [hier][3].)  

## Ersteinrichtung
### Überschreiben der MicroPython-Firmware
Wenn noch nicht durchgeführt, laden Sie sich den kompletten Inhalt des Repositories als `.zip` herunter und speichern diesen auf Ihrem PC oder Raspberry Pi:  
![github_download_code][github_download_code]  
Entpacken Sie das Verzeichnis und kopieren die entpackten Dateien auf den Raspberry Pi oder Ihrem PC.  

Starten Sie das Programm, in dem Sie oben links in der Benutzeroberfläche auf das "Himbeer"-Symbol klicken und über den Punkt `Programming` die `Thonny Python IDE` auswählen:  
<img src="https://user-images.githubusercontent.com/85675092/137418583-445b8128-b197-4359-b043-19ce7b5f8aca.png" width="600">  

Sollte Thonny im "einfachen Modus" starten, wehchseln Sie in den "normalen Modus" über den Button in der rechten, oberen Ecke.  
Anschließend muss Thonny neu gestartet werden.

Navigieren Sie zum Reiter `View` und aktivieren dort `Files`.  

Verbinden Sie Ihren Wemos D1 mini Mikrocontroller per Micro-USB mit dem Raspberry Pi.  

Navigieren Sie zum Reiter `Run` und wählen "Select interpreter..." aus.  

Hier stellen Sie als Interpreter `MicroPython (ESP8266)` ein und als Port wählen Sie `USB Serial` aus:  
<img src="https://user-images.githubusercontent.com/85675092/137419674-98922f8f-3b26-4734-81aa-086c8814054d.png" width="600">  
Sollte kein USB Serial- Gerät sichtbar sein, prüfen Sie nochmal die Verbindung zu Ihrem Gerät oder benutzen Sie ein anderes Micro-USB-Kabel.  

Wählen Sie im Anschluss den Punkt `Install or update firmware` aus.  
Sollte eine Fehlermeldung `Can't find esptool` erscheinen, folgen Sie den Thonny-Installations-Anweisungen.

Wenn das Tool installiert ist, sollte folgendes Fenster erscheinen:  
![thonny_firmware_flash][thonny_firmware_flash]  
Wählen Sie wieder als Port `USB Serial` aus und navigieren über den Button `Browse...` zum heruntergeladenen und entpackten Repository.  
Die Firmware-Datei endet auf `.bin` und befindet sich im Ordner `MicroPython Firmware`.  
Sollten mehrere Firmware-Dateien vorhanden sein, wählen Sie anhand der Namensgebung die neueste Version aus.  

Die restlichen Einstellungen können Sie so beibehalten. Mit einem Klick auf den `Install`-Button wird die MicroPython-Firmware geflasht.  
Erscheint die Meldung `Done!`, schließen Sie die beiden Fenster, um wieder zum Thonny-Hauptfenster zu gelangen.  

### Übertragen der IoT4School Python-Skripte
In der unteren, linken Ecke des Hauptfenster sollte nun ein "Micropython device" mit der Datei `boot.py` gelistet sein.  
Sollte dies nicht der Fall sein, betätigen Sie noch einmal den roten Button ("Stop/Restart backend").

Nun navigieren Sie im Files-Menü des Computers zum Github-Repository-Ordner `esp8266`, in dem sich die benötigten Python-Skripte befinden.  
Markieren Sie, bis auf den Ordner `frozen`, alle Dateien (mittels gedrückter SHIFT-Taste) und öffnen Sie über einen Rechtsklick das Kontextmenü.  
Hier wählen Sie den Punkt "Upload to /" aus:  
<img src="https://user-images.githubusercontent.com/85675092/137603830-e511be61-5241-4924-9567-abf6933f0e0a.png" width="350"> 

Bestätigen Sie noch das Überschreiben der Datei `boot.py`. Anschließend befinden sich die Dateien unter "Micropython device".

### Optional: Anpassen der `device_config.json`

In der `device_config.json` des Mikrocontrollers befinden sich alle, für das Gerät, nötigen Informationen, um sich mit einem  
WLAN-Netzwerk zu verbinden und eine Verbindung zum MQTT-Server (In unserem Fall zum Raspberry Pi) herzustellen.

Um diese zu öffnen, klicken Sie innerhalb des Files-Menü auf die `device_config.json` des "Micropython device".  
Diese sollte sich daraufhin öffnen:  
<img src="https://user-images.githubusercontent.com/85675092/137604504-ef699d2c-a8ac-4ed4-ad7a-154def29aa4d.png" width="350">  
Achten Sie auf die eckigen Klammern um den Namen der Datei! Sollten diese fehlen, haben sie wohlmöglich die `device_config.json` auf dem Raspberry Pi geöffnet.  
In dieser Datei lassen sich folgende Dinge konfigurieren:  
- `name` (Geräte-ID, mit dem sich das Gerät am MQTT-Server anmeldet. Außerdem Name des Zugriffspunkts bei fehlgeschlagener WLAN- bzw. MQTT-Verbindung.)  
- `ap_mode_password` (Passwort, mit dem man sich mit dem Gerät im Zugriffspunkt-Modus verbinden kann.)  
- `webrepl_password` (Passwort für den kabellosen Zugriff auf den Mikrocontroller, sobald sich dieser am MQTT-Server angemeldet hat)  
- `wireless_config` (Hier lassen sich die SSID und das Passwort des Netzwerks eintragen, mit dem sich der Mikrocontroller verbinden soll.)  
- `mqtt_settings` (Angabe des MQTT-Servers sowie des MQTT-Ports. Bei Verwendung des IoT4School-Images muss an dieser Stelle nichts angepasst werden.)  

**Wichtig:** Der Name sollte einmalig vergeben werden, weil dieser ein Identifikator für das Zustellen von MQTT-Nachrichten ist.  
Ansonsten kann es dazu kommen, dass zwei Geräte mit selbem Namen die selbe Nachricht erhalten.

### Abschluss der Konfiguration
Schließen Sie Thonny und betätigen Sie die Reset-Taste des Mikrocontrollers.  
Alternativ können Sie den Mikrocontroller vom Raspberry Pi trennen und eine andere 5V Stromquelle verwenden, an der Sie das Gerät anschließen.  

Der Mikrocontroller führt nun die übertragenen Skripte aus und versucht sich mit den, in der `device_config.json` hinterlegten Zugangsdaten, mit dem Netzwerk zu verbinden.  

Ein Indikator für die erfolgreiche Verbindung ist die, auf dem Mikrocontroller integrierte, LED.  

Bei Erfolg blinkt diese zunächst und leuchtet nach ein paar Sekunden durchgängig. Das Gerät hat sich erfolgreich mit dem WLAN-Netzwerk und dem MQTT-Server verbunden.  
In diesem Fall ist die Einrichtung des Gerätes abgeschlossen.  

Bei Misserfolg blinkt die LED, hört aber dann auf zu leuchten. Die Verbindung zum Netzwerk fehlgeschlagen und das Gerät wechselt nun in den Zugriffspunkt-Modus.  

Nehmen Sie sich ein beliebiges, WLAN-fähiges Gerät (Zum Beispiel PC, Mobiltelefon, Tablet) und verbinden sich mit dem Zugriffspunkt:  
![wlan_connected][wlan_connected]
Der Name des Zugriffspunkts entspricht `name` aus der `device_config.json` (Standard: wemos9999).  
Das Passwort entspricht `ap_mode_password` aus der `device_config.json` (Standard: 12345678).

Sobald Sie verbunden sind, öffnen Sie ihren Browser und geben die IP-Adresse `192.168.4.1` in Ihre Adresszeile ein.  
(Diese IP-Adresse bekommt jedes Gerät, welches sich in den Zugriffspunkt-Modus schaltet.)

Es erscheint folgendes Fenster:  
<img src="https://user-images.githubusercontent.com/85675092/137607793-bd8c3b5f-b2f1-4394-a983-9c40531865aa.png" width="600">

Bekommen Sie die Meldung, dass die Standard-Geräte-ID wemos9999 erkannt wurde, ändern Sie diesen und Klicken, ohne Eingabe der Zugangsdaten, auf `Connect`.  
Das Gerät sollte die Änderung der Geräte-ID bestätigen und führt einen Neustart durch.  
Anschließend wechselt das Gerät erneut in den Zugangspunkt-Modus, allerdings unter dem neu vergebenen Namen als Zugriffspunkt-Namen.  
Verbinden Sie sich erneut mit dem Zugangspunkt, geben `192.168.4.1` in die Adresszeile Ihres Browsers ein und konfigurieren nun das Gerät nach Ihren Wünschen.  
Wählen Sie das Netzwerk aus, mit dem auch der Raspberry Pi verbunden ist und hinterlegen diesen als MQTT-Server.  
Dies kann sowohl über die IP-Adresse als auch über den Hostnamen des Raspberry Pis erfolgen.  

Nach der Eingabe der Daten klicken Sie auf `Connect`.  
Sollte die Verbindung erfolgreich sein, erhalten Sie darüber eine Meldung im Browser:  
<img src="https://user-images.githubusercontent.com/85675092/137607829-03ee1555-8f7f-4e39-b939-fb5d5a3c7137.png" width="400">  
Die LED auf dem Mikrocontroller sollte nun auch durchgängig angeschaltet sein.

Bei Misserfolg werden Sie ebenfalls informiert und das Gerät zeigt Ihnen an, ob das Problem an der Verbindung zum WLAN-Netzwerk oder zum MQTT-Server lag.  
Prüfen Sie in dem Fall, ob Sie alle Daten richtig eingegeben haben.  
Stellen Sie sicher, dass der Raspberry Pi eingeschaltet ist und sich im selben Netzwerk befindet.

Zum Abschluss können Sie nun noch einmal über die Datenbank der IoT4School-Website prüfen, ob das Gerät als "Verbunden" gelistet ist.  
Hier können Sie noch einmal nachlesen, wie Sie auf die IoT4School-Webseite zugreifen: [Zugriff IoT4School Webseite][5].  

Wechseln Sie zum Reiter `Datenbank` und prüfen Sie, ob das eben konfigurierte Gerät in der Liste auftaucht:  
![iot4school_datenbank][iot4school_datenbank]    

Sollte das Gerät verbunden sein, kann man dieses über den Button `Blink!` kurz zum Blinken bringen.  
Dies kann der Identifikation der Geräte dienen, insbesondere, wenn versehentlich zwei Geräte mit der selben Geräte-ID konfiguriert wurden.  

**Tipp:** Um die Geräte auch voneinander unterscheiden zu können, wenn diese nicht in Betrieb sind, empfiehlt es sich die Geräte-ID auf dem Mikrocontroller anzubringen:  
<img src="https://user-images.githubusercontent.com/85675092/137809292-aa9de9ec-03ee-4bd8-986f-85213c2c376d.png" width="200">  
Hiermit kann auch einer doppelten Vergabe der Geräte-ID entgegengewirkt werden.  

Da Sie erfolgreich Ihren ersten Mikrocontroller in die IoT4School-Umgebung integriert haben, können Sie nun mit dem blockbasierten Programmieren von IoT-Projekten beginnen: [Einführung in das blockbasierte Programmieren mit BIPES und Node-RED](LINK)

## Aktualisierung

Die Aktualisierung des Gerätes geschieht analog zur Ersteinrichtung.  
Laden Sie sich die aktuellste Version des Repositories herunter und führen folgende Schritte aus:    
- [Aktualisierung der MicroPython-Firmware][6]  
- [Aktualisierung der Wemos D1 mini Python-Skripte][7]  

Nicht bei jedem Update der Python-Skripte ist auch ein Update der Firmware erforderlich.  
Ein Update der Firmware ist nur erforderlich, wenn neue Module entwickelt wurden, dessen Bibliotheken in die MicroPython-Firmware integriert wurden.  
Die Module können Sie in diesem Fall erst nutzen, sobald sie ein Update auf eine neue Firmware-Version durchgeführt haben.  

[1]: https://thonny.org/
[2]: https://randomnerdtutorials.com/getting-started-thonny-micropython-python-ide-esp32-esp8266/
[3]: https://www.wemos.cc/en/latest/ch340_driver.html
[5]: https://github.com/esdkrwl/IoT4School/wiki/Raspberry-Pi-Einrichtung-mit-Image#zugriff-auf-die-webseite
[6]: https://github.com/esdkrwl/IoT4School/wiki/Wemos-D1-mini-%28ESP8266%29-Einrichtung/_edit#%C3%9Cberschreiben-der-micropython-firmware
[7]: https://github.com/esdkrwl/IoT4School/wiki/Wemos-D1-mini-%28ESP8266%29-Einrichtung/_edit#%C3%9Cbertragen-der-iot4school-python-skripte

[github_download_code]: https://user-images.githubusercontent.com/85675092/137404164-1e123286-07f9-4582-a4c5-8fbf2a61708d.png
[desktop_start_thonny]: https://user-images.githubusercontent.com/85675092/137418583-445b8128-b197-4359-b043-19ce7b5f8aca.png
[thonny_intepreter]: https://user-images.githubusercontent.com/85675092/137419674-98922f8f-3b26-4734-81aa-086c8814054d.png
[thonny_firmware_flash]: https://user-images.githubusercontent.com/85675092/137420510-7b37fd0f-5d39-4482-8758-98fbf33df77e.png
[wlan_connected]: https://user-images.githubusercontent.com/85675092/137607772-42519dc9-2cf1-4b52-97d0-077603e16d2c.png
[iot4school_datenbank]: https://user-images.githubusercontent.com/85675092/137608510-bce6240c-d7ca-4aa7-8d9e-dada65bdef13.png