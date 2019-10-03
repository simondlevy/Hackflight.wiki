In addition to the Butterfly and Ultimate Sensor Fusion Solution (USFS) boards, you will need a set of breakout pin headers to connect the two boards.  I found
these 
[extra-long headers](https://www.amazon.com/Gikfun-2-54mm-Single-Breakaway-Arduino/dp/B00U8OCENY)
well-suited to the task, because they will protrude enough to allow you to
attach jumper wires on top of the &ldquo;sandwich&rdquo; made by the two
boards.  

After breaking off two rows of 14 pins each, I pushed the yellow plastic brackets
down a bit to further lengthen the pins on one side of each row. Then I inserted the headers
long-side-down in a prototyping board (breadboard), and mounted the Butterfly on the headers
as shown here, making it easy to solder the headers onto the board:

<img src="images/butterfly_soldering2.jpg">

<br><br>

Once you've soldered the headers onto the Butterfly, you can turn it over and solder the USFS on top, 
as shown below.  <b>Be careful to note the position and orientation of the USFS with respect to the Butterfly: the
SDA pin of the USFS should be correspond to location D7 on the Butterfly</b>. 
(For the layout of the Butterfly board, see 
[this figure](https://cdn.tindiemedia.com/images/resize/R--ljM0GyJIlPsCN0o3DMpooSEY=/p/full-fit-in/1782x1336/i/32456/products/2017-05-11T22%3A15%3A35.610Z-ButterflyPinmap.png).)
Note that I've also soldered headers onto the remaining pins on the board, after
pushing down the yellow brackets to even them up with the other headers:

<img src="images/butterfly_fc.jpg">

Once you've got all the headers soldered on, you'll want to use a small diagonal cutter to snip off the pins
protruding from the solder joints on the bottom.

## EM7180 SENtral Sensor Hub calibration

Now would be a good time to calibrate the EM7180 SENtral Sensor Hub unit on the
USFS, as described in this
[tutorial](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/F.--Magnetometer-and-Accelerometer-Calibration).
Although your Butterfly controller will fly your vehicle pretty well without calibration,
you'll want to calibrate it to get the full
[advantage](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/H.-Typical-Results-Using-the-SENtral)
of accuracy provided by the EM7180.  

First, you'll need to clone the [EM7180](https://github.com/simondlevy/EM7180) and
[CrossPlatformDataBus](https://github.com/simondlevy/CrossPlatformDataBus) library into your 
Arduino/libraries folder.  As usual with Arduino, you'll need to close and
re-open the Arduino IDE to access the new libraries.  Under
<b>File/Examples</b>, you should see a new menu <b>EM1780</b>. Flash
<b>File/Examples/EM7180/WarmStartAccCal</b> onto your Butterfly and follow the
directions in the tutorial to complete the calibration.

<hr>

<b>Next</b>: [Powering the Butterfly](https://github.com/simondlevy/Hackflight/wiki/B.02-Powering-the-Butterfly)
