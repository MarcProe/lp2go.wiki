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
 * **_01.04.2016 22:47 0.2.5.17_**


## Compatibility
* Device compatibility: Minimum API 16 (Jelly Bean [4.1 - 4.3], KitKat [4.4], Lollipop [5.0 - 5.1], Marshmallow [6.0])
 * Tested with 19 and 22.
* Librepilot compatibility: **15.09 per default and any other release per custom UAVO file (see *Settings*)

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
* Tap "Capacity" to set a battery capacity. This is saved persistent to the FC if pressing "Save" and uploaded and used without persistance if pressing "Upload".
* Tap "Cells" to set battery cells. This is saved persistent to the FC if pressing "Save" and uploaded and used without persistance if pressing "Upload".
* Tap "Altitude" to set Altitude offset.
* Tap the fusion algorithm display to set the fusion algorithm. This is only possible when disarmed. **Read about the fusion algorithms before you use them.** This is saved persistent to the FC if pressing "Save" and uploaded and used without persistance if pressing "Upload".

### Current GPS Position on Google map
* Map shows last 5 positions of UAV.
* Marker is rotated according to the GPS heading.
* The map will always follow the UAV.


### List of UAV Objects (basic)

* Just a plain list of objects and names, this is more or less for debugging at the moment. Will be extended to a fancy tree [(#10)](https://github.com/MarcProe/lp2go/issues/10) in later revisions.

### PID Tuning

PID Tuning always loads the PID for the currently selected bank. Bank number is indicated to the lower right.

After changing the bank via flightmode, you have to press the download button to get the new PID. Wait for the bank indicator to change and for at least some numbers to become red, then press download. Numbers are red if the currently shown numbers and the numbers on the FC differ. This happens if the bank on the FC changes, and therefore the PID, or if you change numbers locally. If the numbers on all banks are equal, no number will turn red.

To change a number, tap on it. A popup will appear where you can change it via slider, buttons or direct entry.

Tap the Upload Button to send the PID to the FC. After sending, red numbers should turn black again.
Tap the Save Button to make the PID persistent. It will save the currently uploaded values and disregard any local changes.

### Save and share OPL logs

* There is only one logfile at a time at the moment. Multiple log files and log file management will come in a later release [(#14)](https://github.com/MarcProe/lp2go/issues/14).
* Press ![](https://raw.githubusercontent.com/google/material-design-icons/master/file/2x_web/ic_cloud_download_black_18dp.png) to start logging. Everything the App receives from now on will be logged. Any old log will be overwritten.
* Press ![](https://github.com/google/material-design-icons/blob/master/file/2x_web/ic_cloud_done_black_18dp.png?raw=true) to stop logging. The file is closed, nothing else happens. You can start a new log or share the saved log.
* Press ![](https://raw.githubusercontent.com/google/material-design-icons/master/social/2x_web/ic_share_black_18dp.png) to stop logging (if not yet done by pressing stop) and share the file. You can share it via Google Drive, WhatsApp, or whatever app is accepting "application/octet-stream".
* I tested sharing with GDrive and Telegram Ultra. Telegram changes the filename to something strange, but content is ok.
* The first size number is the size of the received UAV Objects, the second the size of the logs (UAVO + OPL Header)

### Settings

* You can set your serial connection type, as described above
* Colorful PID tuning makes the PID page look funny
* With UAVO Source you can select a different Librepilot release. At the moment the 15.09 release UAVO's are shipped.
* Loading new USVO files is only needed if you are using a self compiled version of Librepilot!
* To load new UAVO's copy the UAVO file to your device and load it via load button. To clear al custom UAVO's, press the Clear button
* Some UAVO files for different releases are generated at http://j.mp/lp2gouavo
* To generate your own UAVO file, zip all xml files in shared/uavobjectdefinition and use this zipfile. The xml files have to be at the top level of the zip file.

***

_The material icons are reproduced or modified from work created and shared by Google and used according to terms described in the Creative Commons 4.0 Attribution License._