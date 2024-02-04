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

# Home Assistant Automation
To get Home Assistant to do something, you need to setup an automation that is triggered by MQTT events.  Below is an example (this is the complete setup for my Vero 4K+ remote). You can get the topic to which the script is publishing from the debug log.  The other important thing to note is that the automation is setup in `queued` mode to allow for the possibility that a remote press will come in before the automation is done executing. In that case `queued` mode will hold that press until the automation is done and then run the automation again.

```
alias: Living Room Remote Vero
description: ""
trigger:
  - platform: mqtt
    topic: homeassistant/remotes/remote-lr
condition: []
action:
  - choose:
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '1' }}"
        sequence:
          - service: script.uc_general_power
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '103' }}"
        sequence:
          - service: script.uc_general_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '108' }}"
        sequence:
          - service: script.uc_general_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == 'l103' }}"
        sequence:
          - service: script.uc_general_channel_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == 'l108' }}"
        sequence:
          - service: script.uc_general_channel_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '105' }}"
        sequence:
          - service: script.uc_general_left
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '106' }}"
        sequence:
          - service: script.uc_general_right
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '28' }}"
        sequence:
          - service: script.uc_general_select
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '158' }}"
        sequence:
          - service: script.uc_general_back
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '13' }}"
        sequence:
          - service: script.uc_bravia_volume_up
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '12' }}"
        sequence:
          - service: script.uc_bravia_volume_down
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == 'l13' }}"
        sequence:
          - service: script.uc_bravia_volume_mute
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == 'l12' }}"
        sequence:
          - service: script.uc_bravia_volume_mute
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '164' }}"
        sequence:
          - service: script.uc_general_playpause
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '128' }}"
        sequence:
          - service: script.uc_general_stop
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '46' }}"
        sequence:
          - service: script.uc_general_menu
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == '23' }}"
        sequence:
          - service: script.uc_general_info
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == 'l46' }}"
        sequence:
          - service: script.uc_change_activity
            metadata: {}
            data: {}
      - conditions:
          - condition: template
            value_template: "{{ trigger.payload == 'l1' }}"
        sequence:
          - service: script.uc_change_activity_to_tv
            metadata: {}
            data: {}
mode: queued
max: 10
```