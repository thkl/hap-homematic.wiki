## Prerequisites

| Supported | Limits |
| --- | --- |
| [CCU3](https://www.homematic-ip.com/produkte/detail/smart-home-zentrale-ccu3.html) | CCU2 model or older is <u>not</u> supported |
| [Rasperrymatic](https://github.com/jens-maus/RaspberryMatic) | No additional hardware/software is needed |

### Issues and not supported devices
* For devices not supported yet
* or s.th. is not working properly,
please open an issue [here](https://github.com/thkl/hap-homematic/issues/new).

#### What is the difference between the version numbers from CCU addon and number at the WebUI ?
The installation starts with uploading a tiny installer on to your ccu. The installer will then download the hap-homematic daemon as a npm package and install it on to your ccu. The installer will also launch the daemon on every restart of your ccu.

Due to the fact, that this installer (or also called the CCU Addon) does not share any code with the daemon itself, it does not need to be updated as the main daemon gets updated to a new version. So the version numbers will differ.

Please make sure, your ccu has an internet connection during the first installation so the installer is able to get the packages needed.