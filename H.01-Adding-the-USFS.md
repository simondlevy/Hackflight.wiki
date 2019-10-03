In addition to the Huzzah32 and Ultimate Sensor Fusion Solution (USFS) boards,
you will need a set of [breakout pin headers](https://www.adafruit.com/product/392) to connect the two boards.  

Once you've got all the headers soldered on, you'll want to use a small diagonal cutter to snip off the pins
protruding from the solder joints on the bottom.

Next you'll want to add some
[VHB tape](https://www.amazon.com/gp/product/B00XIMFZVQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) on top of the 
silver-colored WROOM-32 module to secure the USFS in place for soldering. <b>Be
careful to note the position and orientation of the USFS with respect to the
Huzzah32: the SDA pin of the USFS should be correspond to the SDA pin (23) on
the Huzzah32</b>.  (For the layout of the Huzzah32 board, see
[this figure](https://docs.zerynth.com/latest/_images/adafruithuzzah32pin.jpg).)

<img src="images/esp32_sandwich.jpg">

## EM7180 SENtral Sensor Hub calibration

Now would be a good time to calibrate the EM7180 SENtral Sensor Hub unit on the
USFS, as described in this
[tutorial](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/F.--Magnetometer-and-Accelerometer-Calibration).
Although your DIY Huzzah32 flight controller will fly your vehicle pretty well without calibration,
you'll want to calibrate it to get the full
[advantage](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/H.-Typical-Results-Using-the-SENtral)
of accuracy provided by the EM7180.  

First, you'll need to clone the [EM7180](https://github.com/simondlevy/EM7180) and
[CrossPlatformDataBus](https://github.com/simondlevy/CrossPlatformDataBus) library into your 
Arduino/libraries folder.  As usual with Arduino, you'll need to close and
re-open the Arduino IDE to access the new libraries.  Under
<b>File/Examples</b>, you should see a new menu <b>EM1780</b>. Flash
<b>File/Examples/EM7180/WarmStartAccCal</b> onto your Huzzah32 and follow the
directions in the tutorial to complete the calibration.

<hr>

<b>Next</b>: [Powering the Huzzah32](https://github.com/simondlevy/Hackflight/wiki/H.03-Powering-the-Butterfly)
