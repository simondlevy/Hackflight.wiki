<img src="images/flashing.png">

<p>


In the Arduino IDE, <b>File/Examples/Hackflight</b> contains example sketches
ready to flash onto your LadybugFC. For example, 
[ThreeDFlyCPPM](https://github.com/simondlevy/Hackflight/blob/master/examples/ThreeDFlyCPPM/ThreeDFlyCPPM.ino)
is appropriate if you're using a CPPM receiver (like the FrSky Micro RX) and an airframe like the 3DFly.
If everything's working, flashing one of these sketches onto your LadybugFC
will cause the blue LED on the board to flash rapidly for a moment,
indicating its startup sequence. 

## Hackflight GCS*

<img src="images/gcs-imu.png">

<p>

Although Hackflight was designed to be programmable entirely with Arduino, it
is useful to get some visual feedback on things like vehicle orientation and RC
receiver channel values.  Consistent with our minimalist approach, we've provided a
simple "Ground Control Station" (GCS) to support this.  

To run the GCS on Windows, download and unzip [this
file](http://home.wlu.edu/~levys/hackflight-gcs.zip), open it, and click on
<b>hackflight.exe</b>.  Windows will probably ask you if it's okay to run the
program (<b>Windows protected your PC / More info / Run anyway</b>).  Choose
the port on which you're connected to your LadybugFC, click <b>Connect</b>, and
you should be able to manipulate the board and see the orientation of your
hypothetical quadcopter.  Once that's working, you'll probably want to put a
shortcut to hackflight.exe on your Desktop.

For other operating systems (or to develop GCS yourself), you'll need to install:

* Python 2.7 (We're working on a Python3 version!)

* pySerial for Python 2.7

* MSPPG, a parser generator for the Multiwii
Serial Protocol (MSP) messages used by the Hackflight firmware.  After cloning
the Hackflight repository, follow this
[README](https://github.com/simondlevy/Hackflight/tree/master/extras/parser) to
install MSPPG on your computer.  

Then use your favorite Python IDE (we prefer IDLE, which comes bundled with
Python) to open and run the <b>hackflight.py</b> script in <b>Hackflight/extras/gcs/python</b>.  

<hr>

<b>Next</b>: [Motor connectors](https://github.com/simondlevy/Hackflight/wiki/E.-Motor-connectors)

