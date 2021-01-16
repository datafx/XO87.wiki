Welcome to the XO87 wiki! 

The XO87 (also known as the XO QMK PCB) is a keyboard PCB sold by [Monstargear](https://www.monstargears.com) and is the main PCB in the XO V3, XO K80, and Acrylic XO keyboard kits.

Unfortunately, the manufacturer that was commissioned to make the PCB has refused to release the firmware for this board.  This is an issue to anyone that has a bricked board or simply wanted to be able to fully customize their keyboard.  That is where this firmware comes in.  Here you will find a fully functional, open source, VIA compatible, QMK firmware compatible with the XO87.  

Please note, that since the manufacturer of this PCB is doing something non-standard with their firmware, you can't simply DFU flash to this firmware.  You will need to ISP flash your board to use the firmware on this board.  If you try to use DFU, your board will become unresponsive and require an ISP flash to recover it anyway.  Once you have switched to this firmware, you can use DFU to reflash your board with another build of this firmware or your own build from source.  You will not be able to restore the factory firmware since they have not released the source or a production hex for it.
