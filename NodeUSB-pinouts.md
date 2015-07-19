NodeUSB V1 have 2 USB female connectors: J2 and J3

If you point NodeUSB to left like this picture, J2 is the top one, J3 is the bottom one:
[![](https://lh3.googleusercontent.com/nadIn7Yi4UZQqHP0unZgiBpaeeBeSNAuNQ0RiYrY52U=w2020-h884-no)](https://lh3.googleusercontent.com/nadIn7Yi4UZQqHP0unZgiBpaeeBeSNAuNQ0RiYrY52U=w2020-h884-no)

**J2 pins: GND, GPIO0, GPIO2, VCC-Out(Controlled by GPIO4)**

**J3 pins: GND, GPIO13, GPIO12, GPIO14**


NodeUSB V1 has the ability to switch power output on the USB connector J2(If you point USB male down, J2 is on left side.)

The USB power switch is controlled by GPIO4, rating of 20V, 2A (AO6604 IC)

**If you want to by pass the USB power switch, you can solder 2.5mm headers to P3, and use a jumper to short it**

For other pins on the main board, see this picture:
[![](https://lh3.googleusercontent.com/lBNv594BbeKiXgDxjEl9HYj8zPl0-2gQr5si-gKmOwU=w1547-h964-no)](https://lh3.googleusercontent.com/lBNv594BbeKiXgDxjEl9HYj8zPl0-2gQr5si-gKmOwU=w1547-h964-no)