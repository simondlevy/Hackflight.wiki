You probably purchased your SuperFly with a particular brushed-motor quadcopter build in mind.  Here, I will focus on
a build using the inexpensive, popular Syma X5C quadcopter.  With its lightweight, crash-resitant frame and gentle
flight characteristics, I've found this vehicle particularly well-suited for prototyping new flight-control hardware
and firmware.

As you can see in the image below, I removed the original flight controller
LED wires from the Syma X5C, and used some E6000 adhesive to attach a little 3D-printed [mounting
plate](https://www.thingiverse.com/thing:1939511) to the cross-braces:

<img src="images/syma_stripped.jpg">

Next I used a cigarette lighter to burn off 5mm or so of insulation from the
motor wires, tinned the wires with some solder, and soldered them to the motor PTHs
on the SuperFly (paying careful attention to the polarity!), and used 3M VHB
double-sided tape to mount the SuperFly on the platform. (For my build I
actually needed additional 3D-printed shim to do this.)  

<img src="images/syma_mounted.jpg">

Finally &ndash; <b>with the propellers still off</b> &ndash; I connected the Syma's 3.7V battery to the 
SuperFly battery connector, re-connected the FTDI adapter jumpers (omitting the grounded SDA jumper), launched
Hackflight GCS, and clicked on the

<hr>

<b>Next</b>: [PID Tuning and Maiden Flight](https://github.com/simondlevy/Hackflight/wiki/S.06-PID-Tuning)
