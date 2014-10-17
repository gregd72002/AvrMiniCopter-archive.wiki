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
| 20-22   | trims - yaw, pitch, roll  |
| 70-74   | accel pid |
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
