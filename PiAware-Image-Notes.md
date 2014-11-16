The FlightAware PiAware system image is a copy of Raspbian with a few changes.

Here's a summary of the changes from the default version of Raspbian.

* **apt-get update** and **apt-get upgrade** and **rpi-update** were performed to update the operating system and installed packages to the latest versions available at the time we created the piaware image.
* The latest version of **dump1090** and the **RTL-SDR** libraries are preinstalled.
* The latest version of the PiAware package is preinstalled.
* dump1090 and piaware are configured to start automatically whenever the Raspberry Pi boots up.
* The default hostname has been changed from _raspberrypi_ to _piaware_.
* The apt tool is pointed look by default to a Raspbian mirror at FlightAware (/etc/apt/sources.list)
* The wolfram-engine package is removed, freeing more than 400 MB of storage.
* A few handy packages have been installed using apt-get such as the Tool command language (Tcl), git, automake, cmake, screen, kermit, telnet and rsync.
* The /tmp filesystem is configured to run out of RAM to reduce I/O to the SD card.
* The filesystem check program is configured to try to fix any problems without asking the user to confirm. (This makes your Raspberry Pi more likely to boot successfully after a power failure.)
* Higher USB current limit on Raspberry Pi Model B Plus is enabled. (This allows the Raspberry Pi to provide more power to USB devices that need it than it does by default.)
* HDMI output is configured even if no HDMI monitor is detected at boot time.
* Swapping to the SD card is disabled.  (Although this saves wear on the SD card, if the system runs out of memory it will crash.)

 
