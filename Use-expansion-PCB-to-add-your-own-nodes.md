NodeUSB have 2 different Universal expansion PCB to enable you add new nodes from existing Arduino modules.
L-Shape is good for J2 USB female socket, I-Shape is good for both sides.

L-Shape (GND=GND, GPIO0=D- , GPIO2=D+, VCC is controlled by GPIO4 ) :
[![](https://lh3.googleusercontent.com/hnIWvMngGQhCXFz6JehXJ9FThoNeAKVOT-76WxjZ-A=w1411-h543-no)](https://lh3.googleusercontent.com/hnIWvMngGQhCXFz6JehXJ9FThoNeAKVOT-76WxjZ-A=w1411-h543-no)

I-Shape (If plug into J2, GND=GND, GPIO0=D- , GPIO2=D+, VCC is controlled by GPIO4, if plug into J3, GND=GND, GPIO13=D- , GPIO12=D+, GPIO14=VCC):
[![](https://lh3.googleusercontent.com/m8eMK_NLbvmt1T8Fbk7qxPGvEPNScpj3Ax4CDZMxBw=w1902-h830-no)](https://lh3.googleusercontent.com/m8eMK_NLbvmt1T8Fbk7qxPGvEPNScpj3Ax4CDZMxBw=w1902-h830-no)


##How to use L-Shape and I-Shape Universal PCBs##

###L-Shape PCB###
Steps to make 433MHz remote control transmitter Node.

First, solder 90 degree 2.54mm header and antenna to 433MHz module.

Then solder USB male, female connector to L-Shape PCB, and solder 2.54mm female header on the far end that marked as GND, VCC, D+, D-. (If your 2.54mm female header is not 90 degree, you can just bend it):

The blue one in the middle is the assembled Node:

![(https://lh3.googleusercontent.com/H0LtEnArBpCu1m_LAT6ISW8sZmTGpt2TlSRa4eAdzBM=w1148-h1142-no)](https://lh3.googleusercontent.com/H0LtEnArBpCu1m_LAT6ISW8sZmTGpt2TlSRa4eAdzBM=w1148-h1142-no)


###I-Shape PCB###
Here is the example on how to use bmp180+si7021 module to make an Node.

First, solder 90 degree 2.54mm headers to bmp180+si7021 module.
![](https://lh3.googleusercontent.com/joGdlXCH0KpVG0k2AyrbARQip6JEuZIXjYy3jyl4Zg=w676-h525-no)

Then solder USB male, female connector to I-Shape PCB, and solder 2.54mm female header right beside the USB female as in this pictures(If your 2.54mm female header is not 90 degree, you can just bend it):
![(https://lh3.googleusercontent.com/UiUSwbJtvTE59s7CF4Dh8dKUwZNJcpLoIwcm3A-vUA=w2028-h825-no)](https://lh3.googleusercontent.com/UiUSwbJtvTE59s7CF4Dh8dKUwZNJcpLoIwcm3A-vUA=w2028-h825-no)

Plug the module into the 2.54mm female header, and put into the bottom part of the I-Shape enclosure:

![(https://lh3.googleusercontent.com/LtZvpY3coCOT1XFg7Gvh7ox47bEpm8ZiBOxPUZtBig=w1920-h1093-no)](https://lh3.googleusercontent.com/LtZvpY3coCOT1XFg7Gvh7ox47bEpm8ZiBOxPUZtBig=w1920-h1093-no)

![(https://lh3.googleusercontent.com/L67uNUTDs6mU9CdaSKUoizmS94PHmntVPOqarqaqXQ=w2028-h902-no)](https://lh3.googleusercontent.com/L67uNUTDs6mU9CdaSKUoizmS94PHmntVPOqarqaqXQ=w2028-h902-no)

![(https://lh3.googleusercontent.com/R4cZRaTzn9gRTKhBcnQzF3D2f8xtOSfMjaBAONnN8Q=w2028-h1087-no)](https://lh3.googleusercontent.com/R4cZRaTzn9gRTKhBcnQzF3D2f8xtOSfMjaBAONnN8Q=w2028-h1087-no)

Last step, put the top part of the enclosure, and apply pressure to close the gap.

![(https://lh3.googleusercontent.com/l_58kpx7RQX7OsHVoL3tMnm2IjmVXax3W06FA7Bcbw=w1564-h744-no)](https://lh3.googleusercontent.com/l_58kpx7RQX7OsHVoL3tMnm2IjmVXax3W06FA7Bcbw=w1564-h744-no)

**Please plug bmp180+si7021 module to J3 only! The module is 3.3V only**
![(https://lh3.googleusercontent.com/l-I5v6KdpNQj0A0cvC8swSODDmQ2sa2B6y0-wlAiCA=w1107-h977-no)](https://lh3.googleusercontent.com/l-I5v6KdpNQj0A0cvC8swSODDmQ2sa2B6y0-wlAiCA=w1107-h977-no)



Plug this node into J3 of NodeUSB, upload bmp180.lua, compile, upload si7021.lua, compile, run the following code:  

    local gpio0 = 3
    local gpio2 = 4
    local gpio4 = 2
    --local gpio12 = 6
    local GPIO12 = 6
    local GPIO13 = 7
    local GPIO14 = 5
    
    gpio.mode(5, gpio.OUTPUT, gpio.PULLUP)
    gpio.write(5, gpio.HIGH)
    
    local bmp=require("bmp085")
    bmp.init(GPIO13,GPIO12)
    
    if pcall(function () tb=bmp.getUT() ap=bmp.getUP() end) then
    --if pcall(function () tb=bmp.getUT() ap=bmp.getUP_raw() end) then
      sT=string.format([[%s]],tb):sub(0,5)
      sAP=string.format([[%s]],ap):sub(0,5)
      print("Temperature\n"..sT.."\nPressure\n"..sAP)
    else
      print("Error reading from BMP085")
      --return
    end
    
    -- release module
    bmp = nil
    bmp085 = nil
    package.loaded["bmp085"]=nil
    
    collectgarbage()   
    
    local si=require("si7021")
    si.init(7,6)
    si7021.read(OSS)
    
    if pcall(function () it=si7021.getTemperature() ih=si7021.getHumidity() end) then
      t = string.format([[%s]],(it/100)):sub(0,5)
      h = string.format([[%s]],(ih/100)):sub(0,5)
      print("T\n"..t.."\nH\n"..h)
    else
      print("Error from si7021")
      return
    end
    
    -- release module
    si = nil
    si7021 = nil
    package.loaded["si7021"]=nil
    
    collectgarbage()   