# Host System
This should work on any Linux based system that has USB ports, although it's only been tested on a Raspberry Pi 3B+.

## Using on a Host Doing Other Things
The script simply listens to the keyboard and mirrors the scan codes to MQTT, so if you are using the host computer for other things, all those key presses will get mirrored as well.  The reverse is true as well.  Every remote key press is received by the OS.  For that reason (and one other mentioned in the software setup section), I recommend using a dedicated device.

# Remote Control
The script takes all the input from the keyboard and sends the scan codes, so anything that shows up as a USB keyboard should work.  Things that show up as mice **will not work**.  I tested this using a Canva mini keyboard that has a USB dongle (it uses RF to talk between the keyboard and the dongle).  Full time, I'm using the remote that can with my OSMC Vero 4K+.  It also has a USB dongle and communicates between the remote and the dongle with RF.  You can [buy one on the OSMC website](https://osmc.tv/store/product/osmc-remote-control/) (this is not an affliate link, I get nothing if you buy one) if you really want to but, as I said, any remote that reports as a keyboard should work.

