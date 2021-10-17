Diese Anleitung zeigt Ihnen, wie Sie praktisch mit der IoT4School-Umgebung arbeiten können, um blockbasiert diverse IoT-Projekte umsetzen zu können.  

Folgende Anleitungen sollten abgeschlossen sein und werden für diese Anleitung vorausgesetzt:  
* [Raspberry Einrichtung mit Image [Für Einsteigende]][1] **ODER** [Raspberry Einrichtung ohne Image [Für erfahrene Anwendende]][2]  
* [Wemos D1 Mini Ersteinrichtung und Konfiguration][3]  

Des weiteren müssen die, zu den Mikrocontrollern und den Shields mitgelieferten Stiftleisten, an die Mikrocontroller/Shields gelötet werden:  
<img src="https://user-images.githubusercontent.com/85675092/137645502-eefefc14-8ef9-4ae8-a49d-b6b869960848.jpg" width="1000">

Für weitere Informationen hierzu stehen Ihnen im Internet zahlreiche Videoanleitungen zur Verfügung, unter anderem Folgende: [Buchsen an ESP8266 löten][4]

***

Im Folgenden wird beispielhaft gezeigt, wie man mithilfe von BIPES und Node-RED einen "Smart-Button" entwickelt, der eine RGB-LED über MQTT ansteuert.  
Hierfür benötigen Sie:
* 2x Wemos D1 mini Mikrocontroller
* 1x Wemos 1-BUTTON Shield
* 1x Wemos RGB LED Shield (oder Wemos-kompatible Drittanbieter Shields)

Stecken Sie einen Wemos D1 mini Mikrocontroller mit einem 1-Button Shield zusammen.
Den zweiten Mikrocontroller verbinden Sie mit dem RGB LED Shield.  
BILD

Verbinden Sie beide Mikrocontroller mit einer Stromquelle und überprüfen Sie, ob Sie diese in der IoT4School-Datenbank mit dem Verbindungsstatus "Verbunden" sehen können. (Dieser Prüfvorgang wurde an dieser Stelle bereits erläutert: [Wemos D1 mini - Abschluss der Konfiguration][6])

Greifen Sie auf die IoT4School-Website zu und navigieren Sie zum Reiter BIPES.  
Mit einem Klick auf den Button werden Sie auf die BIPES-Oberfläche weitergeleitet.  

Auf der Arbeitsfläche befindet sich bereits ein Block, der IoT4School-Setup Block:  
![iot_setup_block][iot_setup_block]  

Dieser Block ist beim Öffnen eines neuen Projektes standardmäßig vorhanden und kann auch nur einmal pro Projekt verwendet werden.    
In diesen fügen Sie die anderen Blöcke des IoT4School-Projektes ein.  
Die Aufgabe des Blocks ist es, die MQTT-Kommunikation mit dem MQTT-Broker zu automatisieren, sodass sich der Anwendende nicht darum kümmern muss.  

Wählen Sie aus dem linken Teil der Benutzeroberfläche `IoT4School` aus und navigieren Sie zum Menüpunkt `Smart_Button`.
Zur Auswahl stehen diverse Blöcke für das 1-Button Shield:  
<img src="https://user-images.githubusercontent.com/85675092/137646172-8353135a-57d1-4fb5-8539-668dfd048496.png" width="400">  

Ziehen Sie den Initialisierungsblock in den IoT4School-Setup Block.  
Bei Bedarf können Sie den Namen der Modul-ID über den Pfeil neben dem `i` anpassen.  
So sollte Ihr Arbeitsbereich nun aussehen (In diesem Beispiel wurde die Modul-ID zu `Smartie` geändert):  
<img src="https://user-images.githubusercontent.com/85675092/137646639-c4500387-e527-4203-8ca4-4cf2ca81e963.png" width="400"> 

   
Achten Sie darauf, den richtigen Zugriffs-PIN anzugeben.  
Es ist automatisch der Zugriffs-PIN hinterlegt, mit dem die Shields im Werkszustand ausgeliefert werden.  

Um herauszufinden, welche PIN-Nummer oder I2C-Adresse ihr Shield verwendet, wurde im Wiki eine Hilfstabelle erstellt:  
[Hilfstabelle PIN- und I2C-Belegung der Wemos Shields][5]  

Die Hilfstabelle gibt Ihnen einen Überblick über die Kompatibilität der Shields untereinander, wenn Sie mehrere Shields mit einem Mikrocontroller kombinieren wollen.  
Außerdem erhalten Sie dort eine Erklärung, wie Sie den verwendeten PIN durch das Zusammenlöten zweier Kontaktpunkte verändern können.  



  


[1]: https://github.com/esdkrwl/IoT4School/wiki/Raspberry-Pi-Einrichtung-mit-Image
[2]: https://github.com/esdkrwl/IoT4School/wiki/Raspberry-Pi-Einrichtung-ohne-Image
[3]: https://github.com/esdkrwl/IoT4School/wiki/Wemos-D1-mini-(ESP8266)-Einrichtung
[4]: https://www.youtube.com/watch?v=cKSXJdvsMCI
[5]: https://github.com/esdkrwl/IoT4School/wiki/Hilfstabelle-PIN-Belegung-und-I2C-Adressen
[6]: https://github.com/esdkrwl/IoT4School/wiki/Wemos-D1-mini-(ESP8266)-Einrichtung#abschluss-der-konfiguration

[iot_setup_block]: https://user-images.githubusercontent.com/85675092/137645681-0a5df423-326a-4771-a5be-208a8b1b495b.png 