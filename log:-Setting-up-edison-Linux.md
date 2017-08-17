# Install Ublilinux
[jubilinux-v0.2.0](http://www.jubilinux.org/dist/) installed according to [sparksfun instructions](https://learn.sparkfun.com/tutorials/loading-debian-ubilinux-on-the-edison)

# Login and setting up Linux
* added new user 'bo'
* changed edison passwd for hotspot access
* changed root passwd

# networking

## WiFi
__protect password__:
```sh
wpa_passphrase <YOUR_WIFI_SSID> <YOUR_WIFI_PASSWORD>
```

__autoconnect__:
1. Go to /etc/ifplugd/action.d/ and rename the ifupdown file to ifupdown.original
2. Then do: cp /etc/wpa_supplicant/ifupdown.sh ./ifupdown
3. Finally: sudo reboot That's all. Test this by turning off/on your AP; you should see that your Raspberry Pi properly reconnects.

# setting-up
```sh
apt-get install sudo
```

[changed]() hostname to `edison'

## conda
installed miniconda.
created dronekit env.

## dronekit
installed mavproxy and dronekit






