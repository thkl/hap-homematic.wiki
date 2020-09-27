### Installation

Download the hap-homematicXXXXX.tar.gz file from [`latest release`](https://github.com/thkl/hap-homematic/releases/latest) of HAP-HomeMatic and install it via system preferences in the HomeMatic/ Rasperymatic-WebUI. The add-on will install all other needed software dependencies and you will have a HomeKit button in your system preference page after a restart of the CCU. This may take a few minutes.

#### CCU-firewall
> Please ensure, that your CCU-firewall allows/does not block the usage of the following needed ports:
* 9874 -> Config WebUI
* 9875 -> RPC event server
* 9876 -> RPC event server CuxD (optional)
* 9877..n HAP Instance 0 .. n

***