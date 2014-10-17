For the purpose of AvrMiniCopter a bi-directional protocol has been devised. It works over SPI.

On RPi -> AVR channel control messages are sent like configuration options and actual controller request like yaw, pitch, roll, throttle.

AVR -> RPi channel currently is only used for logging and diagnostics.

Each message consists of 4 bytes [type:uint8, value:int16, crc8:uint8]

### RPi -> AVR

CONFIG:

| Type    | Remarks       |
| ------- |:--------------------------------:|
| 1       | number of config items to follow |
| 2       | logging mode      |
| 3       | flight mode (stabilise / acro) |
| 4       | gyro orientation      |
| 5-8     | motor pin, FL,BL,FR,BR |
| 9       | mpu addr      |
| 17      | motor min PWM      |
| 18      | motor max PWM      |
| 70-74   | accel pid (max, imax, Kp, Ki, Kd) |
| 80-84   | altitude pid |
| 90-94   | vertical speed pid |
| 100-104 | yaw rate pid |
| 110-114 | pitch rate pid |
| 120-124 | roll rate pid |
| 130     | acro pid |
| 200-204 | yaw stab pid |
| 210-214 | pitch stab pid |
| 220-224 | roll stab pid |


CONTROLLS:

| Type    | Remarks       |
| ------- |:--------------------------------:|
| 10-13   | yaw, pitch, roll, throttle  |
| 14      | currently measured altitude in cm  |
| 15      | altitude hold - 0:off, 1:on  |
| 16      | target altitude  |
| 20-22   | trims - yaw, pitch, roll  |
| 255     | ping, request status update  |


### AVR -> RPi

| Type    | Remarks       |
| ------- |:--------------------------------:|
| 1       | number of config items to follow |
| 2       | logging mode      |
| 3       | flight mode (stabilise / acro) |