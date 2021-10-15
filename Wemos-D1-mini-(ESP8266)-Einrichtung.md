# Wemos D1 mini Ersteinrichtung und Aktualisierung

Diese Anleitung beschreibt den Vorgang der Ersteinrichtung des Wemos D1 mini Mikrocontrollers mithilfe von [Thonny][1],  
einer integrierten Entwicklungsumgebung für Python.  
Wurde das IoT4School-Abbild verwendet, ist [Thonny][1] bereits auf dem Raspberry Pi installiert.  
Auch müssen keine USB-Treiber installiert werden, da diese schon im Betriebssystem integriert sind.  

Die Anleitung bezieht beschreibt daher die Erstkonfiguration und die Aktualisierung mit dem Raspberry Pi.  
Für Windows- und Mac-Systeme sollte die Anleitung analog durchzuführen sein, jedoch sind hier folgende, zusätzliche Schritte auszuführen:  
* Installation von Thonny ([LINK][1]), falls nicht installiert (Für weitere Informationen zur Installation siehe [hier][2])
* Installation des USB-Treibers (Windows: [Download][3] / Mac: [Download][4])  
(Möglicherweise sind die Treiber für Mac auch schon integriert. Dies konnte jedoch nicht getestet/verifiziert werden.)  

## Ersteinrichtung

Wenn noch nicht durchgeführt, laden Sie sich den kompletten Inhalt des Repositories als `.zip` herunter und speichern diesen auf Ihrem PC oder Raspberry Pi:  
![github_download_code][github_download_code]  
Entpacken Sie das Verzeichnis und kopieren die entpackten Dateien auf den Raspberry Pi oder Ihrem PC.  

Starten Sie das Programm, in dem Sie oben links in der Benutzeroberfläche auf das "Himbeer"-Symbol klicken und über den Punkt `Programming` die `Thonny Python IDE` auswählen:      
![desktop_start_thonny][desktop_start_thonny]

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
Die Firmware-Datei endet auf `.bin` und befindet sich im Ordner `Micropython Firmware`.  
Sollten mehrere Firmware-Dateien vorhanden sein, wählen Sie anhand der Namensgebung die neueste Version aus.  

Die restlichen Einstellungen können Sie so beibehalten. Mit einem Klick auf den `Install`-Button wird die Micropython-Firmware geflasht.  
Erscheint die Meldung `Done!`, schließen Sie die beiden Fenster, um wieder zum Thonny-Hauptfenster zu gelangen.  





[1]: https://thonny.org/
[2]: https://randomnerdtutorials.com/getting-started-thonny-micropython-python-ide-esp32-esp8266/
[3]: http://www.wch-ic.com/downloads/CH341SER_ZIP.html
[4]: http://www.wch-ic.com/downloads/CH341SER_MAC_ZIP.html

[github_download_code]: https://user-images.githubusercontent.com/85675092/137404164-1e123286-07f9-4582-a4c5-8fbf2a61708d.png
[desktop_start_thonny]: https://user-images.githubusercontent.com/85675092/137418583-445b8128-b197-4359-b043-19ce7b5f8aca.png
[thonny_intepreter]: https://user-images.githubusercontent.com/85675092/137419674-98922f8f-3b26-4734-81aa-086c8814054d.png
[thonny_firmware_flash]: https://user-images.githubusercontent.com/85675092/137420510-7b37fd0f-5d39-4482-8758-98fbf33df77e.png