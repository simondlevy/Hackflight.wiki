Before flashing the Hackflight firmware sketch onto your SuperFly, you'll need to 
prepare your Arduino to work with the ESP8266 chip onboard the SuperFly,
by following the directions in this [repository](https://github.com/esp8266/Arduino) for Arduino.

Next, you'll need to clone a couple of github repositories into your Arduino libraries folder:

* [Hackflight](https://github.com/simondlevy/Hackflight)

* [CrossPlatformDataBus](https://github.com/simondlevy/CrossPlatformDataBus)

* [EM7180](https://github.com/simondlevy/EM7180)

Then launch the Arduino IDE and use the Tools menu to get the following configuration:

<img src="images/superfly_arduino2.png">

Now you're ready to flash the firmware: go to <sf>File / Examples / Hackflight / SuperFly</sf>

<p>

<b>Next</b>: [](https://github.com/simondlevy/Hackflight/wiki/S.03-)
