This is Navputter, the firmware for an AVR based keyboard/mouse/serial USB driver designed to control OpenCPN.

Currently this is just a shell for future expansion, but it has hooks for:

* 4x4 keypad
* radial encoder zoom
* ST7735 display
* NMEA parsing from USB serial (handles gga,gsa,gll,gst,vtg,and zda sentences)
* up to 4 key presses with modifiers per keypad button
* eeprom customized by serial control via USB
* compatible with windows, linux, and OSX with no special drivers.



All my code is free to use with no license whatsoever. However the following open source projects contribute principally to this effort especially LUFA which is a truly incredible work. If you like this send them some money. If you distribute this code make sure to respect their individual licenses. LUFA has a commercial license you must respect if you are selling it. 

Contributors include:

LUFA library by Dean Camera with MIT and commercial licenses

minmea code by Kosma Moczek with his famous DWTFUwant license.

ST7735 library originally by Tobias Weis under MIT license.

This code is fairly flexible but currently customized for my environment:

toolchain:

    * gcc avr with avrdude

hardware:

    * Teensy++ 2.0 ( atmel usb1286 )
    * usbasp programmer
    
setup source tree:
For now and probably always it builds inside of the LUFA library in the ClassDriver directory:

    git clone https://github.com/abcminiuser/lufa.git lufa
    cd lufa/Demos/Device/ClassDriver
    git clone https://github.com/capnkeith/navputter navputter
    cd navputter
    
building:

    make

programming: 

    make avrdude








