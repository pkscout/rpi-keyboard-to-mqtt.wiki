# A Word of Warning
The python `keyboard` module requires root access to run.  That means the Python modules you install must be done using `sudo`.  Yes, this is a security risk.  You have to make a decision about your comfort level doing this.  If you follow my recommendation to use this on a dedicated device, I think there is minimal risk.  If you really want to, you can block the device from having internet access at your router and/or set it up on a VLAN separate from other things you really care about.

# Python Modules
For the script to work properly, you need to install a few things first.  
```
sudo pip3 install paho-mqtt
sudo pip3 install keyboard
```
There is one *optional* module if you want a couple of diagnostic sensors that report memory and CPU usage.
```
sudo pip3 install psutils
```

# The Script
It is recommended you install this in `/home/pi`.  The service file you'll install later assumes this, so if you install it somewhere else, you'll need to edit the `rpikeytom.service.txt` file.

## Configuration
Since you probably aren't running your MQTT broker on this device, you will need to provide the IP address of your MQTT broker (and credentials if you use authentication for the broker).You should create a new file called `settings.py` in the `data` folder.  The `data` folder is created at first run, or you can create in manually.  There are a number of options available in the settings:

* `which_notifier = <str>` (default `mqtt`)  
Which notifier to use.  The default is `mqtt` and that is currently the only option.  This is really only here in case I ever want to add other notification systems.

* `host = <str>` (default `127.0.0.1`)  
The IP address of your MQTT broker.

* `mqtt_port = <int>` (default `1883`)  
The port of your MQTT broker.

* `mqtt_user = <str>` (default `mqtt`)  
The username needed if authentication is required for your MQTT broker.

* `mqtt_pass = <str>` (default `mqtt_password`)  
The password needed if authentication is required for your MQTT broker.

* `mqtt_clientid = <str>` (default `None`)  
The client ID provided to the MQTT broker. By default the script uses the hostname of the device.  If you want to override that, you can do so with this setting.

* `mqtt_path = <str>` (default `homeassistant`)  
The root path for the MQTT topic.  This plus the client ID above are used to create a unique topic for each remote (in case you decide to run multiple remotes in multiple rooms).  The full path to the topic for the key press, for example is then `homeassistant/sensor/<mqtt_clientid>/key_press/state`.

* `mqtt_retain = <boolean>` (default `True`)  
Tells the MQTT broker whether to retain the messages to send to clients when they first connect.  This is set to true so that if you restart HA or your MQTT broker, you won't lose the sensors in HA.

* `mqtt_qos = <int>` (default `0`)  
By default the script uses quality of service level 0 to talk to the broker.  You can change that here to `1` or `2`.

* `mqtt_version = <str>` (default `v5`)  
By default the script uses MQTT protocol version 5 to talk to the broker.  If you want to use an older version, you can use `v311` or `v31`.

* `mqtt_discover = <boolean>` (default `True`)  
This tells the script whether or not to send the device and entity configs to Home Assistant.  If you set this to `False`, Home Assistant will not automatically create entities.  This would allow you to use it with something other than Home Assistant without a bunch of cruft in your MQTT broker.

* `device_name = <str>` (default `None`)  
The name of the device.  By default the script uses the hostname of the device.  If you want to override that, you can do so with this setting (same as `mqtt_clientid`).

* `device_identifier = <str>` (default `None`)  
The "serial number" of the device.  By default the script uses the MAC address of the device.  If you want to override that, you can do so with this setting.  Note that if you pick your own, it must be unique across all devices in Home Assistant.

* `device_version = <str>`  
The version number of the device. This is bumped automatically anytime the script is updated. I have no idea why you would want to override this, but you can.

* `device_manufacturer = <str>` (default `pkscout`)  
The manufacturer of the device. This is my github handle by default, but if you don't want to see my handle on the device, you can change this.

* `device_model = <str>` (default `USB-RR-1000`)  
The model of the device.

* `device_config_url = <str>` (default `https://github.com/pkscout/rpi-keyboard-to-mqtt/wiki`)  
The configuration URL for the device. This gives you a link in the device to this wiki in case you need to reference it.  If you don't want to link in your Home Assistant device, just set this to an empty string.

* `availability_path = <str>` (default `availability`)  
The path for the availability topics.  This plus the device name above are used to create a unique topic for each remote's availability (in case you decide to run multiple remotes in multiple rooms).  The full path to the topic is then `homeassistant/<availability_path>/<device_name>/state`.

* `holdmin = <int>` (default `300`)  
The script supports differentiating between a short and a long press.  This is the number of milliseconds you have to hold down the remote key in order for it to be considered a long press.  Please note that the script sends key presses when a KEY UP event is detected, so for a short or long press you won't see anything until you release it.  If you don't want to do long presses, just set this to a really high number.

* `sensor_update_interval = <int>` (default `2`)  
There are some additional diagnostic sensors included.  Those update at the interval set here.  This **DOES NOT** affect the updates from the remote.  Those are instantaneous.

* `logbackups = <int>` (default `1`)  
The number of days of logs to keep.

* `debug = <boolean>` (default `False`)  
For debugging you can get a more verbose log by setting this to True.  Note that even in debug mode, what is being sent to the MQTT broker doesn't get logged after the initial startup.  Because they update every two seconds, it would make for a huge and unreadable log.  Having them log once at startup at least lets you see what's being sent to the MQTT broker.  Each keypress is logged though, so you can use it to compare what is being pressed to what is getting to Home Assistant (if you need to anyway).

## Usage 
To run from the terminal (for testing): `python3 /home/pi/rpi-keyboard-to-mqtt/execute.py`  
To exit: `CNTL-C`

Running from the terminal is useful during initial testing, but once you know it's working the way you want, you should set it to autostart.  To do that you need to copy the systemctl script to the systemd directory, change the permissions, and configure systemd.
```
sudo cp -R /home/pi/rpi-keyboard-to-mqtt/rpktom.service.txt /lib/systemd/system/rpikeytom.service
sudo chmod 644 /lib/systemd/system/rpiktom.service
sudo systemctl daemon-reload
sudo systemctl enable rpiktom.service
```

From now on the script will start automatically after a reboot.  If you want to manually stop or start the service you can do that as well. From a terminal window:
```
sudo systemctl stop rpiktom.service 
sudo systemctl start rpiktom.service 
```

If you install an updated version or change the settings, you need to bounce the service:
```
sudo systemctl restart rpiktom.service 
```

# Cron Job
Because the remote is acting as a keyboard, even on a headless host with nobody logged in the keyboard presses are still interacting with the login prompt.  I have no idea how long before that will be an issue, so I'm rebooting the host every day to keep the number of key presses at the login prompt to a minimum.  You can create a root level crontab (needed to run the `reboot` command) by using:
```
sudo crontab -e
```

In the crontab, put this to reboot every day at 3am:
```
00 03 * * * /usr/sbin/reboot > /dev/null 2>&1
```
