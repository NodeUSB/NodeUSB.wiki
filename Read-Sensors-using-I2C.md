NodeUSB V1 using ESP8266 SoC.

ESP8266 GPIOs have Maximum Drive Capacity of 12mA.

1. 12mA here refers to the source current and sink current is greater than 12mA.
2. 12mA is for per pin and each pin is the same.
3. Drive capacity current of all GPIO pins total can be 16 x 12 mA.

For most modern MEMS based sensors like BMP180. BMP085, SI7021, NodeUSB can power the sensor using GPIO.

NodeUSB V1 have 2 USB female connectors: J2 and J3, if you point USB male to left, J2 is the top one, J3 is the bottom one.

**J2 pins: GND, GPIO0, GPIO2, VCC-Out(Controlled by GPIO4)**

**J3 pins: GND, GPIO13, GPIO12, GPIO14**

Because we can use **GPIO pin to power sensor**, **J3 USB female socket is very flexible to use with I2C based sensors** , use I Shape expansion PCB, you can connect few sensors on same PCB.

[Click here for Lua code examples](https://github.com/NodeUSB/lua-examples/tree/master/codes)
