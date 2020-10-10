The garage door service retrieves information from several CCU devices. Thus, a garage door is created as "Special device".
![](https://github.com/thkl/hap-homematic/raw/master/doc/wiki/Garagentor-NewService.png)
**Warning: Please create a backup first. A wrong configuration might lead to a corrupt overall setup of your HAP!**
[Issue #121](https://github.com/thkl/hap-homematic/issues/121)

## Configuration
If applicable, please create a new [HomeKit Instance](https://github.com/thkl/hap-homematic/wiki/Instanzen)for your garage door and enable the publication (HomeKit Instances / Settings) in order to see the garage door later in the Apple Home or Eve App.<br>
![](https://github.com/thkl/hap-homematic/raw/master/doc/wiki/Garagentor-PublishDevice.png)
<br>

A table of existing parameters [Parameterliste](https://github.com/thkl/homebridge-homematic/wiki/Garagentor) helps for the configuration. 
In below configuration, the actor HM-LC-Sw1-Pl-CT-R1 and sensor HMIP-SWDO are used.<br>

The correct addressed of the devices are linked by the "Select" button.

This is important, as e.g. the actor is using true/false, but the sensor 1/0 values.<br><br>

Mandatory values are:
* The address of the sensor for the closed garage door, e.g. HmIP-RF.0000DA00000000:1.STATE
* The value of the sensor for the closed garage door , e.g. 0
* The address of the actor which opens the garage door, e.g. BidCos-RF.OEQ0000000:1.STATE

Remark: My CCU has an internal program for closing the actor within 1s after opening. <br>

Additional configuration:
* The message (JSON) for open actor: {"on": true, "off": false} 
* If the actor only requires an impulse, an onTime can be added to the message: {"on":true,"onTime":1}
 (In this example, the actor will be closed after 1s)
* Sensor requery time (sec): 5

Important: 
* Please remove all grey sample values, as otherwise the configuration will get corrupt. 
* All values without " "

Finally select the HAP Instance - z.B. "Homematic Garage" and "Finish" the configuration.

## Manual configuration:
Especially when the garage door disappears from your list of devices or from the HAP-Homematic page, please check the config.json, 
because default values such as the "Delay" are written into the json with every "Edit".<br>
The file can be found at 
`/usr/local/etc/config/addons/hap-homematic`<br>
Potentially SSH must be activated in the CCU (Control Panel - Security).<br>

Below my config.json:<br>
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
Remember to restart the HAP Service after any change ("Internals / Restart HAP Service")