There is a known issue NodeUSB does not work with some USB chargers and batteries.
The problem is finally solved.
Some some USB power chargers, batteries short the D+, D- pins, when NodeUSB boot, it will output some initial information, and because D+, D- connected, the output will feed into the input, and cause NodeMCU panic and reboot. It is a endless boot, panic, reboot cycle.

The solution is change the firmware, swap UART to pin 13, 15 as soon as the chip boot, and in init.lua, use uart.alt(0) to swap the UART back. 

      tmr.alarm(1,1500,0,function()
          uart.alt(0)
          tmr.stop(1)
      end)

