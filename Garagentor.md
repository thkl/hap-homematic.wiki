Der Garagentor Service bezieht seine Informationen aus mehreren CCU Geräten.
Er wird daher als neues "**Besonderes Gerät**" erstellt.

Achtung: Bitte vorher eine Datensicherung machen. Eine falsche Konfiguration des Garagentors führt schnell zum Verlust der Gesamtkonfiguration!
[Issue #121](https://github.com/thkl/hap-homematic/issues/121)

## Konfiguration
-- Bild fehlt noch --
Ein Blick auf die existierende [Parameterliste](https://github.com/thkl/homebridge-homematic/wiki/Garagentor) hilft bei der Konfiguration. Bei mir sind ein Aktor HM-LC-Sw1-Pl-CT-R1 und ein Sensor HMIP-SWDO in Verwendung.
Hinweis: Ein Programm in der CCU stellt sicher, dass der Aktor nach Auslösen innerhalb 1s wieder ausgeschaltet ist.

Pflichtfelder sind:
* Adresse des Sensors, welcher eine geschlossene Tür anzeigt, z.B. HmIP-RF.0000DA00000000:1.STATE
* Wert des Sensors, welcher eine geschlossene Tür anzeigt , z.B. 0
* Adresse des Aktors, welcher die Tür öffnet, z.B. BidCos-RF.OEQ0000000:1.STATE

Bei noch mit angegeben:
* Die Nachricht (JSON) welche zum Öffnen Aktor gesendet wird: {"on": true, "off": false} 
* Zeit Sensor Neuabfrage (sek): 18

Die richtigen Adressen und Stati können aus der Homematic CCU über das XMLAPI Plugin ausgelesen werden: http://IP-DER-CCU/addons/xmlapi/statelist.cgi

WICHTIG: 
* graue Beispielwerte bitte entfernen, damit das config.json nicht korrupt wird. 
* sämtliche Eingaben ohne " "
* die json Nachricht kann entweder 1, 0 oder true/false haben. Dies ist vom Typ des Aktors/Sensors (Hm oder HmIP) abhängig. 

Am Ende die HAP Instance auswählen - bei mir "Homematic Garage", da HAP_Homematic die Raumzuordnung aus der CCU übernommen hat.
-- Bild fehlt noch --
Wenn die Instanz neu erstellt wurde muss sie unter "Homekit Instanzen / Einstellungen" noch veröffentlicht werden, damit die Geräte in der Apple Home oder Eve App sichtbar werden.
-- Bild fehlt noch --

## Manueller Modus:
Wenn das Garagentor "wie von selbst aus der Liste verschwindet" lohnt sich ein Blick auf das config.json - 
Insbesondere weil Default Werte wie das Delay bei jedem "Bearbeiten" wieder ins json geschrieben werden.
Zu finden unter 
`/usr/local/etc/config/addons/hap-homematic`
Dafür muss ggf. in der CCU noch SSH freigeschaltet werden (Systemsteuerung - Sicherheit)
Dran denken, den HAP Service neu zu starten (unter "Internes")