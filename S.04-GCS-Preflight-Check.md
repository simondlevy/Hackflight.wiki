<img src="images/gcs-imu.png">

<p>

Although Hackflight was designed to be
programmable entirely with Arduino, it is useful to get some pre-flight visual feedback on
from the IMU (orientation angle) and receiver.  Consistent with our minimalist
approach, we've provided a simple "Ground Control Station" (GCS) to support
this kind of testing.  

Now is a good time to remind you of the &ldquo;First Commandment&rdquo; of multirotors:
<b>ALWAYS TEST WITH THE PROPELLERS REMOVED</b>.  Since we haven't gone over the connection
and testing of motors yet, you probably don't have any motors connected to your SuperFly,
let alone propellers, but I can't emphasize enough how vital it is to develop this
important safety habit early on!

To run the GCS on Windows, download and unzip [this
file](http://home.wlu.edu/~levys/hackflight-gcs.zip), open it, and click on
<b>hackflight.exe</b>.  Windows will probably ask you if it's okay to run the
program (<b>Windows protected your PC / More info / Run anyway</b>).  Choose
the port on which you're connected to your SuperFly, click <b>Connect</b>, and
you should be able to manipulate the board and see the orientation of your
hypothetical quadcopter.  Once that's working, you'll probably want to put a
shortcut to hackflight.exe on your Desktop.

For other operating systems (or to develop GCS yourself), you'll need to install:

* Python

* pySerial

* MSPPG, a parser generator for the Multiwii
Serial Protocol (MSP) messages used by the Hackflight firmware.  After cloning
the Hackflight repository, follow this
[README](https://github.com/simondlevy/Hackflight/tree/master/extras/parser) to
install MSPPG on your computer.  

Then use your favorite Python IDE (we prefer IDLE, which comes bundled with
Python) to open and run the <b>hackflight.py</b> script in <b>Hackflight/extras/gcs/python</b>.  

Whichever way you launch the GCS, you can use the com-ports menu next the the <b>Connect</b>
button to choose your com port (e.g., <b>COM11</b> for Windows, <b>/dev/ttyUSB0</b> for Linux).
Having chosen your com port, click on the <b>Connect</b> buton, and you should
see a quadcopter image like the one above.  Manipulating the board should move
the image in the corresponding way.

Now, having turned your transmitter on, click the <b>Receiver</b> button in the
GCS.  You should see something like this:

<img src="images/gcs-rx2.png"> 

<p>

Moving the sticks on your controller should cause the corresponding channel-bars to move in the GCS.  

Because Hackflight support for SuperFly is still under development, the the Aux1 (flight mode) switch is disabled,
and you are always flying in [self-level mode](https://oscarliang.com/rate-acro-horizon-flight-mode-level).
The Aux2 switch is for arming: pull the right trigger to arm for takeoff, then pull again to disarm after landing.

Once you've succesfully pre-flight tested with GCS, it's time to connect the motors.

<hr>

<b>Next</b>: [Motor connection](https://github.com/simondlevy/Hackflight/wiki/S.05-Motor-connection)
