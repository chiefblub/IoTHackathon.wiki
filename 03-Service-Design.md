Zu Beginn des Hackathons stand die Frage, welcher Service mit Business Relevanz und Nutzen für das HHZ durch einen Amazon Dash Button Hack unterstützt oder angeboten werden kann. 

## Problem: Door is closed

Bei einem zu dem Thema durchgeführten Brainstorming, kamen wir auf folgendes Real-World Problem:

_Verschlossene Türen am HHZ und keine vorhandene Klingel um evtl. anwesenden Mitarbeitern im HHZ mit zu teilen, das die Türe geöffnet werden soll._


![Problem](https://github.com/chiefblub/IoTHackathon/blob/master/problem_door_closed.png)

**Problem Bsp.:** Studenten kommen zum HHZ, Türe verschlossen, Studenten unglücklich.



## Lösungsansatz
Zur Lösung dieses Problems durch einen Amazon Dash Button Hack wurde folgendes Value Proposition Canvas erstellt:

![](https://github.com/chiefblub/IoTHackathon/blob/master/Value%20Proposition%20smart%20Doorbell.png)


## Lösung: No more closed doors

Ein Amazon Dash Button Hack ermöglicht in Verbindung mit einem Raspberry PI (als Server), den Dash Button als Wireless Klingel einzusetzen. Das Signal des Dash Buttons wird erfasst und kann als Auslöser für weitere Funktionen dienen.   

**Daraus ergibt sich folgendes Service Design:**

Der Dash Button wird als "Wireless" Klingel an eine Türe angebracht, bei verschlossener Türe kann dieser gedrückt werden, der Server erfasst das Signal und versendet eine Notifikation an einen zuständigen Mitarbeiter, welcher dann die Türe öffnen kann.
![](https://github.com/chiefblub/IoTHackathon/blob/master/no_more_closed_doors.png)

**Bsp.:** Studenten kommen zum HHZ, die Türe ist verschlossen. Sie drücken den Klingelknopf neben der Türe. Ein Mitarbeiter vor Ort bekommt eine Notifikation auf das Smartphone, dass die Klingel gedrückt wurde und zudem noch eine Info an welcher Türe geklingelt wurde und kann die Türe öffnen. Studenten kommen in das HHZ Gebäude und sind glücklich.

## Vorteile der "smart Doorbell" gegenüber einer herkömmlichen Klingel:
* Kann ohne weitere Umbauten an einer Türe angebracht werden, da sie keine Verkabelung benötigt.
* Es gibt keinen "lauten" Klingelton, welcher zum Bsp. am HHZ die Vorlesungen oder andere Aktivitäten stören würde.
* Nur vorher festgelegte Personen bekommen eine Notifikation auf Ihren E-Mail Account oder direkt auf Ihr Smartphone.
* Es können auch größere Gebäude und Areale damit abgedeckt werden, da die Notifikation auf dem Smartphone unabhängig vom Standort empfangen werden kann. 
* Viele weitere Funktionen können mit dem Drücken der smarten Klingel verknüpft werden, wie z.B. eine Kamera, welche beim Drücken der Klingel zusätzlich zur Notifikation noch ein Bild mitschickt.



