Before you build the firmware from this repo, you must have a working build environment of the QMK firmware.  You can get the source code for the QMK firmware from [here](https://github.com/qmk/qmk_firmware).  

Once your have a working QMK source, simply drop the monstargear folder from this repo into qmk_firmware/keyboards/ folder.  You can then run `make monstargear/xo87/rgb:production` to build the firmware.  

After you have successfully built the firmware, you will need to flash your board with an [ISP Flasher](https://github.com/datafx/XO87/wiki/ISP-Flashing).