# Setting Up MQTT
A tutorial on setting up MQTT and the Home Assistant MQTT integration are a bit beyond the scope of this document.  If you don't already have this running, you can [get more information on MQTT in Home Assistant](https://www.home-assistant.io/integrations/mqtt).

# Finding The Scan Codes
The easiest way to find the scan codes for your remote is to start the script in debug mode and then run tail on the log file.  Every press is recorded in the log when running in debug.

```
tail -f /home/pi/rpi-keyboard-to-mqtt/data/logs/logfile.log
```

The output will look something like this:
```
2024-02-04 06:18:37,607 INFO      script started, debug set to True
2024-02-04 06:18:37,607 DEBUG     setting up mqtt notifier
2024-02-04 06:18:37,607 INFO      starting up RemoteForward
2024-02-04 06:36:57,644 DEBUG     key down at 2024-02-04 06:36:57.644694
2024-02-04 06:36:58,725 DEBUG     recieved code: 46
2024-02-04 06:36:58,726 DEBUG     held for 1080.661ms
2024-02-04 06:36:58,735 DEBUG     sending l46 to mqtt
2024-02-04 06:37:01,279 DEBUG     key down at 2024-02-04 06:37:01.278862
2024-02-04 06:37:01,927 DEBUG     recieved code: 46
2024-02-04 06:37:01,928 DEBUG     held for 648.752ms
2024-02-04 06:37:01,964 DEBUG     sending l46 to mqtt
2024-02-04 06:37:04,905 DEBUG     key down at 2024-02-04 06:37:04.905109
2024-02-04 06:37:05,090 DEBUG     recieved code: 46
2024-02-04 06:37:05,090 DEBUG     held for 184.875ms
2024-02-04 06:37:05,099 DEBUG     sending 46 to mqtt
2024-02-04 06:40:01,379 DEBUG     key down at 2024-02-04 06:40:01.378807
2024-02-04 06:40:01,523 DEBUG     recieved code: 46
2024-02-04 06:40:01,524 DEBUG     held for 144.791ms
2024-02-04 06:40:01,533 DEBUG     sending 46 to mqtt
```

If you look at the first keypress, you'll see that the key was held down longer than the minimum, so what is sent to Home Assistant is the code with a lowercase `l` in front of it (so `l46` instead of `46`).  That's how HA can tell the difference between a long and a short press.