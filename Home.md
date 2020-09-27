_-under construction_

<h1 style="display:inline"><img src="https://github.com/thkl/hap-homematic/blob/master/doc/HAP-HomeMatic_LogoBlue.png" style="float:left;"> HAP-HomeMatic - WIKI</h1>

### [`HAP-HomeMatic`](https://github.com/thkl/hap-homematic) is a lightweight add-on for the CCU3 and Rasperrymatic to access your HomeMatic devices from HomeKit.  
_Note: If you are searching for a homebridge version, please find there the add-on [`homebridge-homematic`](https://github.com/thkl/homebridge-homem_atic)._

****
### Table of contents
* [Prerequisites](#prerequisites) 
   1. [Issues and not supported devices](#issues-and-not-supported-devices)
* [Installation](#installation)
   1. [CCU-firewall](#ccu-firewall)
* [Getting started](#getting-started)
   1. [HTTPS and CCU-User-Management](#https-and-ccu-user-management)
* [Room concept](#room-concept)
   1. [Creating HAP instances for each room](#creating-hap-instances-for-each-room)
   1. [Adding HAP instance in HomeKit as a bridge](#adding-hap-instance-in-homekit-as-a-bridge)
* [Devices](#devices)
   1. [Publishing settings](#publishing-settings)
   1. [Mapping devices to instances](#mapping-devices-to-instances)
* [Variables](#variables)
   1. [Variable requery time](#variable-requery-time)
   1. [Factor](#factor)
   1. [Trigger](#trigger)
   1. [Presence detector](#presence-detector)
* [Programs](#programs)
* [Special devices](#special-devices)
   1. [CCU Duty Cycle](#ccu-duty-cycle)
   1. [CCU Temperature](#ccu-temperature)
   1. [FakeGato History](#fakegato-history)
   1. [Multi channel push button](#multi-channel-push-button)
   1. [Multi Channel Virtual Key](#multi-channel-virtual-key)
   1. [Garage door](#garage-door)
   1. [HTTP Call](#http-call)
* [Internals](#internals)
   1. [Settings](#Settings)
   1. [Support](#support)
   1. [Changelog](Changelog)
   1. [Debugging mode](#debugging-mode)
   1. [Download log](#download-log)
   1. [HTTP Call](#http-call)
* [Glossary](#glossary)
   1. [Services](#services)
   1. [Subytypes of devices](#subytypes-of-devices)

***
### Prerequisites

| Supported | Limits |
| --- | --- |
| [CCU3](https://www.homematic-ip.com/produkte/detail/smart-home-zentrale-ccu3.html) | CCU2 model or older is <u>not</u> supported |
| [Rasperrymatic](https://github.com/jens-maus/RaspberryMatic) | No additional hardware/software is needed |

#### Issues and not supported devices
* For devices not supported yet
* or s.th. is not working properly,
please open an issue [here](https://github.com/thkl/hap-homematic/issues/new).
****
### Installation
Download the hap-homematicXXXXX.tar.gz file from [`latest release`](https://github.com/thkl/hap-homematic/releases/latest) of HAP-HomeMatic and install it via system preferences in the HomeMatic/ Rasperymatic-WebUI. The add-on will install all other needed software dependencies and you will have a HomeKit button in your system preference page after a restart of the CCU. This may take a few minutes.

#### CCU-firewall
> Please ensure, that your CCU-firewall allows/does not block the usage of the following needed ports:
* 9874 -> Config WebUI
* 9875 -> RPC event server
* 9876 -> RPC event server CuxD (optional)
* 9877..n HAP Instance 0 .. n

****

### Getting started
- [x] With a click on the new `HomeKit-Button `in your CCU-systempreferences, who will be redirected to the HAP-Homematic-Config-Web-UI.   
- [x] If you prefer to enter manually, try `http://IP-of-homematic-raspi:9874/`.

_Once you have entered the site, an assistant will welcome you._ :thumbsup:

#### HTTPS and CCU-User-Management
Nevertheless, if you are you are using **HTTPS** and/or **CCU-User-Management**, a first step should be:
> * Usage of **HTTPS**-version of your CCU-WebUI-page: Enable `HTTPS` also for the HAP-HomeMatic configuration page.                                  
 HAP-HomeMatic will use the self-signed TLS-certificate from your CCU.
> *  Usage of **CCU-user-management** as an optional **AUTHENTIFICATION** for HAP-HomeMatic: If option is turned on, you have to call as <u>CCU-admin</u> the configuration page from your CCU-WebUI-system preference page to use a valid session. Other users are excluded.
> * <img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HTTPS-AUTHENTIFICATION_rev0.PNG" alt="HTTPS-AUTH-Picture" width="500"/>
***
### Room concept
HAP, the Homekit Accessory Protocol, does not know a room concept. 
So when you add one or more devices to a bridge the will appear at the same room as the bridge in your HomeKit client application. Thereof the user experience will be very confused, once you have more than a few devices, you want to integrate.   

To overcome, HAP-HomeMatic is concepted to fire up multiple bridges (so called HAP instances). 
In the next steps we will creating instances in HAP-HomeMatic, link each of them to a specific HomeMatic-room and integrate them afterwards as so called bridges within HomeKit in a iOS app (e.g. Apple Home or Eve) - meaning one bridge per room.

### Creating HAP instances for each room
- [x] During the installation wizzard you may add a instance for each of your rooms, add these instances to HomeKit and put them into rooms. 
> From this time on adding a new device to an instance will place this device into the same room as your HAP instance (so called Bridge within HomeKit).

To add an HAP instance, 
- [x] choose `Edit HomeKit instance` in the left menubar and click on the `New`-button on the right bottom,
- [x] enter the room name to be appeared in HomeKit in the field `HomeKit instance name`,
- [x] assign the `HomeMatic room` from the drop-down field,
- [x] and repeat the last three steps for each room you want to use within your HomeKit app:  

<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HAP_instances_rev0.PNG" alt="HAP instance picture" width="900"/>

- [x] After pushing the `Finish`-button, the new instance will be created and appears in the HomeKit-Instances list. The PIN given here you will need in the next step within your iOS app:  
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HAP_instances_floor_rev0.PNG" alt="HAP instance floor pictur" width="900"/>      

### Adding HAP instance in HomeKit as a bridge 
Our new room "Flur/floor" is now within HAP-HomeMatic as a HAP instance available.
- [x] On the receiver side, meaning in our HomeKit app like Home or Eve, we need to add the instance as a new so called bridge, recognized as a room within iOS:
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_iOS-bridge1_rev0.PNG" alt="Bridge steps1-3" width="900"/>      

- [x] Please enter under 5. the PIN given from your HomeKit-Instances list.    

<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_iOS-bridge2_rev0.PNG" alt="Bridge steps4-6" width="900"/>

***

### Devices

After we have integrated all for the moment needed instances with rooms through bridges to the HomeKit-app,
we need to enable, that devices within a instance will be published to Homekit.

#### Publishing settings
> Note: This can be also done later, clause-by-clause. It should not be done before the bridge is linked to HomeKit, otherwise each device needs to be mapped within HomeKit manually.

<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_publish-settings_rev0.PNG" alt="Publish settings" width="900"/>

#### Mapping devices to instances

To add and map a device to a room (HAP instance, bridge), 
- [x] choose `Devices` in the left menubar and click on the `New`-button on the right bottom,
- [x] change the device name to be appeared in HomeKit in the field `HomeKit Device name`,
> Try to choose a self-speaking name. There is no need to indicate the room in the device name, as it will combine within iOS by HomeKit itself.
- [x] assign a [`Service`](#services) from the context-sensitive drop-down field (please find the description of a `Service` below the selection),
- [x] select a [`Subytype of device`](#subytypes-of-devices) from the context-sensitive drop-down field (if applicable, only appears, when more than 1 possibility is existing),
- [x] and last but not least, map to the room (`HAP-instance`) whereas it should appear in iOS and press `Finish`.   
> Note: It is possible to assign a device to more than 1 room/ instance by using the `Add to another instance`-button.   

> A few seconds later, the device should appear in the respective room within you iOS app. Congratulations :thumbsup:  

- [x] Repeat this steps for each device in a room you want to use within your HomeKit app. 
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HAP_devices0_rev0.PNG" alt="Device  adding" width="900"/>   

> Note: You can change the settings per device at any time, when you press the `Edit`-button beside each device in the list.
***
### Variables
To add and map a CCU variable to a room (HAP instance, bridge), 
- [x] choose `Variables` in the left menubar and click on the `New`-button on the right bottom.   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_Variables_rev0.PNG" alt="Variables" width="500"/>   

In the upcoming pop-up   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_Variables2_rev0.PNG" alt="Variables" width="500"/>   

- [x] change the variable name to be appeared in HomeKit in the field `HomeKit Name`,
> Try to choose a self-speaking name. There is no need to indicate the room in the device name, as it will combine within iOS by HomeKit itself.
- [x] assign a [`Service`](#services) from the context-sensitive drop-down field (please find the description of a `Service` below the selection),
- [x] assign a `Instance` from the drop-down field to map to the correct room in HomeKit,
- [x] select a [`Subytype of device`](#subytypes-of-devices) from the context-sensitive drop-down field (if applicable, only appears, when more than 1 possibility is existing)   

#### Variable requery time
`Variable requery time` can be defined in minutes as the variable will be queried again to fetch a new data.
#### Factor
A `Factor` can be defined as well, as e.g. Eve wants kwH. The value of your variable will be multiplied with this factor, so here u are able to do the math. If HomeMatic counts in Wh, 1000 would be a good factor to apply in kwh.
#### Trigger
Due to the fact, that your ccu will not sent a message to hap when a variable will change its value, we have to build a helper.
HAP will use a virtual key from your CCU for that helper.
This key will be monitored by HAP. So HAP is able to detect when its time to reload the variables.   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_Variables3_rev0.PNG" alt="Variables trigger" width="900"/>   

- [x] Select a Virtual Key from CCU in the drop-down field, which is dedicated only for HAP-HomeMatic,
- [x] and check-mark `Create/Update the CCU helper program.`   

The program to manage all this is build by HAP_HomeMatic automatically.  
To validate in your CCU.WebUI, you will find afterwards a program called _\_hap\_autotrigger\__.   

#### Presence detector
One good example of an variable could be *presence* (german: *Anwesenheit*). Some people are using for the detection the CCU Addon "[HM-pdetect](https://homematic-forum.de/forum/viewtopic.php?f=18&t=23907)" in combination with a FritzBox.   
Another popular possibility is the iOS-app PocketControl, which sets also a CCU variable with Geofencing support.   
> Nevertheless details of how to set a presence variable within the CCU is part of the different respective solutions. Within HAP-HomeMatic, any kind of a CCU variable could be used to connect to HomeKit, as described above.
***

### Programs
To add and map a `program` to a room (HAP instance, bridge), 
- [x] choose `Programs` in the left menubar and click on the `New`-button on the right bottom.   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_iOS-Programs_rev0.PNG" alt="Programss" width="500"/>   

In the upcoming pop-up   
- [x] change the `HomeKit name` to be appeared in HomeKit in the field `HomeKit Name`.
> As always, try to choose a self-speaking name. There is no need to indicate the room in the device name, as it will combine within iOS by HomeKit itself.
- [x] Assign a `Instance` from the drop-down field, to map to the correct room in HomeKit.

***
### Special devices
To add and map a `special device` to a room (HAP instance, bridge), 
- [x] choose `Special devices` in the left menubar and click on the `New`-button on the right bottom.

In the following, you will find a non-exhausting list of different examples of next steps to configure `special devices`:

#### CCU Duty Cycle
In the upcoming pop-up  
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_special-devices_DC_rev0.PNG" alt="Duty Cycle" width="500"/>
- [x] change the `HomeKit Device name` to be appeared in HomeKit, e.g. *Duty Cycle CCU*,
- [x] Select a `Service` *HomeMaticSPCCUDutyCycleAccessory* from the drop-down field and
- [x] map to the correct room in HomeKit by choosing the corresponding `Instance`.   
> Note: It is possible to assign a device to more than 1 room/ instance by using the `Add to another instance`-button.

#### CCU Temperature
In the upcoming pop-up  
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_special-devices_CCU-temp_rev0.PNG" alt="CCU Temp" width="500"/>
- [x] change the `HomeKit Device name` to be appeared in HomeKit, e.g. *CCU Core*,
- [x] Select a `Service` *HomeMaticSPCCUTempAccessory* from the drop-down field and
- [x] map to the correct room in HomeKit by choosing the corresponding `Instance`.

#### FakeGato History
All generated Homekit devices will support *FakeGato history* (if there is a history option in Eve). 
But a history is only available if u are using the Eve app as a HomeKit controller. While using Eve, the configured [CCU Temperature)[#ccu-temperature) enables the following few as ab example:    
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/wiki_ccu_corethermo_homekit.jpeg" alt="CCU Temp iOS example" width="500"/>

#### Multi channel push button
As in HomeKit no button to trigger events is existing, HAP-HomeMatic provides as a workaround a switch, which automatically turns off.
The *Push button* functionality provides the possibility to trigger an event in CCU coming from HomeKit.

In the upcoming pop-up  
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_special-devices_multi-channel-push_rev0.PNG" alt="Multichannel Push button" width="500"/>
- [x] change the `HomeKit Device name` to be appeared in HomeKit,
- [x] select a `Service` *HomeMaticSPMultiChannelPushButtonAccessory* from the drop-down field,
- [x] select to the correct CCU device by choosing the `Adress of the Key Channel` from the drop-down menu and
- [x] map to the correct room in HomeKit by choosing the corresponding `Instance`.   
> Note: It is possible to assign a device to more than 1 room/ instance by using the `Add to another instance`-button
#### Multi Channel Virtual Key
As in HomeKit no button to trigger events is existing, HAP-HomeMatic provides as a workaround a switch, which automatically turns off.
The *Key* functionality provides the possibility to trigger an event in HomeKit coming from the CCU. 

In the upcoming pop-up  
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_special-devices_multi-channel-key_rev0.PNG" alt="Multichannel Key" width="500"/>
- [x] change the `HomeKit Device name` to be appeared in HomeKit,
- [x] select a `Service` *HomeMaticSPMultiChannelKeyAccessory* from the drop-down field,
- [x] select to the correct CCU device by choosing the `Adress of the Key Channel` from the drop-down menu and
- [x] map to the correct room in HomeKit by choosing the corresponding `Instance`.   
> Note: It is possible to assign a device to more than 1 room/ instance by using the `Add to another instance`-button. 

#### Garage door
Refer/integrate to https://github.com/thkl/hap-homematic/wiki/Garagentor

#### HTTP Call

In the upcoming pop-up  
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_special-devices_HTTP-get_rev0.PNG" alt="HTTP GET CALL" width="500"/>
- [x] change the `HomeKit Device name` to be appeared in HomeKit,
- [x] select the `Service` *HomeMaticSPKeyAccessory* from the drop-down field,
- [x] enter the correct  `URL` for the HTTP request, where you want to pull data from,  
> Note: Currently, only the HTTP-GET method is supported. More to come.

- [x] map to the correct room in HomeKit by choosing the corresponding `Instance`.   
> Note: It is possible to assign a device to more than 1 room/ instance by using the `Add to another instance`-button. 
***

### Internals

#### Settings

##### HTTPS
- [x] If you are you are using **HTTPS** in your CCU: Enable `HTTPS` also for the HAP-HomeMatic configuration page.                                  
 HAP-HomeMatic will use the self-signed TLS-certificate from your CCU.
##### CCU-User-Management
- [x] Usage of `CCU authentification` as an optional security extension for HAP-HomeMatic: If option is turned on, you have to call as <u>CCU-admin</u> the configuration page from your CCU-WebUI-system preference page to use a valid session. Other users are excluded.  

##### Monitoring
- [x] Use `Enable Monitoring`, when your Rasperrymatic should relaunch services after a crash.

##### Eve History
- [x] Use `Disable Eve History`, if you do not use the Eve-app in iOS.   
> Note: Please have also a look at [FakeGato History](#fakegato-history), if you use Eve history respective FakeGato.

<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HTTPS-AUTHENTIFICATION_rev0.PNG" alt="HTTPS-AUTH-Picture" width="500"/>

#### Support
If you want to **add a devices** you own, which is currently not supported, u may help the developer:
- [x] Click on Support-button in the left side menu bar.
- [x] Enter the serial number of your device. HAP-HomeMatic will create an anonymous file with all necessary information to add this device.
- [x] After that, please navigate to Github Issues, create an new issue and attach the downloaded file.

**For other issues**, please open a request at [GitHub Issues](https://github.com/thkl/hap-homematic/issues). Please make sure, your problem was not reported previously and is not already fixed.

For missing or outdated **wiki entries**, please also open a request at [GitHub Issues](https://github.com/thkl/hap-homematic/issues).

#### Changelog

#### Debugging mode

#### Download log

***
### Glossary
#### Services
`HomeMaticWindowsAccessory` - This service provides a window device in HomeKit based on a CCU contact.   
`HomeMaticPushTheButtonAccessory` - This service provides a switch HomeKit which will press the assigned key at your CCU.   
`HomeMaticKeyAccessory` - This service provides a programmable switch in HomeKit based on a CCU KEY.   
`HomematicDoorAccessory` - This service provides a door based on a CCU contact in HomeKit.   
`HomematicContactSensorAccessory` - This service provides a contact in HomeKit.   
`HomematicFloorHeatingActuatorAccessory` - tbc

#### Subytypes of devices
* Lightbulb
* Fan
* Switch
* Outlet
* ...
> A full list of by HomeKit supported Accessories is maintained on the <a href="https://www.apple.com/ios/home/accessories/" target="_blank">iOS Home Accessories website</a>