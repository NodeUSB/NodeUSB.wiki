NodeUSB V1 has the ability to switch power output on the USB connector J2 (If you point USB male down, J2 is on left side.)

The USB power switch is controlled by GPIO4. ( NodeMCU firmware, index 2 )

**The USB power switch has rating of 20V, 2A (AO6604 IC), so you can use it to turn on/off LED bulb**

To test blink LED and PWM, plug a LED light or LED bulb into J2 USB like that:

![](https://lh3.googleusercontent.com/xhHjU2Xz2EOodlsgy7Y3i-eM1coRXq7gA9WK9WbrvNs=w2020-h1137-no)

Upload this blink LED code using Web IDE or Desktop IDE:

    local ledPin = 2  --gpio4
    
    gpio.mode(ledPin, gpio.OUTPUT)
    
    lighton=0
    tmr.alarm(0,1000,1,function()
    if lighton==0 then
        lighton=1
        gpio.write(ledPin, gpio.HIGH)
    else
        lighton=0
        gpio.write(ledPin, gpio.LOW)
    end
    end)
    
    print("Blinking")


To change the light level of LED using PWM, you just need 2 lines of code:

    pwm.setup(2,1000,512)  -- 1000 is max PWM frequency, 512 is duty, max 1023
    pwm.start(2)

