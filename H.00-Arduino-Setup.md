## Huzzah32 DIY Flight Controller: Arduino setup

<img src="images/esp32feather.png" width=500>

<p>

If you haven't already installed the latest version of the [Arduino
IDE](https://www.arduino.cc/en/Main/Software), you should do that now.  If you're running Windows, you should choose to top-listed item, <b>Windows installer</b> (instead of the Windows app store).  Linux users can follow [these instructions](https://www.arduino.cc/en/Guide/Linux), and Mac OS X users can follow [these](https://www.arduino.cc/en/Guide/MacOSX). Whichever OS you're running, please consider donating to the Arduino Project as part of the download!

Next, follow this short [video](https://www.youtube.com/watch?v=mBaS3YnqDaU) to install ESP32 support for Arduino.

If you haven't already cloned the Hackflight
[repository](https://github.com/simondlevy/Hackflight) into your
<b>Arduino/libraries</b> folder, do that now.  You will also need to clone
[this](https://github.com/simondlevy/CrossPlatformI2C) repository for sensor support. (Typically, your <b>Arduino</b>
folder is in your <b>Documents</b> folder on Windows and OS X, and in your home
folder on Linux.  Keeping your hardware support and libraries in this folder,
instead of in the Arduino IDE installation folder, will ensure that they
persist after you download subsequent versions of the Arduino IDE.) Next, clone
[this repository](https://github.com/simondlevy/grumpyoldpizza) into your
<b>Arduino/hardware</b> folder. Launch the Arduino IDE and under
<b>Tools/Boards</b> you should see several new boards toward the bottom of the
menu, including <b>Ladybug Flight Controller</b>.

## Blinky

<img src="images/blinky.png" width=500>

<p>

Of course, no Arduino setup can be complete until you test your board with the beloved
Blink sketch! Having launched the Arduino IDE, under <b>Tools/Board</b> choose 
<b>Adafruit ESP32 Feather</b> and under <b>Tools/Port</b> select the serial port on which your
board is connected.  

Under <b>File/Examples/01. Basics</b> chose <b>Blink</b>.  
Flash the Blink sketch, and the LED on the board should start blinking on and
off.  

<hr>

<b>Next</b>: 
<br>[EM7810 SENtral Sensor Hub](https://github.com/simondlevy/Hackflight/wiki/L.01-EM7180-SENtral-Sensor-Hub)

