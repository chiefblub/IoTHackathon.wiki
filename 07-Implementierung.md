**Schritt 1: Einrichtung Raspberry Pi**

1. Raspian auf dem Raspberry Pi installieren
2. Raspberry Pi an das Netzwerk per LAN Kabel anschließen

**Schritt 2: Einrichtung Dash Button**

1. Sowohl Smartphone als auch Raspberry Pi müssen sich im gleichen Netz befinden
2. Amazon App für iOS/Android auf dem Smartphone installieren
3. Login mit Prime Account
4. Für die Button Konfiguration diesen Pfad folgen: Menü -> Mein Konto -> Dash-Geräte -> Ein neues Gerät einrichten -> Zustimmen und Loslegen
5. Bluetooth aktivieren
6. Den Dash Button 6 Sekunden lang gedrückt halten und mit dem Smartphone verbinden
7. Netzwerk wählen
8. Im letzten Schritt der Konfiguration das Fenster schließen und kein Produkt auswählen

**Schritt 3: Module für Python installieren**

1. Scapy installieren um Netzwerk Sniffer nutzen zu können: 
`sudo apt install python-scapy tcpdump`

2. Request installieren um HTTP Aufrufe tätigen zu können: 
`sudo apt install python-requests`

**Schritt 4: MAC-Adresse des Dash Buttons herausfinden**

Im Log des Routers werden alle Geräte die sich im Netz befinden angezeigt. Da in unserem Fall wenige Geräte mit dem Netzwerk verbunden waren, haben wir die MAC-Adressen der Dash Buttons schnell herausbekommen.  

**Schritt 5: Code schreiben und ausführen**

Mit dem Befehl `sudo dash.py` wird die Datei "dash.py" gestartet. 

1. "dash.py": 

Die Funktion `sniff()` horcht das Netzwerk und reagiert beim Signal „udp“, der von den zwei zuvor im Code eingegebenen MAC-Adressen (zwei Dash Buttons) kommt. Die MAC-Adressen sind zur Differenzierung in zwei verschiedenen Variablen abgespeichert: `button_pressed_dash1` und `button_pressed_dash2`. Je nachdem welcher Button gedrückt wird, wird entweder die Funktion `button_pressed_dash1()` oder `button_pressed_dash2()` aufgerufen. Die Funktion `button_pressed_dash1()` ruft die Funktion `send_mail()` auf und versendet eine Email an die in den Parametern übergebene Adresse. Die Funktion `button_pressed_dash2()` ruft die gleiche Funktion auf sowie zusätzlich einen IFTTT Service. Dies erfolgt über einen http-Aufruf. Um diesen machen zu können wird die Funktion `request.get()` verwendet. Je nach Link Übergabe wird der entsprechende Service ausgeführt. In unserem Fall wird automatisch Musik auf einem Android Gerät abgespielt. 

2. "send_mail.py": 

In dieser Datei sind alle Mail Server Einstellungen hinterlegt. 
