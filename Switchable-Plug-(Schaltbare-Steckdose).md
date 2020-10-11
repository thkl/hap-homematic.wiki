## Preparation
If a new [HomeKit Instance](https://github.com/thkl/hap-homematic/wiki/Instanzen) is needed, please define it within "HomeKit Instances / Edit Instances" upfront.
## Configuration
1. Create a new device ("New") and search / "Select" the channel 3 of the Homematic device (e.g. HmIP-PSM) you are looking for.
2. In the next step, define the service "Switch" with subtype "Outlet".
3. Define the needed HomeKit Instance and "Finish" the definition of the new device.
![](https://github.com/thkl/hap-homematic/tree/master/doc/wiki/garage_en/img1.png)

With the three steps above allows a manual on/off of the outlet.
If energy power / consumption should be logged in Eve, the channel 6 needs to be configured accordingly. 
! If only energy logging is needed, but not a manual on/off, you only need to configure channel 6, not channel 3.
![](https://github.com/thkl/hap-homematic/tree/master/doc/wiki/garage_en/img2.png)

## Post-Work
If a new HomeKit instance has been created, it must be published via "HomeKit Instances / Settings".
