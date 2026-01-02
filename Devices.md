<table>
<tr>
  <td> <a href="#devices">Devices</a></td>
  <td> <a href="#publishing-settings">Publishing settings</a></td>
  <td><a href="#mapping-devices-to-instances">Mapping devices to instances</a></td>
  <td><a href="#turn-on-time">Turn-on time</a></td>
  <td><a href="#latching-relay">latching-relay</a></td>
  <td><a href="#switchable-plug">Switchable Plug</a></td>
  <td><a href="#apple-tv">Apple TV</a></td>
  <td><a href="#programmable-switch">Programmable Switch</a></td>
</tr>
</table>   

***
## Devices

After we have integrated all for the moment needed instances with rooms through bridges to the HomeKit-app,
we need to enable, that devices within a instance will be published to Homekit.

### Publishing settings
> :information_source: This can be also done later, clause-by-clause. It should not be done before the bridge is linked to HomeKit, otherwise each device needs to be mapped within HomeKit manually.

<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_publish-settings_rev0.PNG" alt="Publish settings" width="900"/>

### Mapping devices to instances

To add and map a device to a room (HAP instance, bridge), 
- [x] choose `Devices` in the left menubar and click on the `New`-button on the right bottom,
- [x] change the device name to be appeared in HomeKit in the field `HomeKit Device name`,
> :bulb: Try to choose a self-speaking name. There is no need to indicate the room in the device name, as it will combine within iOS by HomeKit itself.
- [x] assign a [`Service`](#services) from the context-sensitive drop-down field (please find the description of a `Service` below the selection),
- [x] select a [`Subytype of device`](#subytypes-of-devices) from the context-sensitive drop-down field (if applicable, only appears, when more than 1 possibility is existing),
- [x] and last but not least, map to the room (`HAP-instance`) whereas it should appear in iOS and press `Finish`.   
> :information_source: It is possible to assign a device to more than 1 room/ instance by using the `Add to another instance`-button.   

A few seconds later, the device should appear in the respective room within you iOS app. Congratulations :thumbsup:  

- [x] Repeat this steps for each device in a room you want to use within your HomeKit app. 
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HAP_devices0_rev0.PNG" alt="Device  adding" width="900"/>   

> :information_source: You can change the settings per device at any time, when you press the `Edit`-button beside each device in the list.

### Turn-on time

From revision 0.55 onwards, it will be possible to configure a turn-on time `ON_Time` for switches and dimmers.
If the `ON_Time` is set > 0 (in seconds), the entered value will be sent to the device before the device will get the switch-on commando and powered off after the time choosen.

> :information_source: `ON_Time` will only be set, if the light is initially turned on (or the dimmed from 0 to x. If the dimmer is brightness is changed again afterwards, `ON_Time` has no effect anymore.

#### Latching relay

The `ON_Time` functionality can also be used as latching delay by setting the value to 1 (sec) virtual push button in HomeMatic, which is linked e.g. to a HMIP-PCBS & HMIP-PCBS2. More to come... :construction:

### Switchable Plug

The following example shows how to configure a HomeMatic switchable plug, e.g. HmIP-PSM:
- [x] Create a new device ("New") and search / "Select" the channel 3 of the Homematic device you are looking for.
- [x] In the next step, define the service "Switch" with subtype "Outlet".
- [x] Define the needed HomeKit Instance and "Finish" the definition of the new device.   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/garage_en/img1.png" alt="pic" width="900"/> 

With the three steps above allows a manual on/off of the outlet.
> ℹ️ If energy power / consumption should be logged in Eve, the channel 6 needs to be configured accordingly. 

> 💡 If only energy logging is needed, but not a manual on/off, you only need to configure channel 6, not channel 3.   
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/garage_en/img2.png" alt="pic" width="900"/> 

### Apple TV
Please be aware, that Apple TV OS in opposite to iOS and MacOS shows only scenes from favorites, not devices, more information find [here.](https://support.apple.com/de-de/guide/tv/atvb5f549664/14.0/tvos/14.0)

### Programmable Switch

The following example from @dkrizic shows how to configure a HmIP-BSM in combination with a VOCOLinc L3 bulb that can be fully controlled via HomeKit via Wifi and prefers to receive constant power. The BSM shall deliver constant power and control the colors of the bulb.
- [x] Create a new device ("New") and search / "Select" the channel 1 (Sensor for light off) of the HmIP-BSM.
- [x] In the next step, define the service "HomeMaticKeyAccessory".
- [x] Define the needed HomeKit Instance and "Finish" the definition of the new device.   
- [x] Create a new device ("New") and search / "Select" the channel 2 (Sensor for light on) of the HmIP-BSM.
- [x] In the next step, define the service "HomeMaticKeyAccessory".
- [x] Define the needed HomeKit Instance and "Finish" the definition of the new device.
<img src="https://user-images.githubusercontent.com/1181349/93856999-2ef2c480-fcba-11ea-96c9-ee70868694ab.png"/> <br>

> ℹ️ Channel 1 ,2 and 3 (Actor for the light) are coupled by default. They need to be decoupled. The actor is configured to be permanently on.

As a result you have programmable switches that can be coupled with the actual HomeKit lamp by defining suitable actions in the setting of each channel:

- [x] <img src="https://user-images.githubusercontent.com/52505025/135508540-36dcf2f4-217f-4ca3-b75c-b1f2e8b9a315.png"/> <br>
- [x] <img src="https://user-images.githubusercontent.com/52505025/135508547-c431a409-19f5-4041-a580-c767110509d8.png"/> <br>
- [x] <img src="https://user-images.githubusercontent.com/52505025/135508552-fae7fffc-3be7-45b8-b8a3-9de872d93899.png"/> <br>

> 💡 Upon light on you can configure the level (0-100%) and the color. The result is, that the switch behaves like expected and the lamp receives permanent color.

### HmIP-BROLL
Regarding a better UX please carefully check
1. https://github.com/thkl/hap-homematic/issues/290#issuecomment-812669271
2. https://github.com/thkl/hap-homematic/issues/685

***
### Avoid Hue devices within HAP
In order to avoid loops don‘t add Hue devices from CCU via HAP for HomeKit. See [#536](https://github.com/thkl/hap-homematic/issues/536)