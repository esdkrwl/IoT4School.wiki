# Raspberry Pi Einrichtung mit Image (Für Einsteigende)

Diese Anleitung kann als Dokumentation der Schritte verstanden werden, die getätigt werden müssen,  
um den Raspberry Pi für die IoT4School-Umgebung vorzubereiten.  

Behandelt wird das Aufspielen des Iot4School-Abbildes, welches [hier][1] heruntergeladen werden kann sowie die anschließende Netzwerkkonfiguration.  
Weitere Schritte sind durch die Vorkonfiguration des Images nicht nötig. 

## Aufspielen des Abbildes

Das Aufspielen des Abbildes kann mithilfe verschiedener Programme durchgeführt werden. (Win32 Disk Imager, Raspberry Pi Imager, Rufus, ...)  
Diese Anleitung benutzt das Programm [balenaEtcher][2], da es für die gängigen Plattformen (Windows, Linux, Mac) verfügbar ist  
und die Oberfläche simpel gestaltet ist. Das Programm kann hier heruntergeladen werden: [balenaEtcher][2]

Nachdem das Abbild heruntergeladen wurde, verbinden Sie eine beliebige, aber mindestens 16GB große, microSD Karte mit Ihrem PC.  

Installieren Sie den [balenaEtcher][2], falls noch nicht getan, und starten Sie das Programm.

Klicken Sie auf den Button `Flash from file` und wählen Sie das heruntergeladene IoT4School-Abbild aus:  
![flash_from_file][flash_from_file]

Als nächstes wählen Sie Ihre microSD Karte als Zielmedium für die Installation aus.  
Seien Sie bei der Auswahl vorsichtig und lassen Sie sich nicht die versteckten Medien anzeigen, da diese nicht das gewünschte Zielmedium sind.  
Damit es nicht zu Unsicherheiten bei der Zielauswahl kommt, entfernen Sie alle anderen angeschlossenen Speichermedien (USB-Sticks, Festplatten),  
um nur die microSD Karte angezeigt wird. (In diesem Beispiel eine microSD Karte mit 64GB Speicherplatz)  
![select_target][select_target]

Nach der Auswahl des Zielmediums bestätigen Sie ihre Eingabe durch den Klick auf den `Flash Button`:  
![flash_button][flash_button]  

Das Abbild wird nun aufgespielt.  
Die Dauer des Vorgangs hängt stark von der Geschwindigkeit der SD-Karte und des SD-Karten Lesers ab. (Samsung Evo Plus UHS U3: c.a. 5 Minuten)  

## Netzwerkkonfiguration

Nachdem das Abbild aufgespielt wurde, entfernen Sie die microSD Karte aus ihrem PC und legen Sie diese in den Raspberry Pi ein. Verbinden Sie benötigte Peripherie wie Maus und Tastatur per USB mit dem Raspberry Pi.  
Schließen Sie den Raspberry Pi mit einem HDMI-Kabel an einen Monitor an und mithilfe eines 5V Micro-USB-Netzteil an die Stromzufuhr.  
Das Gerät sollte automatisch starten und nach der Erstinitialisierung sollten Sie die Benutzeroberfläche sehen.  

Voreingestellt im Image ist die feste IP-Adresse 192.168.178.10 und als Standardgateway sowie für die Namensauflösung ist der Router mit der IP-Adresse 192.168.178.1 hinterlegt. Um diese Einstellung nachzuvollziehen, klicken Sie auf den `File Manager` in der oberen, linken Ecke der Benutzeroberfläche:  
![file_manager][file_manager]

Navigieren Sie zum Ordner `etc` und öffnen die Datei `dhcpcd.conf`:  
![etc][etc]

[**Nicht empfohlen**] Durch Setzen eines `#` vor alle zu sehenden Zeilen können Sie diese auskommentieren, sodass der Raspberry Pi bei der Netzwerkverbindung automatisch eine IP-Adresse bezieht:  
![dhcpcd][dhcpcd]

Dies ist aber nicht empfohlen, da die IP-Adresse für den Zugriff auf die Webseite und die Kommunikation mit den Mikrocontrollern relevant ist.   
Stattdessen sollten Sie die Adressen Ihrem Netzwerk entsprechend anpassen.  
(Wenn Ihr Router zum Beispiel die IP-Adresse **192.168.0.1** besitzt, tragen Sie dies dementsprechend bei `static routers` und `static domain_name_servers` ein.  
Unter `static ip_address` tragen Sie `192.168.0.10/24` ein.)  
Für weitere Informationen, wie Sie die Adresse Ihres Routers herausfinden können, besuchen sie folgende Webseite: [Router-IP-Adresse herausfinden][3]  

Wenn Sie vorhaben weitere Geräte dieser Art hinzuzufügen, achten Sie darauf, dass sie nicht erneut die Addresse `192.168.0.10/24` vergeben,
sondern benutzen Sie einfach `.11`, `.12`, ..., für den hinteren Teil der Addresse. Ansonsten kommt es zu Konflikten in Ihrem Netzwerk.

Dasselbe gilt für den Hostnamen, den Sie über die Benutzeroberfläche leicht anpassen können.
Hierfür klicken Sie oben links in der Benutzeroberfläche auf das "Himbeer"-Symbol und navigieren zum Punkt `Raspberry Pi Configuration`:  
![raspbi_config][raspbi_config]

In dem sich öffnenden Menü können Sie unter `Hostname` den vorkonfigurierten Hostnamen `iot4school` beliebig anpassen:  
![raspbi_hostname][raspbi_hostname]  
Achten Sie nur darauf, dass Sie diesen nicht schon bei einem anderen Gerät im Netzwerk vergeben haben.  

Stellen Sie nun eine Verbindung zu Ihrem Netzwerk her.  
Wenn Sie eine LAN-Verbindung herstellen wollen, verbinden Sie Ihren Raspberry Pi einfach per LAN-Kabel mit Ihrem Router.  
Wenn Sie eine WLAN-Verbindung herstellen wollen, klicken Sie im oberen, rechten Bereich der Raspberry Pi Benutzeroberfläche auf das WLAN-Symbol und verbinden sich mit Ihrem WLAN-Netzwerk:  
![wlan_network][wlan_network]  

Ihr Gerät sollte sich nun mit den, in der `dhcpcd.conf` definierten Daten, mit dem Netzwerk verbinden.  
Prüfen Sie ihre IP-Adresse, in dem Sie mit der Maus über das WLAN-Symbol fahren. Es erscheint folgendes Fenster:  
![wlan_configured][wlan_configured]  
Hier sieht man, dass sich das Gerät mit dem WLAN verbunden hat und diesem die IP-Adresse 192.168.178.10 zugewiesen wurde.   
Diese Adresse ist wichtig für den Zugriff auf die [IoT4School-Webseite][4] sowie für die Angabe des MQTT-Servers bei der [Wemos D1 Mini Ersteinrichtung und Konfiguration][5].


## Zugriff auf die Webseite

Nachdem Sie die Netzwerkkonfiguration abgeschlossen und den Raspberry Pi neu gestartet haben,  
sollten Sie von einem beliebigen Gerät im selben Netzwerk (WLAN oder LAN) auf die IoT4School-Webseite zugreifen können.  
Öffnen Sie einen Browser Ihrer Wahl (z.B. Chrome, Firefox) und geben Sie in der Adresszeile folgendes ein:   
- iot4school/ (Wenn Sie den Hostnamen geändert haben, ersetzen Sie `iot4school` entsprechend)  
oder  
- 192.168.178.10 (Wenn Sie die IP-Adresse geändert haben, ersetzen Sie `192.168.178.10` entsprechend)  

Es sollte sich nun die IoT4School-Webseite öffnen:  
![iot4school_website][iot4school_website]  

Öffnet sich die Webseite, haben Sie die Einrichtung Ihres Gerätes erfolgreich abgeschlossen und können nun mit dem System arbeiten.  
Ansonsten prüfen Sie noch einmal Ihre Netzwerkkonfiguration und stellen Sie sicher, dass sich der Raspberry Pi und das Gerät, von dem Sie die Webseite aufrufen, im selben (WLAN-)Netz befinden.  

[1]: https://github.com/esdkrwl/IoT4School/wiki/Raspberry-Pi-Image
[2]: https://www.balena.io/etcher/
[3]: https://www.wlansignalverstaerken.de/router-ip
[4]: https://github.com/esdkrwl/IoT4School/wiki/Raspberry-Pi-Einrichtung-mit-Image#zugriff-auf-die-webseite
[5]: https://github.com/esdkrwl/IoT4School/wiki/Wemos-D1-mini-(ESP8266)-Einrichtung

[flash_from_file]: https://user-images.githubusercontent.com/85675092/137235896-12bbbf9f-9066-4f12-ac80-ea911f1638f6.png
[select_target]: https://user-images.githubusercontent.com/85675092/137236010-459712b5-531b-4d75-9b83-83585faf1e08.png
[flash_button]: https://user-images.githubusercontent.com/85675092/137236221-f8db1ab0-ae1c-4a51-9c5d-b0a08915f455.png
[file_manager]: https://user-images.githubusercontent.com/85675092/137383914-0d849b55-9402-459f-b93c-057339fff07b.png
[select_wifi]: https://user-images.githubusercontent.com/85675092/137383701-bde3cf95-f457-4bc1-8949-994dac1902b9.png
[etc]: https://user-images.githubusercontent.com/85675092/137384709-c08c22ef-4c2d-413b-bbce-af7a436d1286.png
[dhcpcd]: https://user-images.githubusercontent.com/85675092/137385938-4043b2d6-e9cf-41a9-8b87-85d06390a184.png
[raspbi_config]: https://user-images.githubusercontent.com/85675092/137389033-cae6abdc-b0b0-4574-b217-7cf534e55a7a.png
[raspbi_hostname]: https://user-images.githubusercontent.com/85675092/137389217-98a0d114-1d90-4e1e-ae7f-eb96615968d6.png
[iot4school_website]: https://user-images.githubusercontent.com/85675092/137213990-e9077c18-3abf-46bf-8f2d-6b64ea0b7308.png
[wlan_network]: https://user-images.githubusercontent.com/85675092/137611413-05dd0e74-b436-401d-90fe-0a9d67c9c841.png
[wlan_configured]: https://user-images.githubusercontent.com/85675092/137611550-aa5615bf-2a6f-4f8b-80df-9ebae8783f62.png