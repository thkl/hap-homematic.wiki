## Vorbereitung
Sofern eine neue [HomeKit Instanz](https://github.com/thkl/hap-homematic/wiki/Instanzen) gewünscht ist, diese zunächst unter "Homekit Instanzen / Instanzen bearbeiten" definieren.
## Konfiguration
1. Im ersten Schritt ein neues Gerät anlegen und den gewünschten HmIP-PSM mit Kanal 3 "auswählen".
2. Im nächsten Schritt lässt sich der Service (Switch/Valve) und der gewünschte Subtyp (Schalter, Steckdose, ...) definieren. Zuletzt ist die gewünschte Homekit Instanz auswählen.
![](https://github.com/thkl/hap-homematic/raw/master/doc/wiki/Steckdose-NewService.png)

3. Sofern die Energiewerte für die Eve App ausgelesen werden sollen, muss auch der Kanal 6 als Gerät definiert werden, indem die ersten beiden Schritte wiederholt werden.
## Nachbereitung
Bei einer neuen Homekit Instanz müssen die Geräte noch veröffentlicht werden: "Homekit Instanzen / Einstellungen"
