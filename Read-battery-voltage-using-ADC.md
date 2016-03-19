If you use a 1M resistor connect from P3 VCC-5V-IN to ADC EX, you can use ESP8266 build-in AD to read the voltage of the USB power input.

      local  = adc.read(0)
      print(v)