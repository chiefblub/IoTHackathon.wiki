# IoT Methoden

## Living Lab
Mit der Vision das HHZ zu einem Living Lab zu machen in der sich Applikationen kontinuierlich weiterentwickeln, wurde die Living Lab Entwicklungsmethode verwendet. 

* **Co-Creation:** Die Entstehung der Idee kam dem Team bei einem alltäglichen und wiederkehrenden Problem auf. Wie schon unter dem Punkt „Service Design“ beschrieben standen wir beim HHZ vor verschlossenen Türen und wussten nicht weiter. Aufgrund einer fehlenden Klingel bestand keine Möglichkeit auf uns aufmerksam zu machen. Wir haben uns mit dem Problem auseinandergesetzt, in der Runde diskutiert und sind durch eine Brainstorming Sessions auf die kostengünstige und schnell umsetzbare Alternative mit den Dash Buttons gekommen.

* **Exploration + Experimtation:** An dieser Stelle haben wir die ersten Dash Buttons konfiguriert, den Rasperry Pi eingerichtet und unser eigenes Netzwerk mit dem zur Verfügung gestellten Router aufgebaut. Nachdem alles konfiguriert und miteinander verknüpft worden ist, haben wir die erste Funktion auf einen Dash Button implementiert und getestet. Nach erfolgreicher Testphase wurde der nächste Dash Button mit einer anderen Funktionalität eingerichtet und getestet.

* **Evaluation:** Die erste Evaluation fand bei uns während der Livedemo statt. Weitere Feedback Runden können beispielsweise über einzelne Workshops stattfinden oder durch die täglich Nutzung der Dash Buttons.

## Design Prinzipien
Bei der Entwicklung der IoT Architektur sind wir nach den Design Prinzipien, welche in der Vorlesung vermittelt worden sind vorgegangen.

* **Unsichtbarkeit:** Bis auf den Dash Button läuft der Service im Hintergrund und ist somit nicht sichtbar.
* **Manueller Vorrang:**  Durch die Betätigung des Dash Buttons wird der vordefinierte Code ausgeführt, somit muss keine automatische Überschreibung der Einstellungen vorgenommen werden.
* **Feedback:**  Anhand der festgelegten Person, welche benachrichtigt wird und des hinzugefügten Zeitstempels ist es immer nachvollziehbar, wann und wo der Dash Button betätigt worden ist.
