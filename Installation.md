---
# Installation
- visit [blacktechx011.github.io/DeautherX_Web_Tools/](https://blacktechx011.github.io/DeautherX_Web_Tools/)
- Select your esp8266 boad
- Select display type
- Connect your ESP8266 board via USB
- Click Connect and Select the serial port of your ESP
- on Device Dashboard Click on install

## Finding the correct port

If you don't know which serial port to select, open the Flasher tool and then plug in your board. Whatever port pops up in the list is what you're looking for.

You should check the cable and USB port if no new port pops up. 
Some USB cables are only for charging and cannot transmit data. 

Or maybe you're missing the drivers for your device:

- CH340/CH341 Drivers: [http://www.wch-ic.com/downloads/CH341SER_ZIP.html](http://www.wch-ic.com/downloads/CH341SER_ZIP.html)  
- CP210x Drivers: [https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)  
- FTDI Drivers: [https://ftdichip.com/drivers/](https://ftdichip.com/drivers/)

## Alternative Tools

my web tool is not the only software you can use to flash your ESP8266: 
- [esptool](https://github.com/espressif/esptool)
- [ESP flash download tools](https://www.espressif.com/en/support/download/other-tools)
- [esptool-gui](https://github.com/Rodmg/esptool-gui)

---