![](https://github.com/chiefblub/IoTHackathon/blob/master/Architektur_IoT.PNG)

**Architektur Beschreibung: **

Die Netzwerktopologie besteht aus drei verschiedenen Elementen: Raspberry Pi, Dash Button und Router. Mit dem Klick auf einen Dash Button wird eine Verbindung mit dem WLAN aufgebaut. Jeder Button hat seine eigene IP Adresse und sendet ein Netzwerkpaket mit einem ARP request. Die request Signale haben bestimmte Muster und können abgefangen werden. Der Raspberry Pi ist per Netzwerkkabel am Router angeschlossen. Mit einem Sniffer horcht er das ganze Netzwerk und führt je nach Mustererkennung Befehle aus. 

**Benutzte Hard- und Software: **

* Raspberry Pi
* Dash Button
* Smartphone
* Python
* IFTTT Services
* Gmail Account
