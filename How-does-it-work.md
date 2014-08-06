The main work is done by the software on AVR board. It reads gyro sensor, computes the exact position of the board/quadcopter, fuses it with the commands, computes exact power needed by each of the motors and sends the required PWM signals to ESCs.
```
*--------------------*    command    *---------*
|   Raspberry Pi     | ------------> |   AVR   |  
|                    |               |  board  |   PWM
| (or similar board) |   diagnostics |(Arduino)| ------> ESCs + Motors
|                    | <------------ |         |
*--------------------*               *---------*
```
As developer, you should ensure the right command is sent to AVR. This is all!

The current controller configuration expects to receive a command every 900ms or earlier. Otherwise, it will assume your RPi has malfunctioned and will generate the default safety PWM signal (motors off).
Of course, receiving a command every 900ms might not be enough (but still will keep your quadcopter stable as the AVR stabilisation loop runs on 200Hz loop regardless)! In my current setup I’m sending a commands every 50ms and this works like a charm!

The commands are sent over SPI. The basic command has a type and a value (and CRC which is computed automatically). 

**List of commands**

There are 2 types of commands: setup/configuration and inflight. You should avoid sending configuration command during inflight and this might cause unexpected results.

For setup/configuration commands you will need to look at rpi/main.c file (function sendConfig).

The inflight commands cause the quadcopter to go left/right, front/back and turn.  As such these are: yaw, pitch, roll and thrust (soon to include altitude).
