# Alpha Test

**_Consider all this ALPHA code. It may not work at all._**

_**This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of or FITNESS FOR A PARTICULAR PURPOSE.**_

## Participate
* Playstore activation Link: This is a closed alpha test. Ask @marc for the link in the test-team devchat or "flachskopp" in the [forum](https://forum.librepilot.org).
* Feel free, however, to compile the app yourself using the master.
* Bug reports go here: [New Issue](https://github.com/MarcProe/lp2go/issues/new)
* If the app crashes, please press the "report" button, and give a brief description of what you did just before the app crashed. **THIS IS VERY IMPORTANT FOR ME!**

* Be sure to have the latest version installed. You can see the version in the "About" screen. Latest Version is mentioned on this page, under "Code".

## Code
* Milestone: [0.2.5_α](https://github.com/MarcProe/lp2go/milestones/0.2.5_%CE%B1)
* Playstore Releases: 
 * ~~01. Mar 2016 - 19:00: _0.2.4.1_~~
 * ~~01. Mar 2016 - 22:47: _0.2.4.2_~~
 * ~~02. Mar 2016 - 22:31: _0.2.4.5_~~
 * ~~03. Mar 2016 - 22:18: _0.2.4.6_~~
 * ~~04. Mar 2016 - 23:29: _0.2.4.8_~~
 * ~~06. Mar 2016 - 22:15: _0.2.4.10_~~
 * ~~08. Mar 2016 - 22:10: _0.2.4.11_~~
 * ~~09. Mar 2016 - 08:30: _0.2.4.12_~~
 * ~~10. Mar 2016 - 20:00: _0.2.4.16_~~
 * ~~10. Mar 2016 - 22:40: _0.2.4.18_~~
 * ~~12. Mar 2016 - 17:15: _0.2.4.19_~~
 * ~~13. Mar 2016 - 12:30: _0.2.4.20_~~
 * ~~13. Mar 2016 - 22:40: _0.2.4.24_~~
 * ~~15. Mar 2016 - 08:40: _0.2.4.25_~~
 * ~~15. Mar 2016 - 22:30: _0.2.4.27_~~
 * ~~16. Mar 2016 - 12:00: _0.2.5.0_~~
 * ~~16. Mar 2016 - 22:00: _0.2.5.2_~~
 * ~~17. Mar 2016 - 22:00: _0.2.5.3_~~
 * ~~19. Mar 2016 - 22:00: _0.2.5.5_~~
 * ~~20. Mar 2016 - 20:00: _0.2.5.6_~~
 * ~~20. Mar 2016 - 22:00: _0.2.5.7_~~
 * 22. Mar 2016 - 21:00: _0.2.5.8_


## Compatibility
* Device compatibility: Minimum API 16 (Jelly Bean [4.1 - 4.3], KitKat [4.4], Lollipop [5.0 - 5.1], Marshmallow [6.0])
 * Tested with 19 and 22.
* Librepilot compatibility: **15.09 and LP76 branch**, NOT NEXT! (set this on the settings dialog)

## Features

### Bluetooth connection
* With this connection, the android device connects directly to a Bluetooth serial telemetry link on the flight controller.
* Read this article to set up Bluetooth telemetry for your board: [Setup a bluetooth for telemetry](https://librepilot.atlassian.net/wiki/display/LPDOC/Setup+a+bluetooth+for+telemetry)

* Set the connection in the settings dialog. 
* If you want to use Bluetooth, you have to pair your device with the normal settings of your android phone before you use it. 
* After that, you can choose the device in the settings dialog.
* On leaving the settings dialog, the app tries to connect. This may take up to a minute.
* If you don't see anything, please go to settings, choose USB, leave settings, go there again, choose Bluetooth and/or restart the app. 

### USB OTG Connection
* This is used to attach the phone via cable to the flight controller, or to use an OPLink mini to receive data via OPLINK.
* Set the connection in the settings dialog.
* To check general USB OTG Support, check http://www.gsmarena.com. Under COMMS, USB the entry USB-Host has to be present. ![](https://camo.githubusercontent.com/e7eeb0cdc46981fb9c54402b4973a19cc76a27ff/68747470733a2f2f692e696d6775722e636f6d2f41707a4e3075352e706e67)
* You need a cable. Search amazon for "otg", for example.
* If nothing happens, reconnect the cable.

### Health panel with additional information regarding battery state, flight mode and altitude
* Tap "Capacity" to set a battery capacity. This is saved to the FC, but not persistent (lost after reboot).
* Tap "Cells" to set battery cells. This is saved to the FC, but not persistent (lost after reboot).
* Tap "Altitude" to set Altitude offset. [~~(#11)~~](https://github.com/MarcProe/lp2go/issues/11)
* Tap the fusion algorithm display to set the fusion algorithm. This is only possible when disarmed. **Read about the fusion algorithms before you use them. Some are experimental.** [#22](https://github.com/MarcProe/lp2go/issues/22) [#23](https://github.com/MarcProe/lp2go/issues/23)

### Current GPS Position on google map
* Map shows last 5 positions of UAV.
* Marker is rotated according to the GPS heading.
* The map will always follow the UAV.


### List of UAV Objects (basic)

* Just a plain list of objects and names, this is more or less for debugging at the moment. Will be extended to a fancy tree [(#10)](https://github.com/MarcProe/lp2go/issues/10) in later revisions.

### Save and share OPL logs

* There is only one logfile at a time at the moment. Multiple log files and log file management will come in a later release [(#14)](https://github.com/MarcProe/lp2go/issues/14).
* Press ![](https://raw.githubusercontent.com/google/material-design-icons/master/file/2x_web/ic_cloud_download_black_18dp.png) to start logging. Everything the App receives from now on will be logged. Any old log will be overwritten.
* Press ![](https://github.com/google/material-design-icons/blob/master/file/2x_web/ic_cloud_done_black_18dp.png?raw=true) to stop logging. The file is closed, nothing else happens. You can start a new log or share the saved log.
* Press ![](https://raw.githubusercontent.com/google/material-design-icons/master/social/2x_web/ic_share_black_18dp.png) to stop logging (if not yet done by pressing stop) and share the file. You can share it via Google Drive, WhatsApp, or whatever app is accepting "application/octet-stream".
* I tested sharing with GDrive and Telegram Ultra. Telegram changes the filename to something strange, but content is ok.
* The first size number is the size of the received UAV Objects, the second the size of the logs (UAVO + OPL Header)

### PID Tuning

It loads always the currently selected Bank. Bank number is indicated to the lower right.

After changing the bank via flightmode, you have to press the download button to get the new PID. Wait for the bank indicator to change and for at least some numbers to become red, then press download. Numbers are red if the currently shown numbers and the numbers on the FC differ. This happens if the bank on the FC changes, and therefore the PID, or if you change numbers locally. If the numbers on all banks are equal, no number will turn red.

You can only change numbers if you unlock the row via the lock-button. At the moment you cannot enter numbers directly via soft-keyboard (will come). The sliders are set to "slow motion", which means that you can either grab the slider and slide it fast, or tap on the far ends to make minimal changes.

Tap the Upload Button to send the PID to the FC. After sending, red numbers should turn black again.
Tap the Save Button to make the PID persistent. It will save the currently uploaded values and disregard any local changes.

***

_The material icons are reproduced or modified from work created and shared by Google and used according to terms described in the Creative Commons 4.0 Attribution License._