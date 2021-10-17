Diese Kurzanleitung richtet sich an Entwickelnde, die Anpassungen an der, [hier][1] im Repository zur Verfügung gestellten, MicroPython-Firmware vornehmen wollen.  
Alle Skripte, die im Ordner [`frozen`][2] des Repositories zu finden sind, sind aufgrund der Einsparung von Arbeitsspeicher direkt in die Micropython-Firmware integriert worden. Man spricht hierbei vom "Einfrieren von Modulen".  
Hierbei handelt es sich größtenteils um das Handling der Netzwerk- und MTQQ-Verbindung, welches im Normalfall nicht angepasst werden muss.

Dennoch kann eine Anpassung der Firmware aus folgenden Gründen notwendig sein:
* Anpassung der Logik für die Netzwerk- und MQTT- Initialisierung
* Direkte Integration weiterer Bibliotheken zur Einsparung von Arbeitsspeicher
* Fehlerbehebung und Aktualisierung der vorhandenen, eingefrorenen Module  

Für das Erzeugen einer eigenen Firmware wird die `esp-open-sdk`-Werkzeugkette benötigt.  
Der Prozess des Baus dieser Werkzeugkette, lässt sich aus folgenden, beiden GitHub-Projekten ableiten: 
* https://github.com/pfalcon/esp-open-sdk  
* https://github.com/micropython/micropython/tree/master/ports/esp8266  

Des weiteren ist [hier][3] ein englisches Video zu finden, welches diesen Prozess veranschaulicht.  

Um sich den Bau der Werkzeugkette zu sparen, wurde ein Systemabbild auf Basis von Ubuntu Server 20.04 LTS für VirtualBox erstellt, welches die vorkompilierte Werkzeugkette bereits enthält:  
Download: https://cloudstorage.elearning.uni-oldenburg.de/s/BnjBsXTpgFCeXMH  
Download (Mirror STRATO): LINK FOLGT  

Binden Sie dieses Image in VirtualBox ein.  
Voraussetzung  hie

[1]: https://github.com/esdkrwl/IoT4School/tree/v2/Micropython%20Firmware
[2]: https://github.com/esdkrwl/IoT4School/tree/v2/esp8266/frozen
[3]: https://www.youtube.com/watch?v=jG7WBY_vmpE
[4]: https://cloudstorage.elearning.uni-oldenburg.de/s/BnjBsXTpgFCeXMH
[5]: LINK folgt