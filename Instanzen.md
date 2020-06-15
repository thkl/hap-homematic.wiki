Die Verwaltung von Geräten in HomeKit geschieht normalerweise in Räumen. Ein Gerät selber kann aber nicht den Raum, in dem es sich befindet, an HomeKit liefern. Das heisst alle Geräte in HAP-HomeMatic würden in HomeKit in einem Raum erscheinen. 
Das ist recht unpraktisch, da ja zum einen die meisten Geräte schon in der CCU einem Raum zugeordnet wurden und jetzt wiederum in HomeKit neu auf Räume verteilt werden müssen.

Daher bietet HAP-HomeMatic sog. Instanzen an. Eine Instanz ist nichts anderes als ein HomeKit Gerät mit der Eigenschaft, das dieses wiederum andere Geräte in sich vereint. In HomeKit heisst so ein Gerät eine Bridge.

Eine HomeKit Bridge kann einem Raum zugeordnet werden, alle anschließend an dieser Bridge veröffentlichten Geräte werden von HomeKit automatisch diesem Raum zugeordnet.

Dies kann man sich mit HAP-HomeMatic zu nutze machen, in dem zu erst für alle in der CCU vorhandenen Räume eine Instanz erzeugt wird. Diese Instanz kann gleich mit einem Raum verknüpft werden. Damit schlägt HAP-HomeMatic dann gleich die richtige Instanz vor wenn ein neues Gerät für HomeKit erzeugt wird.


Zu Anlegen nutze entweder den Installations Wizzard (dieser erscheint beim ersten Start bzw. so lange noch keine Geräte veröffentlicht wurden) oder lege die Instanzen nachträglich über das WebUI an.

Alle neu eingerichteten Instanzen werden zuerst ohne Geräte in HomeKit veröffentlicht. Das dient dazu, das Du sie leer einem Raum zuordnen kannst und nicht alle Geräte manuell ebenso in diesen Raum verschieben musst. 
Um die Geräte einer Instanz in HomeKit zu veröffentlichen aktiviere im Menü HomeKit Instanzen / Einstellungen die Checkbox für die gewünschte Instanz. 