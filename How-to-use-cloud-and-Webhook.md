Sign up an account on this page(Now Google account only, will add Facebook later)
http://as.nodeusb.com/

Add your NodeUSB core by mac address or by follow the set up procedure.
(Your Node need to be in same network when you add it at the first time.)
Copy the Access token of the NodeUSB you added.

![](https://lh3.googleusercontent.com/4wotmLn14g_5mFvbeeaJ616oXTT-7UdXiyBPgsv6KQ=w661-h253-no)

Use IDE to upload [postrun.lua](https://github.com/NodeUSB/lua-examples/blob/master/codes/postrun.lua) to NodeUSB, compile to postrun.lc after uploaded the script.

### Power NodeUSB using USB Power supply

Upload [init-power.lua](https://github.com/NodeUSB/lua-examples/blob/master/codes/init-power.lua) to NodeUSB.
Rename to init.lua. (Or just put one line of code in init.lua: dofile("init-power.lua") )
Use Access token to replace pKey, for example, if you Access token is: 68b238b85b97455abba1d9ccea069033 , change the code to:

    local pKey="68b238b85b97455abba1d9ccea069033"
    local host="asnodes.appspot.com"
    
    local pr = require("postrun")
    
    i = 0
    j = 0
    
    tmr.alarm(1,5000,1,function()
    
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

**postrun is a Lua library that post data, and run the Lua script returned from server, the init-power.lua will post data to server every few seconds, pull the results from server, if found code tag, it will run the scripts pushed from server**

Update the code, and plug NodeUSB into USB power supply.

Now go back to: http://as.nodeusb.com/
Click Codes: -> add
'Code Name', type 'ON', 'Write Code Here', copy and paste 'gpio.mode(2, gpio.OUTPUT)
gpio.write(2, gpio.HIGH)' , click Save.

Click Codes: -> add
'Code Name', type 'OFF', 'Write Code Here', copy and paste 'gpio.mode(2, gpio.OUTPUT)
gpio.write(2, gpio.LOW)' , click Save.

![NodeUSB webhook and Code Push(https://lh3.googleusercontent.com/9_6F4qdAH8hIUWUxtRZ1n-LKyv-Qfivs7B4XZ6qykw=w673-h737-no)](https://lh3.googleusercontent.com/9_6F4qdAH8hIUWUxtRZ1n-LKyv-Qfivs7B4XZ6qykw=w673-h737-no)

Now when you click push of the ON Code, LED will be turned ON. If you click push of the OFF Code, LED will be turned OFF.

**Important: When NodeUSB post the data to server, server will check if any code need to be pushed first, if there is no code in the queue, it will send 'Default response code' to NodeUSB.**

**The priority are: 1. one time push. 2. Webhook 3. Default response code **

### Power NodeUSB using Battery and Solar panel

If you use battery to power NodeUSB, make sure add deep sleep code and select it in 'Default response code'. 
All you need is one line of code, node.dsleep(60000000) is deep sleep one minute: 60,000,000 us, if you want to deep sleep 3 minutes after every post data and run, use node.dsleep(180000000).

**Note: If NodeUSB in deep sleep, the code your pushed would not run until it wakes up**

### Webhook example using Google Apps Script
Webhook allow you to use any Web Service to save the data and implement rules.

You need to create a Web App first, then add the URL in Webhook. When NodeUSB post data to server, NodeUSB server will post all the data from NodeUSB to the Webhook URL, it also add some other important data, like the IP address, location.

The easiest way is using Google Apps Script, you do not need to worry about setting up server, upload code and other tasks.

First, go to Google Driver to connect Google Apps Script:

![(https://lh3.googleusercontent.com/5PsT6jxSiHDHZelD6xBY7XdnIJuQnHw1AJYGJnzdQg=w770-h731-no)](https://lh3.googleusercontent.com/5PsT6jxSiHDHZelD6xBY7XdnIJuQnHw1AJYGJnzdQg=w770-h731-no)


Then you create an new Google Apps Script, write some javascript codes (This script will turn on LED at night 9PM, turn off in the morning 7AM):

	function isDark(){
	  var d = new Date();
	  var timestamp = d.getTime();
	  
	  //var currentTime = d.toLocaleTimeString();
	  
	  var hour = d.getHours();
	
	  if(hour>=21||hour<7){
	    return true;
	  }else{
	    return false;
	  }
	}
	
	function processRequest(e){
	  var d = new Date();
	  var timestamp = d.getTime();
	  
	  var currentTime = d.toLocaleTimeString();
	  
	  var hour = d.getHours();
	  
	  var ret = {
	    t: timestamp,
	    node: ""
	  };
	  
	  if(isDark()){  //Should also check gpio4 
	    ret.node="node:gpio.mode(2, gpio.OUTPUT, gpio.PULLUP);gpio.write(2, gpio.HIGH)";
	  }else{
	    ret.node="node:gpio.mode(2, gpio.OUTPUT, gpio.PULLUP);gpio.write(2, gpio.LOW)";
	  }
	  
	  return ret;
	}
	
	function doPost(e) {
	  return ContentService.createTextOutput(JSON.stringify(processRequest(e)))
	    .setMimeType(ContentService.MimeType.JSON);
	  
	}


Go to File->Manage versions, then Save New Version.

Go to Publish->Deploy as web app. In 'Who has access to the app:', select 'Anyone, even anonymous', click Update.

Copy the URL under 'Current web app URL:' , this is the Web App url you will put in Webhook.

