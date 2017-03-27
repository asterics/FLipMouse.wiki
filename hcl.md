# Compatibility list

This list shows the current supported operating systems and the functionality.

| OS | Connectivity | Mouse | Keyboard | Configuration | Remarks |
|----|--------------|-------|----------|---------------|---------|
|Android|Cable | yes | yes |only via terminal|Only supported, if the device has the OTG feature|
|Android|Bluetooth | yes | yes |no|[Bluetooth](https://github.com/asterics/FLipMouse/wiki/bt-conn) addon is needed|
|Linux|Cable|yes|yes|only via terminal||
|Linux|Bluetooth|yes|yes|no|[Bluetooth](https://github.com/asterics/FLipMouse/wiki/bt-conn) addon is needed|
|Windows|Cable|yes|yes|yes||
|Windows|Bluetooth|yes|yes|no|[Bluetooth](https://github.com/asterics/FLipMouse/wiki/bt-conn) addon is needed|
|Mac OSX|Cable|yes|yes|no|El Capitan bug regarding the serial device: https://forum.pjrc.com/threads/31043-Teensyduino-1-26-Beta-1-Available/page2
|
|Mac OSX|Bluetooth|yes|yes|no|[Bluetooth](https://github.com/asterics/FLipMouse/wiki/bt-conn) addon is needed|
|iOS|Cable|no|maybe|no|iOS does not support a mouse at all, maybe not even a cable connected keyboard|
|iOS|Bluetooth|no|yes|no|iOS does not support a mouse at all. [Bluetooth](https://github.com/asterics/FLipMouse/wiki/bt-conn) addon is needed|

# Compatible devices

Following devices were tested if they support the FLipMouse:

| Device | OS | Connection | Mouse | Keyboard | Configuration | Remarks |
|--------|----|--------------|-------|----------|---------------|---------|
| Lenovo PC | Debian x64 | cable | yes | yes | via terminal | should apply to every PC|
| Lenovo PC | Windows 7 x64 | cable | yes | yes | yes | should apply to every PC|
| Mac Pro | Mac OS X El Capitan | cable | yes | yes | no | Bug in the serial driver: https://forum.pjrc.com/threads/31043-Teensyduino-1-26-Beta-1-Available/page2 |
| Samsung Galaxy S4 mini | Cyanogenmod 13 | cable | no | no | no | no OTG... |
| Samsung Galaxy S3 | Android 4 | cable | yes | yes | no ||
| Lenovo Moto G4 | Android 6 | cable | yes | yes | no ||


If you have any devices tested, please open up an issue, we will extend this list.

# Infrared Control - compatible devices

| Device | Remarks |
|--------|---------|
|Yamaha HTR-4065 - HiFi receiver|-|
|LG 32LN5758 - TV|-|
|Odroid C1|-|
|Luminea - IR controlled light bulb|-|
| August MB300B FM/SD card/USB radio|-|

