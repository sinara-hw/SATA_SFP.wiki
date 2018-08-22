SATA-SFP module is general purpose converter that is needed for stand-alone operation of Sayma board as well as many other OH designs like AFC, AFCK, AFCZ. It can be also used with Kasli to add another SFP port.
Module has  onboard Arduino-compatible AVR MCU with bootloader. One can easily upgrade firware - just install Arduino IDE, download [sketch](https://github.com/sinara-hw/SATA_SFP/blob/master/Firmware/SFP_SATA/SFP_SATA.ino), connect board and click "load" button.
The firmware detects if SGMII module is plugged and switches it to 1000Base-X mode.

![](https://user-images.githubusercontent.com/4325054/34392716-41804f1c-eb4e-11e7-8249-c6a483de3e7d.png)
