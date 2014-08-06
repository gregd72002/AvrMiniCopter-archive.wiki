The following has to be wired up together:
* RPI <-> Arduino using SPI
* Arduino <-> MPU6050/MPU9150 using I2C
* Arduino -> 4xESC + Motors  using PWM


### RPi <-> Arduino
There are plenty of manuals and howto available online how to do it so google is your friend. Personally, I’ve decided to go for a voltage divider on AVR->RPi wire with 2x1k Ω resistors. The RPi->AVR wire does not require any additions. 

You should try to interface SS line to be future proof, but in AvrMiniCopter v0.9 this is not used.

```
[Arduino PIN]      [RPi PIN]        [Description]
Any ground  -----  Any ground       Both board should share the same ground
13  -------------  CLK              SPI clock
12  --V divider--  MISO             SPI communication from Arduino to RPi
11  -------------  MOSI             SPI communication from RPi to Arduino
RST  ------------  25               RPi can reset Arduino (very useful for automatic flashing)
5V power  -------  5V power         Provided RPi is connected to 5V battery (or BEC) 
10  -------------  GPIO 8 (CS0)     SPI Slave Select (not used in 0.9)
```

### Arduino <-> MPU6050/MPU9150
You will need to interface AVR with your MPU6050/MPU9150 using I2C. For this google is your friend or drop me an email if you need help.

### Arduino -> ESC + motors
Your ESCs will come with PWM + ground wires (+ power wire if they have BEC built in).
One 5v BEC is needed to power up your Raspberry Pi so connect it to your RPi along with a ground.

The PWM + ground wires should be connected to Arduino on PWM pins (google your AVR board pin out for PWM pins).
