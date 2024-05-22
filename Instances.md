<table>
<tr>
    <td> <a href="#room-concept">Room concept</a></td>
  <td> <a href="#creating-hap-instances-for-each-room">Creating HAP instances for each room</a></td>
  <td><a href="#adding-hap-instance-in-homekit-as-a-bridge">Adding HAP instance in HomeKit as a bridge </a></td>
</tr>
</table>   

***
## Room concept
HAP, the Homekit Accessory Protocol, does not know a room concept. 
So when you add one or more devices to a bridge the will appear at the same room as the bridge in your HomeKit client application. Thereof the user experience will be very confused, once you have more than a few devices, you want to integrate.   

To overcome, HAP-HomeMatic is concepted to fire up multiple bridges (so called HAP instances). 
In the next steps we will creating instances in HAP-HomeMatic, link each of them to a specific HomeMatic-room and integrate them afterwards as so called bridges within HomeKit in a iOS app (e.g. Apple Home or Eve) - meaning one bridge per room.

## Creating HAP instances for each room
- [x] During the installation wizzard you may add a instance for each of your rooms, add these instances to HomeKit and put them into rooms. 
> :information_source: From this time on adding a new device to an instance will place this device into the same room as your HAP instance (so called Bridge within HomeKit).

To add an HAP instance, 
- [x] choose `Edit HomeKit instance` in the left menubar and click on the `New`-button on the right bottom,
- [x] enter the room name to be appeared in HomeKit in the field `HomeKit instance name`, avoid any special characters!
- [x] assign the `HomeMatic room` from the drop-down field,
- [x] and repeat the last three steps for each room you want to use within your HomeKit app:  

<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HAP_instances_rev0.PNG" alt="HAP instance picture" width="900"/>

- [x] After pushing the `Finish`-button, the new instance will be created and appears in the HomeKit-Instances list. The PIN given here you will need in the next step within your iOS app:  
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HAP_instances_floor_rev0.PNG" alt="HAP instance floor pictur" width="900"/>      

## Adding HAP instance in HomeKit as a bridge 
Our new room "Flur/floor" is now within HAP-HomeMatic as a HAP instance available.
- [x] On the receiver side, meaning in our HomeKit app like Home or Eve, we need to add the instance as a new so called bridge, recognized as a room within iOS:
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_iOS-bridge1_rev0.PNG" alt="Bridge steps1-3" width="900"/>      

- [x] Please enter under 5. the PIN given from your HomeKit-Instances list.    

<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_iOS-bridge2_rev0.PNG" alt="Bridge steps4-6" width="900"/>   


> :information_source: From revision 0.55 onwards, a QR-code for easier adding to HomeKit will be provided. The link to the supercode can be accessed by clicking on the link in the list.   
> <img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_QR-code_rev0.png" alt="QR code" width="300"/>

***
