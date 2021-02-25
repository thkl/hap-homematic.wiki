## Running the Daemon from the commandline

1. Log into your CCU via SSH
2. stop the service using this command: 

```
/usr/local/config/etc/rc.d/hap-homematic stop
```

3. Start hap via the commandline:

```
node /usr/local/addons/hap-homematic/node_modules/hap-homematic/index.js
```

You may add the -D parameter to start hap in debug mode
```
node /usr/local/addons/hap-homematic/node_modules/hap-homematic/index.js -D
```

Hap will start with a lot of output. So you may be able to see any errors at the console