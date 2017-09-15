<img src="images/firmware-flashing.png">

<p>

In keeping with our hardware-independent approach, we've put the core
Hackflight firmware in its own folder, 
[<b>include</b>](https://github.com/simondlevy/Hackflight/tree/master/include).  Since 
Arduino requires all firmware for a sketch to be in the same folder, you should
copy the contents of the <b>include</b> folder into the
<b>ladybug/hackflight</b> folder.  Then, using the Arduino IDE, open the
<b>hackflight.ino</b> sketch and flash it onto your LadybugFC.  If everything's
working, the blue LED on the board will flash rapidly for a moment, indicating
its startup sequence. 

## Hackflight GCS*

<img src="images/gcs-imu.png">

<p>

Although Hackflight was designed to be programmable entirely with Arduino, it
is useful to get some visual feedback on things like vehicle orientation and RC
receiver channel values.  Consistent with our minimalist approach, we've provided a
simple "Ground Control Station" (GCS) to support this.  

To run the GCS on Windows, download and unzip [this file](http://home.wlu.edu/~levys/hackflight-gcs.zip), open it, and click on <b>hackflight.exe</b>.  Windows will probably ask you if it's okay to run the program (<b>Windows protected your PC / More info / Run anyway</b>).  Choose the port on which you're connected to your LadybugFC, click <b>Connect</b>, and you should be able to manipulate the board and see the orientation of your hypothetical quadcopter.  Once that's working, you'll probably want to put a shortcut to hackflight.exe on your Desktop.

For other operating systems (or to develop GCS yourself), you'll need to install:

* Python 2.7 (We're working on a Python3 version!)

* pySerial for Python 2.7

* MSPPG, a parser generator for the Multiwii
Serial Protocol (MSP) messages used by the Hackflight firmware.  After cloning
the Hackflight repository, follow this
[README](https://github.com/simondlevy/Hackflight/tree/master/parser) to
install MSPPG on your computer.  

Then use your favorite Python IDE (we prefer IDLE, which comes bundled with Python) to open and run the <b>hackflight.py</b> script in <b>gcs/python</b>.  

<hr>

<b>Next</b>: [Motor connectors](https://github.com/simondlevy/Hackflight/wiki/D.-Motor-connectors)

