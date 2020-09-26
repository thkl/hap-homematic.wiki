_-under construction-_

<h1 style="display:inline"><img src="https://github.com/thkl/hap-homematic/blob/master/doc/HAP-HomeMatic_LogoBlue.png" style="float:left;"> HAP-HomeMatic - Welcome to the WIKI</h1>


**[`HAP-HomeMatic`](https://github.com/thkl/hap-homematic) is a lightweight add-on for the CCU3 and Rasperrymatic to access your HomeMatic devices from HomeKit.**
<br>_Note: If you are searching for a homebridge version, please find there the add-on [`homebridge-homematic`](https://github.com/thkl/homebridge-homem_atic)._<br>

****

### Introduction
#### Prerequisites
* [CCU3](https://www.homematic-ip.com/produkte/detail/smart-home-zentrale-ccu3.html) or [Rasperrymatic](https://github.com/jens-maus/RaspberryMatic)
*  No additional hardware/software is needed.
#### Limits
* CCU2 model or older not supported

#### Disclaimer
#### License
****
### CCU-Installation on of add-on
Download the [`latest release`](https://github.com/thkl/hap-homematic/releases/latest) of HAP-HomeMatic and install it via system preferences in the HomeMatic/ Rasperymatic-WebUI. The add-on will install all other needed software dependencies and you will have a HomeKit button in your system preference page after a restart of the CCU. This may take a few minutes.

> Please ensure, that your CCU firewall allows/does not block the usage of the following needed ports:
* 9874 -> Config WebUI
* 9875 -> RPC event server
* 9876 -> RPC event server CuxD (optional)
* 9877..n HAP Instance 0 .. n

****

### Getting started
- [x] With a click on the new `HomeKit-Button `in your CCU-systempreferences, who will be redirected to the HAP-Homematic-Config-Web-UI.   
- [x] If you prefer to enter manually, try `http://IP-of-homematic-raspi:9874/`.

**Once you have entered the site, an assistant will welcome you.** 

Nevertheless, if you are you are using **HTTPS** and/or **CCU-user-management**, a first step should be:
> * If you are using the **HTTPS**-version of your CCU-WebUI-page, you have to enable `HTTPS` for the HAP-HomeMatic configuration page also. HAP-HomeMatic will use the self-signed TLS-certificate from your CCU.
> *  You can use your CCU user management as an optional **AUTHENTIFICATION** for HAP-HomeMatic. If you turn on this feature, you have to call the configuration page from your CCU-WebUI-system preference page to use a valid session. Only CCU-admins are allowed to use the HAP-HomeMatic configuration page, once authentication is turned on.
> * <img src="https://github.com/thkl/hap-homematic/blob/master/doc/wiki/hap_hm_HTTPS-AUTHENTIFICATION_rev0.PNG" alt="HTTPS-AUTH-Picture" width="500"/>

...
