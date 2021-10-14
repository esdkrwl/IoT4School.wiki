# Zugangsdaten für die verschiedenen IoT4School-Komponenten

Im folgenden finden Sie eine Auflistung der im IoT4School-Systemabbild vorkonfigurierten Zugangsdaten sowie Informationen darüber,  
wie sich diese für die jeweilige Komponente anpassen lassen.

Die Abschnitte sind nach den folgenden, im Abbild vorhandenen Komponenten, unterteilt:
* Raspberry Pi
* Node-RED
* phpLiteAdmin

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

[raspbi_terminal]: https://user-images.githubusercontent.com/85675092/137394871-d21e840b-c22e-41c1-a9ce-d7b803634f65.png
[1]: https://www.thefastcode.com/de-eur/article/why-you-shouldn-t-log-into-your-linux-system-as-root