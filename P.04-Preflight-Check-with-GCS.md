<img src="images/gcs-imu.png">

<p>

Now that you've got your TinyPICO controller mounted on your vehicle &ndash; <b>with the
propellers removed</b> &ndash; it's time to flash the Hackflight firmware onto
the TinyPICO and make sure that everything works.  

In the Arduino IDE, <b>File/Examples/Hackflight/TinyPICO/TinyPicoDsmx</b> contains a sketch
for flying the a brushless quadcopter like the Blackhawk using a DSMX receiver
like the LemonRX.  (This sketch also depends on my [DSMRX](https://github.com/simondlevy/dsmrx) 
library, which you should clone before trying to run the sketch.)   If you have an SBUS
receiver, take a look at 
[this sketch](https://github.com/simondlevy/Hackflight/blob/master/examples/Bonadrone/SBUSLevelSimon/SBUSLevelSimon.ino),
which shows how easy it is to swap in the code for SBUS (after cloning my 
[SBUSRX](https://github.com/simondlevy/SBUSRX) library.)

Although Hackflight was designed to be programmed and debugged entirely with
Arduino, it is useful to get some visual feedback to make sure your sketch is
working .  Consistent with our minimalist approach, we've provided a simple
"Ground Control Station" (GCS) to support this kind of testing.  

To run the GCS on Windows, download and unzip [this
file](https://simondlevy.academic.wlu.edu/files/software/hackflight-gcs.zip), open it, and click on
<b>hackflight.exe</b>.  Windows will probably ask you if it's okay to run the
program (<b>Windows protected your PC / More info / Run anyway</b>).  Choose
the port on which you're connected to your TinyPICO, click <b>Connect</b>, and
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
button to choose your com port (e.g., <b>COM11</b> for Windows, <b>/dev/ttyACM0</b> for Linux).
Having chosen your com port, click on the <b>Connect</b> button, and you should
see a quadcopter image like the one above.  Manipulating the board should move
the image in the corresponding way.

Now, having turned your transmitter on, click the <b>Receiver</b> button in the
GCS.  You should see something like this:

<img src="images/gcs-rx2.png"> 

<p>

Moving the sticks and auxiliary switch on your transmitter should cause the
corresponding channel-bars to move in the GCS.  If the wrong bars are moving in
the GCS, or you're not getting the full range of motion,
you'll need to configure the mixer and/or servo setup on your transmitter.  For Spektrum transmitters
we found [this video](https://www.youtube.com/watch?v=UAgq0ts0NWg) helpful.  For Taranis, we're using the latest Open-TX [firmware](http://downloads.open-tx.org/2.2/sdcard/), which defaults to the TAER (Throttle-Aileron-Elevator-Rudder) channel setup.  By clicking the <b>Menu</b> and then clicking the <b>Page</b> button five times, we can add a switch to the mix (we use SC, because it's convenient for right-handed access), yielding the following mix:

* CH1 100 Thr
* CH2 100 Ael
* CH3 100 Ele
* CH4 100 Rud
* CH5 100 SC

Finally, with <b>with the propellers removed</b>, you can plug in the battery
and test the motors.  Because the battery will supplying power to the TinyPICO via the
5V regulator from the PDB, you'll want a USB cable with the 5V (red) line cut, like this one:

<img src="images/usbli.jpg"> 

<p>

After clicking <b>Connect</b>, click the <b>Motors</b>
button.  Click the little checkbox to confirm that you've (wait for it ...)
<b>REMOVED THE PROPELLERS</b>, and you'll see an image like this:

<img src="images/gcs-motors.png">

<p>

Now you can click on the location of each motor and use the slider to run the motor from 0% through
100% of its speed range (though there's probably no reason to go above 50%).  By placing your thumb
on the motor shaft as it is spinning, you can ensure that the motor is spinning in the correct direction
described above.

If everything checks out, you're ready to <b>disconnect the battery</b>, mount the propellers, reconnect
the battery, and take your maiden flight.  [Happy landings](https://www.youtube.com/watch?v=5Tj6VXEVXMg)!
