
Before you can program your SuperFly, you're going to need to solder on some connectors to allow you to talk to
it from your computer.  

Here's a photo of the SuperFly, with the
[2mm-pitch break-apart male header pins](https://www.adafruit.com/product/2671)
I used for the connection:

<img src="images/2mm_headers.jpg">

The three-pin header goes into the 3V3/GND/SDA Plated Through-Holes (PTH), and
the two-pin header goes into the TX/RX PTH.

While you're soldering, you may as well also solder on the power cable.  For 3.7-Volt micro-copter builds like this,
I prefer the popular
[Walkera connectors](https://www.amazon.com/gp/product/B00VRZ0GBK/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1).

Here's the SuperFly with the Walkera connector soldered on:

<img src="images/superfly_walkera.jpg">

In retrospect, I should have soldered the connector through the top of the board instead of the bottom, to leave
more clearance on the bottom for attaching the SuperFly to the airframe!

Once you've got the pin headers and power connector soldered on, you're going to need a way of connecting the 
pin headers to a [USB-to-TTL adapter](https://www.amazon.com/KNACRO-CP2102-Module-Download-Converter/dp/B0721B3HMD/)
(commonly called an <i>FTDI Adapter</i>, after the company that makes several
popular versions), so you can program and test your SuperFly on your computer. A set of 
[Female-Female 2.54 to 2.0mm Jumper Wires](https://www.adafruit.com/product/1919) serves the purpose nicely.
These wires come in pairs, so to ground out the SDA line for flashing the firmware onto the SuperFly,
I soldered an additional 2.54mm wire to one of the pairs:

<img src="images/ftdi.jpg">

<p>

<b>Next</b>: [Flashing the Firmware](https://github.com/simondlevy/Hackflight/wiki/S.02-Flashing-the-SuperFly-Firmware)
