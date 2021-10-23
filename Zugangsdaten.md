# Zugangsdaten für die verschiedenen IoT4School-Komponenten

Im folgenden finden Sie eine Auflistung der im IoT4School-Systemabbild vorkonfigurierten Zugangsdaten sowie Informationen darüber,  
wie sich diese für die jeweilige Komponente anpassen lassen.

Die Abschnitte sind nach den folgenden, im Abbild vorhandenen Komponenten, unterteilt:  

- Raspberry Pi  
- Node-RED  
- phpLiteAdmin  

## Raspberry Pi

| Benutzername | Passwort   | Beschreibung                                                |
|--------------|------------|-------------------------------------------------------------|
| pi           | raspberry  | Standard-Benutzer, der zur Anmeldung am Gerät benötigt wird |
| root         | iot4school | Root-Benutzer mit unbeschränkten Lese- und Schreibrechten   |

***

Das Ändern der Benutzernamen kann am besten über das Raspberry Pi Terminal erfolgen.  
Klicken Sie auf das rot markierte Symbol und es öffnet sich das Terminal:  
![raspbi_terminal][raspbi_terminal]

In diesem können Sie Befehle eingeben und diese durch das Betätigen der Enter-Taste auslösen.  
Um das Passwort des Benutzers "pi" zu ändern, geben Sie folgenden Befehl ein und drücken Sie die Enter-Taste:  
`passwd pi`  

Sie werden aufgefordert das aktuelle Passwort einzugeben und im Anschluss geben Sie zweimal das neue Passwort ein.  
Beachten Sie, dass sie kein "visuelles Feedback" bekommen, wenn sie das Passwort eingeben!

Analog verläuft die Änderung des Passworts für den Benutzer "root". Hierfür geben Sie folgenden Befehl ein:  
`sudo passwd root`

Möchten Sie den Benutzer "root" deaktivieren, benutzen Sie hierfür folgenden Befehl:  
`sudo passwd -d root`  

Um Informationen darüber zu erhalten, wieso es sinnvoll sein kann, den Benutzer "root" zu deaktivieren, schauen Sie hier:  
[Warum Sie sich nicht als Root bei Ihrem Linux-System anmelden sollten][1].

## Node-RED

<table>
<thead>
  <tr>
    <th>Port (Instanz)</th>
    <th>Benutzername</th>
    <th>Passwort</th>
    <th>Beschreibung</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">1884 (Gruppe1)</td>
    <td>Gruppe1</td>
    <td>password</td>
    <td>Benutzer mit uneingeschränktem Zugriff auf die Node-RED-Instanz</td>
  </tr>
  <tr>
    <td>Gast</td>
    <td>password</td>
    <td>Benutzer, der nur Lesezugriff hat</td>
  </tr>
  <tr>
    <td rowspan="2">1885 (Gruppe2)</td>
    <td>Gruppe2</td>
    <td>password</td>
    <td>Benutzer mit uneingeschränktem Zugriff auf die Node-RED-Instanz</td>
  </tr>
  <tr>
    <td>Gast</td>
    <td>password</td>
    <td>Benutzer, der nur Lesezugriff hat</td>
  </tr>
  <tr>
    <td rowspan="2">1886 (Gruppe3)</td>
    <td>Gruppe3</td>
    <td>password</td>
    <td>Benutzer mit uneingeschränktem Zugriff auf die Node-RED-Instanz</td>
  </tr>
  <tr>
    <td>Gast</td>
    <td>password</td>
    <td>Benutzer, der nur Lesezugriff hat</td>
  </tr>
  <tr>
    <td rowspan="2">1887 (Gruppe4)</td>
    <td>Gruppe4</td>
    <td>password</td>
    <td>Benutzer mit uneingeschränktem Zugriff auf die Node-RED-Instanz</td>
  </tr>
  <tr>
    <td>Gast</td>
    <td>password</td>
    <td>Benutzer, der nur Lesezugriff hat</td>
  </tr>
  <tr>
    <td rowspan="2">1888 (Gruppe5)</td>
    <td>Gruppe5</td>
    <td>password</td>
    <td>Benutzer mit uneingeschränktem Zugriff auf die Node-RED-Instanz</td>
  </tr>
  <tr>
    <td>Gast</td>
    <td>password</td>
    <td>Benutzer, der nur Lesezugriff hat</td>
  </tr>
</tbody>
</table>

***

Zum Ändern der Zugangsdaten für die Node-RED-Instanzen öffnen Sie den `File Manager`.  
Navigieren Sie zum Dateipfad `/home/pi/node-red/groupX` (X durch die jeweilige Nr. der Instanz, die geändert werden soll, ersetzen).  
Öffnen Sie die Datei `settings.js`:  
![filemanager_node_red][filemanager_node_red]  

Suchen Sie den Abschnitt "Securing Node-RED" und ersetzen Sie das Passwort mit einem beliebigen, gehashten Passwort in der Zeile `password` für den gewünschten User:  
![settings_node_red][settings_node_red]  
Achten Sie darauf, dass sie die Anführungszeichen am Anfang und am Ende der Zeile nicht versehentlich löschen!

Um ein beliebiges Passwort zu hashen, öffnen Sie das Terminal und geben folgenden Befehl ein:  
`node-red admin hash-pw BELIEBIGESPASSWORT` (Ersetzen Sie "BELIEBIGESPASSWORT" durch ein Passwort Ihrer Wahl)  
![hash_node_red][hash_node_red]   
Das gehashte Passwort können Sie mit der Maus kopieren, indem Sie die gewünschte Zeile markieren und mithilfe des Kontextmenüs, welches sie mit einem Rechtsklick auslösen, kopieren.  

## phpLiteAdmin

| Passwort | Beschreibung                                                                 |
|----------|------------------------------------------------------------------------------|
| adminPW  | Passwort, welches für den Zugriff auf die Datenbankverwaltung benötigt wird  |  

***
Öffnen Sie den `File Manager`, navigieren Sie zum Pfad `/var/www/html/IoT4School` und öffnen die Datei `phpliteadmin.php`:  
![filemanager_phpliteadmin][filemanager_phpliteadmin]    

Suchen Sie die Zeile `$password` und ersetzen `adminPW` durch das gewünschte, neue Passwort:  
![settings_phpliteadmin][settings_phpliteadmin]  


[raspbi_terminal]: https://user-images.githubusercontent.com/85675092/137394871-d21e840b-c22e-41c1-a9ce-d7b803634f65.png
[filemanager_node_red]: https://user-images.githubusercontent.com/85675092/137399684-4a799361-554c-4f15-8608-b7b6aa3f5b25.png
[settings_node_red]: https://user-images.githubusercontent.com/85675092/137400439-62a1a288-d0cd-4e5c-85df-66faf8d06c83.png
[hash_node_red]: https://user-images.githubusercontent.com/85675092/137401154-4be1d733-396f-45c7-8b81-0220086e1273.png
[filemanager_phpliteadmin]: https://user-images.githubusercontent.com/85675092/137402290-344c2df2-4048-4851-b7fb-ebc06ab62ea1.png
[settings_phpliteadmin]: https://user-images.githubusercontent.com/85675092/137402564-e0ae9025-0af9-4f46-ba07-193fa691fc1a.png

[1]: https://www.thefastcode.com/de-eur/article/why-you-shouldn-t-log-into-your-linux-system-as-root
[node_red_table]: https://user-images.githubusercontent.com/85675092/138543271-869216f0-d901-4117-bd96-f78bf8d1cd04.png