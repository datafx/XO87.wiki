In order to use VIA to map your keyboard, you must first flash the via firmware to your board.  If you are already running the default firmware from this repo, you can simply flash the via firmware provided through DFU.  If you are running the stock firmware that came with your board, please read the information on [ISP flashing](https://github.com/datafx/XO87/wiki/ISP-Flashing).

Download VIA from from [here](https://github.com/the-via/releases/releases/latest) and install it on your computer.

Download the JSON for this keyboard from [here](https://github.com/datafx/XO87/tree/main/via%20design%20json) and save it to your computer.

Since this keyboard is not yet officially supported by VIA, you will have to load the JSON file for this keyboard manually every time you start VIA.  To do this, launch VIA, go to SETTINGS, enable "Show Design tab", go to the DESIGN tab, click the Load button, and select the JSON file you downloaded earlier. VIA should immediately discover your keyboard and you can now switch to CONFIGURE to change your keymap.  Lighting support is limited until VIA officially adds RGB matrix support.