## Internals

### Settings
<img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HTTPS-AUTHENTIFICATION_rev0.PNG" alt="HTTPS-AUTH-Picture" width="500"/>

#### CCU-User-Management
- [x] `Use CCU authentification` is an optional security extension for HAP-HomeMatic: If option is turned on, you have to call as <u>CCU-admin</u> the configuration page from your CCU-WebUI-system preference page to use a valid session. Other users are excluded.  

#### HTTPS
- [x] If you are you are using **HTTPS** in your CCU: Enable `Use HTTPS` also for the HAP-HomeMatic configuration page.                                  
 HAP-HomeMatic will use the self-signed TLS-certificate from your CCU.

#### Monitoring
- [x] Use `Enable Monitoring`, when your Rasperrymatic should relaunch services after a crash.

#### Cache
- [x] Use `Force Cache usage`, when your HAP-HomeMatic should force using the cache instead of raw data.

#### Apple Home / Eve Compatiblity
- [x] Use `Apple Home Compatibility`, if you do not use the Eve-app in iOS.   
> :information_source: Please have also a look at [FakeGato History](#fakegato-history), if you use Eve history respective FakeGato.

#### Watchdog
- [x] Define a timeout (in sec) for restarting the HAP-HomeMatic service in case of failure or non-responsiveness. Otherwise set 0 for disabling the watchdog.

### Support
If you want to **add a devices** you own, which is currently not supported, u may help the developer:
- [x] Click on Support-button in the left side menu bar.
- [x] Enter the serial number of your device. HAP-HomeMatic will create an anonymous file with all necessary information to add this device.
- [x] After that, please navigate to Github Issues, create an new issue and attach the downloaded file.

**For other issues**, please open a request at [GitHub Issues](https://github.com/thkl/hap-homematic/issues). Please make sure, your problem was not reported previously and is not already fixed.

For missing or outdated **wiki entries**, please also open a request at [GitHub Issues](https://github.com/thkl/hap-homematic/issues).

### Backup

A backup and restore functionality can be used by simple clicking the `Backup` button and choose between backup or restore.
> :warning: It is strongly recommended to regularly backup your configuration (after a change and before/after  a CCU or add-on update), as your configuration is not saved within the standard CCU/ Rasperrymatic backup (only the pure add-on).

### CCU Cache Refresh

If new devices are added to the CCU, the device will appear only with its HomeMatic denotation, e.g. HM-LC-Sw4-PCB.
To show the correct name also in HAP-HomeMatic, please push also the `CCU Cache Refresh`-button on the menu on the left side in HAP-HomeMatic afterwards.

### Changelog

Does what is expected.

### Debugging mode

Turns on/ off the debug mode.

### Download log

Direct download-link the Hap-HomeMatic log file `hap-homematic-log.txt`. 
> :information_source: If you prefer to find the file by using SSH or CuXD on your CCU, the file can be found in :file_folder:  `/var/log/hap-homematic.log`.

### Restart HAP-HomeMatic

Restarts the add-on instance int the CCU. Optionally it is possible to enable the debug modus at the same time for the restart.
***