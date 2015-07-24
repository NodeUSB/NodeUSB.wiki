Sign up an account on this page(Now Google account only, will add Facebook later)
http://as.nodeusb.com/

Add your NodeUSB core by mac address or by follow the set up procedure.
(Your Node need to be in same network when you add it at the first time.)

Use IDE to upload [postrun.lua](https://github.com/NodeUSB/lua-examples/blob/master/codes/postrun.lua) to NodeUSB, compile to postrun.lc after uploaded the script.

### Using USB Power supply ### 

Upload [init-power.lua](https://github.com/NodeUSB/lua-examples/blob/master/codes/init-power.lua) to NodeUSB.
Use Access token to replace pKey, for example, if you Access token is: 68b238b85b97455abba1d9ccea069033 , change the code to:

    local pKey="68b238b85b97455abba1d9ccea069033"
    local host="asnodes.appspot.com"
    
    local pr = require("postrun")
    
    i = 0
    j = 0
    
    tmr.alarm(1,8000,1,function()
    
      local ip = wifi.sta.getip()
      if(ip==nil) then
           print("Down")
           if(j>=3) and (i>4) then
                print("Reset")
                node.restart()
           end
           j = j + 1
      else
           j = 0
           --connected to WiFi, send sensor data, then run code from server
         local m = node.heap()
         local mac = wifi.sta.getmac()
    
          --server can return lua code to turn off LED, etc
         local sPostData = string.format([[a=led&ip=%s&m=%s&mac=%s&at=%s]],ip,m,mac,pKey)
    
         print(sPostData)
         pr.post(host,sPostData)
    
      end
    
      print(i..","..node.heap())
      i = i + 1
    
    end)


Update the code, and plug NodeUSB into USB power supply.

Now go back to: http://as.nodeusb.com/
Click Codes: -> add
'Code Name', type 'ON', 'Write Code Here', copy and paste 'gpio.mode(2, gpio.OUTPUT)
gpio.write(2, gpio.HIGH)' , click Save.

Click Codes: -> add
'Code Name', type 'OFF', 'Write Code Here', copy and paste 'gpio.mode(2, gpio.OUTPUT)
gpio.write(2, gpio.LOW)' , click Save.

Now when you click push of the ON Code, LED will be turned ON. If you click push of the OFF Code, LED will be turned OFF.