You probably purchased your SuperFly with a particular brushed-motor quadcopter build in mind.  Here, I will focus on
a build using the inexpensive, popular Syma X5C quadcopter.  Thanks to its lightweight, crash-tolerant frame and gentle
flight characteristics, I've found this vehicle particularly well-suited for prototyping new flight-control hardware
and firmware.

As you can see in the image below, I removed the original flight controller
LED wires from the Syma X5C, then used some E6000 adhesive to attach a little 3D-printed [mounting
plate](https://www.thingiverse.com/thing:1939511) to the cross-braces:

<img src="images/syma_stripped.jpg">

Next I used a cigarette lighter to burn off 5mm or so of insulation from the
motor wires, tinned the wires with some solder, and soldered them to the motor PTHs
on the SuperFly (paying careful attention to the polarity!), and used 3M VHB
double-sided tape to mount the SuperFly on the platform. (For my build I
actually needed additional 3D-printed shim to do this.)  

<img src="images/syma_mounted.jpg">

Finally &ndash; <b>with the propellers still off</b> &ndash; connect the Syma's 3.7V battery to the 
SuperFly battery connector, re-connect the FTDI adapter jumpers (omitting the grounded SDA jumper), re-launch
Hackflight GCS, select the appropriate COM port, and click the <b>Connect</b> button. Then click the <b>Motors</b> 
button.  Click the little checkbox to confirm that you've (wait for it ...) <b>REMOVED
THE PROPELLERS</b>, and you'll see an image like this:

<img src="images/gcs-motors.png">

<p>

Now you can click on the location of each motor and use the slider to run the motor from 0% through
100% of its speed range (though there's probably no reason to go above 50%).  By placing your thumb
lightly on the motor shaft as it is spinning, you can ensure that the motor is spinning in the correct direction
shown in the image.

<hr>

<b>Next</b>: [PID Tuning and Maiden Flight](https://github.com/simondlevy/Hackflight/wiki/S.06-PID-tuning-and-maiden-flight)
