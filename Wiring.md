The following has to be wired up together:
* RPI <-> Arduino using SPI
* Arduino <-> MPU6050/MPU9150 using I2C
* Arduino -> 4xESC + Motors  using PWM
* (optionally) RPI <-> BMP085 using I2C


### RPi <-> Arduino
There are plenty of manuals and howto available online. Personally, I’ve decided to go for a voltage divider on AVR->RPi wire with 2x1k Ω resistors. The RPi->AVR wire does not require any additions. 

You should not need SS line connected.
```
[Arduino PIN]      [RPi PIN]        [Description]
Any ground  -----  Any ground       Both board should share the same ground
13  -------------  CLK              SPI clock
12  --V divider--  MISO             SPI communication from Arduino to RPi
11  -------------  MOSI             SPI communication from RPi to Arduino
RST  ------------  25               RPi can reset Arduino (very useful for automatic flashing)
5V power  -------  5V power         Provided RPi is connected to 5V battery (or BEC) 
10  -------------  GPIO 8 (CS0)     SPI Slave Select (not currently used)
```

### Arduino <-> MPU6050/MPU9150
You will need to interface AVR with your MPU6050/MPU9150 using I2C.

### Arduino -> ESC + motors
Connect your ESCs to Arduino on PWM pins.