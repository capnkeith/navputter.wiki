This is Navputter, the firmware for an AVR based keyboard/mouse/serial USB driver designed to control OpenCPN.

Currently this is just a shell for future expansion, but it has hooks for:

* 4x4 keypad
* radial encoder zoom
* ST7735 display
* NMEA parsing from USB serial (handles gga,gsa,gll,gst,vtg,and zda sentences)
* up to 4 key presses with modifiers per keypad button
* eeprom customized by serial control via USB
* compatible with windows, linux, and OSX with no special drivers.

I am using a teensy 2.0++ for a dev board which seems just about perfect for someone that wants an NMEA gatway or signal converter or some such. 



