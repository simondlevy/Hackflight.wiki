In addition to the TinyPICO and Ultimate Sensor Fusion Solution (USFS) boards,
you will need a set of breakout pin headers to connect the two boards.  I found
these [extra-long headers](https://www.amazon.com/Gikfun-2-54mm-Single-Breakaway-Arduino/dp/B00U8OCENY)
well-suited to the task, because they will protrude enough to allow you to
attach jumper wires on top of the &ldquo;sandwich&rdquo; made by the two
boards.  

After breaking off two rows of 10 pins each, I pushed the yellow plastic brackets
down a bit to further lengthen the pins on one side of each row. Then I inserted the headers
long-side-down in a prototyping board (breadboard), and mounted the TinyPICO on the headers
as shown here, making it easy to solder the headers onto the board:

<img src="images/tinypico_soldering.jpg">

Now that you've got the pins soldered onto the TinyPICO, it's time to mount the USFS.  Because we're interested
only in the pins on the right-hand side of the USFS (SDA/SCL/3.3V/GND), it's easier to mount it on the bottom of the
TinyPICO than the top, soldering only the right-side pins, and thereby leaving
the other side of the TinyPICO free to use for other connections.  As shown in
the image below, it helps to use a couple of layers of [VHB
tape](https://www.amazon.com/gp/product/B00XIMFZVQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
on the bottom of the TinyPICO.  Note that we've also snipped off all but the five pins that we will use to talk to the
USFS:

<img src="images/tinypico_vhb.jpg">

<br><br> Here is the same view of the TinyPICO, after soldering on the USFS:

<img src="images/tinypico_usfs_bottom.jpg">

<br><br> Here is a side view:

<img src="images/tinypico_usfs_side.jpg">

<br><br>

## EM7180 SENtral Sensor Hub calibration

Now would be a good time to calibrate the EM7180 SENtral Sensor Hub unit on the
USFS, as described in this
[tutorial](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/F.--Magnetometer-and-Accelerometer-Calibration).
Although your TinyPICO controller will fly your vehicle pretty well without calibration,
you'll want to calibrate it to get the full
[advantage](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/H.-Typical-Results-Using-the-SENtral)
of accuracy provided by the EM7180.  

First, you'll need to clone the [EM7180](https://github.com/simondlevy/EM7180) and
[CrossPlatformDataBus](https://github.com/simondlevy/CrossPlatformDataBus) library into your 
Arduino/libraries folder.  As usual with Arduino, you'll need to close and
re-open the Arduino IDE to access the new libraries.  Under
<b>File/Examples</b>, you should see a new menu <b>EM1780</b>. Flash
<b>File/Examples/EM7180/WarmStartAccCal</b> onto your TinyPICO and follow the
directions in the tutorial to complete the calibration.

<hr>

<b>Next</b>: [Powering the TinyPICO](https://github.com/simondlevy/Hackflight/wiki/B.02-Powering-the-TinyPICO)
