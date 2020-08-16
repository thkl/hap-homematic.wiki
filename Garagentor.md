Der Garagentor Service bezieht seine Informationen aus mehreren CCU Geräten.
Er wird daher als neues "**Besonderes Gerät**" erstellt.
![](https://github.com/thkl/hap-homematic/raw/master/doc/wiki/Garagentor-NewService.png)
**Achtung: Bitte vorher eine Datensicherung machen. Eine falsche Konfiguration des Garagentors führt schnell zum Verlust der Gesamtkonfiguration!**
[Issue #121](https://github.com/thkl/hap-homematic/issues/121)

## Konfiguration
Ein Blick auf die existierende [Parameterliste](https://github.com/thkl/homebridge-homematic/wiki/Garagentor) hilft bei der Konfiguration. Bei mir sind ein Aktor HM-LC-Sw1-Pl-CT-R1 und ein Sensor HMIP-SWDO in Verwendung.<br>
Die richtigen Adressen und Stati können aus der Homematic CCU über das XMLAPI Plugin ausgelesen werden: <br>
> http://IP-DER-CCU/addons/xmlapi/statelist.cgi 

Dies ist wichtig, da z.B. der o.g. Aktor über true/false, der o.g. Sensor über 1/0 Werte arbeitet.<br><br>

Pflichtfelder sind:
* Adresse des Sensors, welcher eine geschlossene Tür anzeigt, z.B. HmIP-RF.0000DA00000000:1.STATE
* Wert des Sensors, welcher eine geschlossene Tür anzeigt , z.B. 0
* Adresse des Aktors, welcher die Tür öffnet, z.B. BidCos-RF.OEQ0000000:1.STATE

Hinweis: in meiner CCU sorgt ein Programm dafür, dass der o.g. Aktor 1s nach Öffnen wieder schließt. <br>

Bei noch mit angegeben:
* Die Nachricht (JSON) welche zum Öffnen Aktor gesendet wird: {"on": true, "off": false} 
* Wenn der Aktor nur einen Impuls benötigt kann eine Einschaltzeit in der Message hinzugefügt werden: {"on":true,"onTime":1}
 (Hier wird der Aktor nach 1 Sek wieder ausgeschalten.)
* Zeit Sensor Neuabfrage (sek): 5

WICHTIG: 
* graue Beispielwerte bitte entfernen, damit das config.json nicht korrupt wird. 
* sämtliche Eingaben ohne " "

Am Ende die HAP Instance auswählen - z.B. "Homematic Garage". Diese muss allerdings vor der Konfiguration angelegt werden.<br>
Wenn die [HomeKit Instanz](https://github.com/thkl/hap-homematic/wiki/Instanzen) neu erstellt wurde muss sie unter "Homekit Instanzen / Einstellungen" noch veröffentlicht werden, damit die Geräte in der Apple Home oder Eve App sichtbar werden.<br>
![](https://github.com/thkl/hap-homematic/raw/master/doc/wiki/Garagentor-PublishDevice.png)
<br>

## Manueller Modus:
Wenn das Garagentor "wie von selbst aus der Liste verschwindet" lohnt sich ein Blick auf das config.json, 
insbesondere weil Default Werte wie das Delay bei jedem "Bearbeiten" wieder ins json geschrieben werden.<br>
Zu finden unter 
`/usr/local/etc/config/addons/hap-homematic`<br>
Dafür muss ggf. in der CCU noch SSH freigeschaltet werden (Systemsteuerung - Sicherheit).<br>

Bei mir sieht das so aus:<br>
   `"name": "Garagentor",`<br>
   `"Service": "HomeMaticSPGarageDoorAccessory",`<br>
   `"instance": "fb347482-bcaf-4a85-a6b8-0c1c5e426ace",   <br>`
   `"settings": {`<br>
    `"state_sensor_close": "0",`<br>
    `"state_sensor_open": "",`<br>
    `"delay_actor_open": null,`<br>
    `"delay_actor_close": null,`<br>
    `"message_actor_open": "{\"on\": true, \"off\": false}",`<br>
    `"message_actor_close": "",`<br>
    `"sensor_requery_time": 5,`<br>
    `"address_actor_open": "BidCos-RF.OEQ0000000:1.STATE",`<br>
    `"address_sensor_close": "HmIP-RF.0000DA00000000:1.STATE"`<br>
   `}`<br>
<br>
Dran denken, den HAP Service neu zu starten (unter "Internes")