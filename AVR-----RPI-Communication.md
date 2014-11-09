For the purpose of AvrMiniCopter a bi-directional protocol has been devised. It works over SPI however IP socket interface has been provided for simplicity. This is done by AVRSPI program.

AVR <--- spi ---> AVRSPI <--- socket ---> CLIENTS

AVRSPI creates a server on port 1030 to which clients can connect.
Clients send control messages (like configuration and requests). This is then received by AVRSPI and forwarded into AVR over SPI.

On the back channel (AVR to RPi) this is only used for logging and diagnostics.


### Clients
3 clients are currently provided and maintained:

* avrcontroller - fully featured rpicopter controller that handles configuration and joystick
* avrspi_cmd - command line client
* avrspi_buf - buffering, read-only client - used by web interface to display any messages from AVR

### Communication
You can communicate directly with AVR using avrspi_cmd. This takes 2 arguments: type and value

Type ranges from 1 - 255 (1 byte) and value from -32768 to 32767 (2 bytes).

For exact list of command please refer to: https://github.com/rpicopter/utils/blob/master/root/var/www/debug_help.txt
