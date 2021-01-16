Before you build the firmware from this repo, you must have a working build environment of the QMK firmware.  You can get more information from QMK [here](https://beta.docs.qmk.fm/faqs/faq_build).  

Once your have a working QMK source, simply drop the xo87 folder from this repo into qmk_firmware/keyboards/ folder.  You can then run `make xo87/rgb:production` to build the firmware.  

After you have successfully built the firmware, you will need to flash your board with an [ISP Flasher](https://github.com/datafx/XO87/wiki/ISP-Flashing).