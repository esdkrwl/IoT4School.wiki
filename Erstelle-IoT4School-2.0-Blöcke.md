# Blöcke für IoT4School 2.0 entwickeln und einbinden

Diese Anleitung beschreibt die Vorgehensweise für die Implementation neuer Module in Form von Google Blockly Blöcken.  

Voraussetzung dieser Anleitung ist die bereits durchgeführte Vorbereitung des Raspberry Pis mithilfe des vorkonfigurierten  
[Raspberry Pi Images][1] oder nach der im Wiki verfügbaren [Anleitung][1].

IoT4School 2.0 verwendet [BIPES][2] - eine blockbasierte, integrierte Plattform für eingebettete Systeme.  
BIPES selbst stellt eine Dokumentation zum Erstellen neuer Blöcke zur Verfügung, die [hier][3] abgerufen werden kann.

Diese Anleitung ist daher als Ergänzung zu verstehen, die auf die Besonderheiten bei der Implementierung   
neuer Sensoren / Aktoren für IoT4School 2.0 abzielt.  

Der Prozess der Blockerstellung und Implementierung geschieht in drei Schritten:
* **Blockdefinition**: Hier wird das Aussehen (Farbe, Form, Ein- und Ausgänge) der Blöcke definiert
* **Implementierung der Blocklogik**: Definieren des Codes, der bei der Benutzung des Blocks generiert werden soll
* **Blockeinbindung**: Hinzufügen der erstellten Blöcke zur BIPES-Toolbox 

Zur Veranschaulichung erfolgt dieser Prozess anhand eines Beispiels, der Implementierung eines **Motor-Aktors**.

## Blockdefinition

Die Blockdefinition kann in JavaScript oder im JSON-Format erfolgen.  
Bisherige Blockdefinitionen sind in JavaScript verfasst und sind auf dem Raspberry Pi  
unter `/var/www/html/BIPES/ui/core/block_definitions.js` zu finden.  
Die IoT4School-spezifischen Blöcke tragen den Präfix `iot_` und können gerne als Referenz für  
die Implementation weiterer Blöcke verwendet werden.

Das Aussehen der Blöcke des **Motor-Aktors** wurde mithilfe von [Google Block Factory][5] definiert.  
Die vollständige Blockdefinition für den Motor-Aktor sowie für weitere Sensoren / Aktoren  
stehen [hier][6] im Repository in Form von `.xml`-Dateien zur Verfügung.  
Diese können über den Import Button eingebunden werden:  
![Import-Button][import_button] 

<img src="https://user-images.githubusercontent.com/85675092/136713558-18cf997c-c76b-4d10-8361-d5b85d2920db.png" width="700">

Namenskonvention der Blöcke ist iot\__modulname_\__funktion_.  
Neben dem Initialisierungs-Block wurden noch folgende, weitere Funktions-Blöcke für den Motor-Aktor erstellt:
* iot_motor_set_enabled ([Block][motor_set_enabled_block] / [Vorschau][motor_set_enabled_preview])
* iot_motor_set_disabled ([Block][motor_set_disabled_block] / [Vorschau][motor_set_disabled_preview])
* iot_motor_toggle ([Block][motor_toggle_block] / [Vorschau][motor_toggle_preview])
* iot_motor_set_speed ([Block][motor_set_speed_block] / [Vorschau][motor_set_speed_preview])
* iot_motor_brake ([Block][motor_brake_block] / [Vorschau][motor_brake_preview])

Implementiert wurden die Funktionen ab Zeile 148 der selbst entwickelten Motor Klasse aus dem [module_Motor.py][]-Skript.  
Diese kann gerne als Grundlage für die Entwicklung weiterer Module genommen werden.  
(Im selben Verzeichnis steht hierfür außerdem das [module_Blueprint.py][]-Skript zur Verfügung.)  
<br>

Schließlich wird pro Modul noch eine typisierte Zugriffsfunktion (Getter) erstellt:
* iot_motor_get_module_id ([Block][motor_get_module_id_block] / [Vorschau][motor_get_module_id_preview])

Diese Funktion wird bei der Implementierung der Blocklogik eine gesonderte Rolle spielen.  
<br>

Desweiteren sind, unter anderem auch durch die Typisierung der Module, folgende Dinge bei der Blockerstellung zu beachten:  
* Initialisierungsblock: Der Bild-Pfad `/iot_img/motor.png` verweist auf dem Raspberry Pi zum Pfad `/var/www/iot_img/motor.png`  
  * Bei Implementierung neuer Module sollte ein Bild auf dieses Verzeichnis kopiert werden
* Bei Abfrage der Modul-ID sollten `output type` des Getters mit dem `value input` übereinstimmen (in diesem Fall "motor")  
* Für alle anderen `value inputs` sollten, sofern möglich, bestimmte Typen hinterlegt werden (Number, String, ...)
* Umlaute wie ä,ö,ü werden aufgrund der ANSI-Kodierung der `block_definitions.js` nicht richtig dargestellt
  * Diese sollten daher vermieden oder an die ANSI-Zeichenkodierung angepasst werden

Nach Fertigstellung der Blöcke in der Google Block Factory können Sie den Code aus dem Bereich `Block Definition` kopieren.  
Dieser sollte, in Form von Javascript-Code, am Ende der `/var/www/html/BIPES/ui/core/block_definitions.js` angehängt werden.

Im letzten Schritt müssen für die Blockdefinition jeweils noch eine Zeile aus dem Initialisierungsblock und dem Getter Block angepasst werden:
* Initialisierungsblock: `.appendField(new Blockly.FieldVariable(null), "NAME");` wird zu `.appendField(new Blockly.FieldVariable("", null, ["motor"], "motor"), "NAME");`
* Getter: `.appendField(new Blockly.FieldVariable("item"), "NAME")` wird zu `.appendField(new Blockly.FieldVariable("", null, ["motor"], "motor"), "NAME");`

Je nach Modultyp muss `motor` durch einen anderen, selbst gewählten Typ ersetzt werden.  
Dieser Typ muss ebenfalls mit dem `output type` des Getters sowie dem `value input` bei der Abfrage der Modul-IDs übereinstimmen.  

Für Informationen zu weiteren Anpassungsmöglichkeiten, besuchen Sie die offizielle [Google Blockly Dokumentationsseite][6].  

## Implementierung der Blocklogik

[1]: https://github.com/esdkrwl/IoT4School/wiki
[2]: https://github.com/BIPES/BIPES
[3]: http://bipes.net.br/docs/get-started/create-block.html
[4]: https://developers.google.com/blockly/guides/create-custom-blocks/define-blocks
[5]: https://blockly-demo.appspot.com/static/demos/blockfactory/index.html
[6]: https://developers.google.com/blockly/guides/create-custom-blocks/define-blocks
<!--
[6]: Blockly Libraries
[7]: 
[8]: Test.md
-->
[import_button]: https://user-images.githubusercontent.com/85675092/136712948-586b75e7-d40a-4274-9135-03f02fb47405.png
[motor_set_enabled_block]: https://user-images.githubusercontent.com/85675092/136714660-a6b324d2-59d4-406a-8726-886e4786ba56.png
[motor_set_enabled_preview]: https://user-images.githubusercontent.com/85675092/136714431-74681278-fdc8-4a5d-9553-53a254217ddb.png
[motor_set_disabled_block]: https://user-images.githubusercontent.com/85675092/136714660-a6b324d2-59d4-406a-8726-886e4786ba56.png
[motor_set_disabled_preview]: https://user-images.githubusercontent.com/85675092/136714580-2058a1d8-2670-47e2-9450-461796ed0856.png
[motor_toggle_block]: https://user-images.githubusercontent.com/85675092/136715180-443f083f-4d24-47af-bd7f-f159d735673f.png
[motor_toggle_preview]: https://user-images.githubusercontent.com/85675092/136715194-d8ce602b-db07-4483-99bc-a724b6f74d42.png
[motor_brake_block]: https://user-images.githubusercontent.com/85675092/136715334-13b6881f-9536-45a8-983e-222fa39440f4.png
[motor_brake_preview]: https://user-images.githubusercontent.com/85675092/136715357-9fbdf1cc-6e63-44b5-92cd-b31d8715f49c.png
[motor_set_speed_block]: https://user-images.githubusercontent.com/85675092/136715255-f82476de-5f38-479d-ba2e-3a67504a64b7.png
[motor_set_speed_preview]: https://user-images.githubusercontent.com/85675092/136715281-7326c893-a1c9-4527-ac77-cfc57e94e86f.png
[motor_get_module_id_block]: https://user-images.githubusercontent.com/85675092/136715854-b158b19f-fd4f-48d1-9100-f8a0b1cf120f.png
[motor_get_module_id_preview]: https://user-images.githubusercontent.com/85675092/136715877-e68589f7-6023-403b-94d5-45eb6c6a5704.png