The main work is done by the software on AVR board. It reads gyro sensor, computes the exact position of the board/quadcopter, fuses it with the commands, computes exact power needed by each of the motors and sends the required PWM signals to ESCs.
```
*--------------------*    command    *---------*
|   Raspberry Pi     | ------------> |   AVR   |  
|                    |               |  board  |   PWM
| (or similar board) |   diagnostics |(Arduino)| ------> ESCs + Motors
|                    | <------------ |         |
*--------------------*               *---------*
```
As developer, you should ensure the right command is sent. This is all, not need for exact timing.

The current controller configuration expects to receive a command every 900ms or earlier. Otherwise, it will assume your RPi has malfunctioned and will generate the default safety PWM signal (motors off).
Receiving a command every 900ms might not be enough (but still will keep your quadcopter stable as the AVR stabilisation loop runs on 200Hz loop regardless). In my current setup I’m sending a commands every 50ms and this works like really well.

For more info please see: https://github.com/rpicopter/AvrMiniCopter/wiki/AVR-----RPI-Communication