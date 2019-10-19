## TinyPICO DIY Flight Controller: Arduino setup

<img src="images/tinypico.png" width=500>

<p>

If you haven't already installed the latest version of the [Arduino
IDE](https://www.arduino.cc/en/Main/Software), you should do that now.  If you're running Windows, you should choose to top-listed item, <b>Windows installer</b> (instead of the Windows app store).  Linux users can follow [these instructions](https://www.arduino.cc/en/Guide/Linux), and Mac OS X users can follow [these](https://www.arduino.cc/en/Guide/MacOSX). Whichever OS you're running, please consider donating to the Arduino Project as part of the download!

Next, follow this short [video](https://www.youtube.com/watch?v=mBaS3YnqDaU) to install ESP32 support for Arduino.

If you haven't already cloned the Hackflight
[repository](https://github.com/simondlevy/Hackflight) into your
<b>Arduino/libraries</b> folder, do that now.  You will also need to clone the
[EM7180](https://github.com/simondlevy/EM7180) repository and the
[CrossPlatformDataBus](https://github.com/simondlevy/CrossPlatformDataBus) repository to 
support the Ulimate Sensor Fusion Solution (USFS) board. (Typically, your <b>Arduino</b>
folder is in your <b>Documents</b> folder on Windows and OS X, and in your home
folder on Linux.  Keeping your hardware support and libraries in this folder,
instead of in the Arduino IDE installation folder, will ensure that they
persist after you download subsequent versions of the Arduino IDE.) Next, clone
[this repository](https://github.com/plerup/espsoftwareserial) into your
<b>Arduino/libraries</b> folder. (This repository will allow you to connect a
serial RC receiver to the TinyPICO, which lacks pins for Serial1 and Serial2.) Launch the Arduino IDE and under
<b>Tools/Boards</b> you should see several new boards in a section <b>ESP32 Arduino</b>,
menu, including <b>TinyPICO</b>.

## Blinky

Of course, no Arduino setup can be complete until you test your board with the beloved
LED Blink sketch! This is especially fun on the TinyPICO, thanks to its multi-color LED.
Having launched the Arduino IDE, under <b>Tools/Board</b> choose 
<b>TinyPICO</b> and under <b>Tools/Port</b> select the serial port on which your
board is connected.  

Under <b>File/Examples/Examples from Custom Libraries</b> choose <b>TinyPICO Helper Library / TinyPICO_Funky_LED</b>. Flash
the sketch, and the LED on the board should start cycling through its spectrum of colors.

<hr>

<b>Next</b>: 
<br>[Adding the Ultimate Sensor Fusion Solution](https://github.com/simondlevy/Hackflight/wiki/P.01-Adding-the-USFS)

