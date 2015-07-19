### There are 2 different shapes of OLED nodes: L-Shape and I-Shape ###

L-Shape OLED is powered by USB output power switch. (Controlled by GPIO4)

###How to use L-Shape OLED###

Connect L-Shape OLED to J2 USB female socket like in this picture:
![](https://lh3.googleusercontent.com/GCgnxhxWnlFiYUymQnmGrP6UDfJ1uJJw6t1C7XnHO-Q=w1954-h1143-no)

Upload Lua codes to NodeUSB:

    --gpio4 is index 2
    gpio.mode(2, gpio.OUTPUT, gpio.PULLUP)
    gpio.write(2, gpio.HIGH)
    
    function init_i2c_display()
         sda = 3 --GPIO0
         scl = 4 --GPIO2
         sla = 0x3c
         i2c.setup(0, sda, scl, i2c.SLOW)
         disp = u8g.ssd1306_128x64_i2c(sla)
    end
    
    function drawNode()
        disp:setScale2x2()
         disp:setFont(u8g.font_6x10)
         disp:drawStr( 0+0, 8+0, "NodeUSB is")
         disp:drawStr( 0+0, 25+0, "awesome!")
    end
    
    function test()
        disp:firstPage()
        repeat
          drawNode(draw_state)
        until disp:nextPage() == false
    end
    
    init_i2c_display()
    test()


If you want to keep the OLED node on when NodeUSB in deep sleep mode, you can solder 2.5mm headers to P3, and use a jumper to short it. It will by-pass the AO6604 IC.
