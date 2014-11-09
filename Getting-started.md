There are number of ways of getting you started depending on what you need.

These are:
* use the provided image
* use your existing Raspberry Pi OS (i.e. Raspbian)
* custom approach

The easiest way is to download the provided Raspberry Pi image and flash it into SD card (min 128Mb).

In any case the first thing you will need is to interface Raspberry Pi with Arduino/AVR over SPI.

See [Wiring](https://github.com/rpicopter/AvrMiniCopter/wiki/Wiring) for more details.

### Use provided image
* Wire up everything (do not mount any propellers)
* Download and flash the image
* Plug USB Bluetooth dongle
* Power up your RPi (this will take a minute or two while your RPi reboots 2 times when booted for the first time)
* Connect over bluetooth

To connect over bluetooth you will need to add you bluetooth device address to /etc/bluetooth/pin file.
To do so you can use either of:
* USB keyboard & monitor
* Serial/UART connection
* Plug your SD card to a card reader on your PC/Mac

Once done, restart RPi and connect to the Bluetooth network. You can then ssh to it on root@10.0.1.1, password: rpicopter.

The web interface: http://10.0.1.1

Please note, at the current stage this has been tested on Mac OSX, Linux Ubuntu and Android devices. iOS devices are WIP.

To flash your Arduino - copy the image/hex file into /avr folder and RPi will take care of it.

### Use your existing Raspberry Pi OS
* ensure you have /dev/spi* devices (SPIDEV kernel module loaded)
* Setup Apache + PHP
* Git clone AvrMiniCopter and issue make in RPi folder to compile avrcontroller & avrspi* 
* compile arduino code - see arduino folder; this will create build*/ardunio.hex which you will need to flash onto your arduino
* Git clone Utils folder for WWW
* Connect your RPi

### Custom approach
Work in progress...

You can use any scripting and/or programming language. Use AVRSPI provided for communication.