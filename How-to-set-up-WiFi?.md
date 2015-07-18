## There are 3 ways to set up WiFi for NodeUSB
1. Manually add ssid and password using debugger and Lua scripts
1. Using Android App
1. Using WEb App


### Add ssid and password using debugger and Lua scripts
1. Connect debugger, find out the COM port of the debugger. (Win32: COMxx, Linux: /deb/ttyUSBxx, Mac: /dev/ttyXX)
2. Use ESPlorer or any UART terminal software to connect to NodeUSB(Putty, realterm)
3. Run this Lua code from the terminal: wifi.setmode(wifi.STATION); wifi.sta.config(ssid,passwd);

### Using Android App
Download App from here:
https://play.google.com/store/apps/details?id=com.nodeusb

### Using Web App  
http://setup.nodeusb.com  


NodeUSB will automatically run Web IDE script after connected to WiFi.
The IP address should show up on this page (If not, please try setup again):
http://i.nodeusb.com

