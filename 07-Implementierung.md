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

1. Datei "dash.py": 
2. Datei "send_mail.py": 

