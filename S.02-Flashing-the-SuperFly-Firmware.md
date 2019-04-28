Before flashing the Hackflight firmware sketch onto your SuperFly, you'll need to 
prepare your Arduino to work with the ESP8266 chip onboard the SuperFly,
by following the directions [here](https://github.com/esp8266/Arduino#using-git-version-basic-instructions).

Next, you'll need to clone a couple of github repositories into your Arduino libraries folder:

* [Hackflight](https://github.com/simondlevy/Hackflight)

* [CrossPlatformDataBus](https://github.com/simondlevy/CrossPlatformDataBus)

* [EM7180](https://github.com/simondlevy/EM7180)

Then launch the Arduino IDE and use the Tools menu to get the following configuration:

<img src="images/superfly_arduino2.png">

Now you're ready to flash the firmware: <b>before connecting the FTDI adapter
to a USB port or extender cable</b>, carefully connect the jumper wires from the
adapter to the Arduino, making sure to connect the 3.3V jumper (red) to the 3.3V pin, the ground 
jumper (brown) to GND, the TX jumper (green) to the RX pin, and the RX jumper (blue) to the TX pin.

<img src="images/superfly_flashing.jpg">

Then plug the FTDI adapter into a USB port or extender cable, and in the <b>Tools/Port</b>, select the
new port that shows up. (On my Windows 10 computer this is <b>COM 6</b>, and on my Ubuntu computer
it's <b>/dev/ttyUSB0</b>.)

Back in the Arduino IDE, go to <b>File / Examples / Hackflight / SuperFly</b>, and click on the Upload
(right-arrow) button to upload the firmware.  If you've set everything up right, you should see, after
several seconds, a progression of <b>......</b> characters in the IDE, indicating the progress of
the upload. When it reaches 100%, the SuperFly's blue LED will flash quickly for a second or so, indicating
that it is running the Hackflight firmware.

Once you've successfully flashed the firmware, I recommend unplugging the FTDI adapter from the USB port/cable,
removing the SDA-shorting (yellow) jumper, and reconnecting the other jumpers, before proceeding.

<p>

<b>Next</b>: [Connecting over WiFi](https://github.com/simondlevy/Hackflight/wiki/S.03-Connecting-over-WiFi)
