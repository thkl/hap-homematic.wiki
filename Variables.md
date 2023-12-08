<table>
<tr>
    <td> <a href="#variables">Variables</a></td>
  <td> <a href="#variable-requery-time">Variable requery time</a></td>
  <td><a href="#factor">Factor</a></td>
  <td><a href="#trigger">Trigger</a></td>
  <td><a href="#presence-detector">Presence detector</a></td>
</tr>
</table>   

***
## Variables
To add and map a CCU variable to a room (HAP instance, bridge), 
- [x] choose `Variables` in the left menubar and click on the `New`-button on the right bottom.   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_Variables_rev0.PNG" alt="Variables" width="500"/>   

In the upcoming pop-up   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_Variables2_rev0.PNG" alt="Variables" width="500"/>   

- [x] change the variable name to be appeared in HomeKit in the field `HomeKit Name`,
> :bulb: Try to choose a self-speaking name. There is no need to indicate the room in the device name, as it will combine within iOS by HomeKit itself. However no special character (Umlaute, Sonderzeichen) please!
- [x] assign a [`Service`](#services) from the context-sensitive drop-down field (please find the description of a `Service` below the selection),
- [x] assign a `Instance` from the drop-down field to map to the correct room in HomeKit,
- [x] select a [`Subytype of device`](#subytypes-of-devices) from the context-sensitive drop-down field (if applicable, only appears, when more than 1 possibility is existing)   

### Variable requery time
`Variable requery time` can be defined in minutes as the variable will be queried again to fetch a new data.
### Factor
A `Factor` can be defined as well, as e.g. Eve wants kwH. The value of your variable will be multiplied with this factor, so here u are able to do the math. If HomeMatic counts in Wh, 1000 would be a good factor to apply in kwh.
### Trigger
Due to the fact, that your ccu will not sent a message to hap when a variable will change its value, we have to build a helper.
HAP will use a virtual key from your CCU for that helper.
This key will be monitored by HAP. So HAP is able to detect when its time to reload the variables.   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_Variables3_rev0.PNG" alt="Variables trigger" width="900"/>   

- [x] Select a Virtual Key from CCU in the drop-down field, which is dedicated only for HAP-HomeMatic,
- [x] and check-mark `Create/Update the CCU helper program.`   

The program to manage all this is build by HAP_HomeMatic automatically.  
To validate in your CCU.WebUI, you will find afterwards a program called _\_hap\_autotrigger\__.   

### Presence detector
One good example of an variable could be *presence* (german: *Anwesenheit*). Some people are using for the detection the CCU Addon "[HM-pdetect](https://homematic-forum.de/forum/viewtopic.php?f=18&t=23907)" in combination with a FritzBox.   
Another popular possibility is the iOS-app PocketControl, which sets also a CCU variable with Geofencing support.   
> :information_source: Nevertheless details of how to set a presence variable within the CCU is part of the different respective solutions. Within HAP-HomeMatic, any kind of a CCU variable could be used to connect to HomeKit, as described above.
***
