If your XO87 is bricked from a bad flash or you just wish to switch your old firmware board to the new fully open source firmware with VIA support, you will be required to flash your keyboard with an ISP flasher.  There are many different options for this, but the easiest is to just use an Arduino.  In this repo, you will find a sketch to turn your Arduino into an ISP flasher.  Once you have uploaded the sketch to your Arduino, you will need to hook it up to your keyboard with six jumpers.  Make the connections listed below.

**Arduino -----XO87 (pin 1 starts at top of PCB)**<br>
* 5V     ----------  pin 1 UVCC 
* pin 13 -----  pin 2 SCLK 
* pin 11 -----  pin 3 MOSI 
* pin 12 -----  pin 4 MISO 
* pin 10 -----  pin 5 RESET 
* N/A    --------  pin 6 NOT USED 
* GND    -------  pin 7 UGND 

Do not have your keyboard plugged in while you are hooking up your ISP flasher or while your ISP flasher is plugged into your computer.

Once you have your ISP flasher hooked up to your pcb, you can flash the production hex file to the board with [AVRDUDE](https://www.nongnu.org/avrdude/).  Use the following command when flashing.<br>


`sudo avrdude -c avrisp -P /dev/ttyACM0 -p usb646 -U flash:w:monstargear_xo87_rgb_via_prodution.hex:i -b 19200`<br>

If flashing from Microsoft Windows, replace /dev/ttyACM0 with the com port on which your ISP flasher was detected.
![](https://i.imgur.com/gBPgFjF.jpeg)