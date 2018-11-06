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

ST7735 library originally by Tobias Weis is Freeware

setup source tree:

    git clone https://github.com/abcminiuser/lufa.git lufa

    cd lufa/Demos/Device/ClassDriver

    git clone https://github.com/capnkeith/navputter

    cd navputter
    
building:

    make

programming 

    make avrdude

Currently I am using a teensy 2.0++ for a dev board which seems just about perfect for someone that wants an NMEA gatway or signal converter or some such, but you should be able to change the makefile for just about any atmel avr with USB support.







