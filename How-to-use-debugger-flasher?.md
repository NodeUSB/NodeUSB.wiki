## Debug
NodeUSB debugger use CH340G chip based USB-UART adapter.
You need to download driver first if your computer failed to find the driver:
http://www.wch.cn/download/CH341SER_ZIP.html

This is how the debugger looks like:
![NodeUSB debugger](https://lh3.googleusercontent.com/VumDi65JZYPXGqg5euGYdDIwLUfG6aAY5zqMtwL7t2k=w1920-h919-no)

![NodeUSB debugger](https://lh3.googleusercontent.com/_HyMjgwHfFajhjgs3ghtVnUbCvReN9qwudX60-rTj3s=w1920-h756-no)

For debugging and upload Lua scripts, all you need to do is plug the NodeUSB debugger into your Computer's USB port, then plug NodeUSB into debugger, like that:
![](https://lh3.googleusercontent.com/5I3Sla9dbq3dW8ErefbfsdciDCI2bTBTEThkWhIIv-A=w1663-h935-no)

After you connect NodeUSB to debugger, you can use your favorite tools to upload scripts, check debug output.

ESPlorer is a good open source desktop based IDE written in Java, you can download it from here:
http://esp8266.ru/esplorer/

## Flash firmware
To flash firmware on ESP8266, You need connect GPIO0 to GND. To do that, you can use our expansion PCB, both I shape and L shape would work.

1. Solder 4 pin 2.54mm header to expansion PCB if needed. And Solder USB male connector.
2. Plug a jumper between GND and D-.
3. Unplug the NodeUSB from the debugger, plug expansion PCB into NodeUSB.
4. Plug NodeUSB into debugger.
5. Flash firmware using NodeMCU flasher: https://github.com/nodemcu/nodemcu-flasher

Here are the pictures on how it looks like:
Use L Shape PCB:
![](https://lh3.googleusercontent.com/8ierI2BWaSj10_Cxlwu501GOiMPAR-ExuA6xKX0FHw=w1712-h963-no)

Use I Shape PCB:
![](https://lh3.googleusercontent.com/zf1yt4w4pmFH81xdV7pKd56iZmb5oWIjejcXVyrYgQ=w1643-h924-no)

### For NodeUSB bare core (Without USB female sockets)
You can use 90 degree 2.54mm to plug into pins marked as J2, and use jumper to connect GND (close to USB male) and the pin besides it.

## Use other USB-UART adapters, FTDI, CP210x , BlueTooth etc.
You can I shape expansion PCB or L shape expansion PCB to make a debugger/flasher yourself.

## Notes for Yosemite (Mac OS X 10.10.x)
In Yosemite, the signing method for kernel drivers has changed, and the current drivers will not be able to run, normally. However, [there is a workaround](http://www.bite-code.com/2015/01/19/ch340g-usb-arduino-clones-on-osx-yosemite/).

1. Download the [Mac WCH340G driver](http://www.wch.cn/download/CH341SER_MAC_ZIP.html)
2. Unzip, open the package, and run the installer
3. In a terminal window, execute this command: `sudo nvram boot-args="kext-dev-mode=1"`
4. Reboot

The command above will enable developer mode for kernel extensions, which allows unsigned drivers to run.
