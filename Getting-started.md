There are number of ways of getting you started depending on what you need.

These are:
* use the provided image
* use your existing Raspberry Pi OS (i.e. Raspbian)

The easiest way is to download the provided Raspberry Pi image and flash it into SD card (min 256Mb).

In any case the first thing you will need is to interface Raspberry Pi with Arduino/AVR over SPI.

See [Wiring](https://github.com/rpicopter/AvrMiniCopter/wiki/Wiring) for more details.

### Use provided image
* Wire up everything (do not mount any propellers)
* Download and flash the image
* Plug WIFI dongle
* Power up your RPi (this will take a minute or two while your RPi reboots 2 times when booting for the first time)
* RPiCopter WIFI network will appear - default passcode is 01234

If you prefer to use bluetooth connection you will need to enter your bluetooth device address into /etc/bluetooth/pin file.

The web interface: http://10.0.1.1 (for blueooth) http://10.0.2.1 (for Wifi)

To flash your Arduino - copy the image/hex file into /avr folder and RPi will take care of it.

### Use your existing Raspberry Pi OS
* Wire everything
* ensure you have /dev/spi* devices (SPIDEV kernel module loaded)
* Setup Apache + PHP
* Git clone AvrMiniCopter and issue make in RPi folder to compile avrcontroller & avrspi* 
* compile arduino code - see arduino folder; this will create build*/ardunio.hex which you will need to flash onto your arduino
* Git clone Utils folder for WWW

You can use any scripting and/or programming language. Use AVRSPI provided for communication.