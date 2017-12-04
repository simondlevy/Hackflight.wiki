As we described [earlier](https://github.com/simondlevy/Hackflight/wiki/B.-Choosing-a-receiver), 
the LadybugFC has a dedicated set of pins for connecting to a DSMX, SBUS, or CPPM receiver:

<img src="images/rxpins.png">

<p>

Now we will show how to connect your receiver to the LadybugFC and test the connection before
your first flight.

## DSMX

For a DSMX receiver like the [Lemon RX DSMX Satellite
Receiver](https://www.amazon.com/gp/product/B00SUM3H6O/ref=oh_aui_search_detailpage?ie=UTF8&psc=1),
you will first need to bind the satellite receiver to your transmitter.  Here you have three choices:

* Use a five-volt Arduino (Uno, Mega) and the 
[BindSpektrum](https://github.com/simondlevy/SpektrumDSM/tree/master/examples/BindSpektrum) 
sketch from the examples in our SpektrumDSM library.
* Use the main receiver, as shown in [this video](https://www.youtube.com/watch?v=28o6O9QUiAI).
* Use Cleanflight with an ordinary flight controller, as shown in 
[this video](https://www.youtube.com/watch?v=JPOvgha9b4w).

Once you've bound your DSMX receiver to your transmitter, you can wire the receiver to the LadybugRC. 
Although you could use the cable that comes with the receiver, we prefer 
[these](https://micro-motor-warehouse.com/collections/flight-controllers/products/alien-receiver-cable)
awesome little cables, whose color coding helps you avoiding connecting the cable to the wrong pins.

Snip off the plastic connector on one end of the cable (it doesn't matter which end), and pinch off
3-4mm of insulation from the ends of the wires.  Twist the strands on each wire as tight as you can, and
[tin](https://www.thespruce.com/tinning-stranded-electrical-wires-1152893) each one carefully, making sure
not to add so much solder that the wire won't pass through the hole:

<img src="images/rxwires.png"> 

<p>

Now you can pass the wires through the holes in the board top-to-bottom, turn the board over, and solder
them to the pads.  You can use the tip of a needle-nose pliers to keep the board in place while you
solder:

<img src="images/rxsoldering.png"> 

## CPPM

Many modern CPPM receivers have a bind button you can hold down during power-up.  The FrSky Micro RX has a pair
of pads on which you deliberately solder a bridge to put the receiver in bind mode:

<img src="images/frskybind.png"> 

<p>

Taking the wires that came with the receiver, strip off a little insulation at the end by pinching, tin the
exposed braid, and solder the tinned ends to the receiver:

<img src="images/frskywires.png"> 

<p>

Then you can strip, tin, and solder the other end of the wires to the receiver as in the image for the
DSMX receiver [above](https://raw.githubusercontent.com/wiki/simondlevy/Hackflight/images/rxsoldering.png).

To bind the receiver to your Taranis transmitter, plug the LadybugFC into a powered USB cable,
turn on the the Taranis, and follow the bind procedure shown in this 
[video](https://www.youtube.com/watch?v=IsVKLb29Xo8#t=01m36s).  (The receiver in the video is different,
but the process is identical).  After binding, desolder the bridge on the receiver 
(a 
[solder sucker](https://www.amazon.com/gp/product/B003FHYL7I/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
is your safest bet).

## SBUS

Wiring the FrSky XM SBUS micro receiver to the LadybugFC is straightforward: take a short length of wire for
power, ground, and signal, pinch off the insulation at both ends, tin the ends, pass them through the holes
in the LadybugFC and receiver, solder the connection firmly, and clip off any protruding soldered wire.
As the picture below (taken from a completed build) shows, the only possible &ldquo;gotcha&rdquo; is that the order
of the wires on the LadybugFC is <b>power</b>, <b>signal</b>, <b>ground</b>, whereas the order on the FrSky XM is 
<b>signal</b>, <b>power</b>, <b>ground</b>.  So you'll have to cross a pair of wires over each other to make the
right connections.

<img src="images/sbuswires.png" width=500> 

To bind the receiver to your Taranis transmitter, plug the LadybugFC into a powered USB cable,
turn on the the Taranis, and follow the bind procedure shown in this 
[video](https://www.youtube.com/watch?v=ZOBwwNpjNrY).  Although the power
specification for this receiver is 3.5 - 10V, we've found that the 3.3V
provided by the LadybugFC provides a clean signal (no dropped frames) with good
range.

## Testing with Hackflight GCS

<img src="images/gcs-imu.png">

<p>

Now that you've got your receiver set up, it would be nice to test the signals
coming into it from your transmitter.  Although Hackflight was designed to be
programmable entirely with Arduino, it is useful to get some visual feedback on
signals like this, as well as IMU orientation.  Consistent with our minimalist
approach, we've provided a simple "Ground Control Station"
(GCS) to support this.  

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

Click the <b>Receiver</b> button.  You should see something like this:

<img src="images/gcs-rx.png"> 

<p>

Moving the sticks and auxiliary switch on your transmitter should cause the corresponding channel-bars to move in the GCS.
If the wrong bars are moving in the GCS, or you're not getting the full range of motion,
you'll need to configure the mixer and/or servo setup on your transmitter.  For Spektrum transmitters
we found [this video](https://www.youtube.com/watch?v=UAgq0ts0NWg) helpful.  For Taranis, we're using the latest Open-TX [firmware](http://downloads.open-tx.org/2.2/sdcard/), which defaults to the TAER (Throttle-Aileron-Elevator-Rudder) channel setup.  By clicking the <b>Menu</b> and then clicking the <b>Page</b> button five times, we can add a switch to the mix (we use SC, because it's convenient for right-handed access), yielding the following mix:

* CH1 100 Thr
* CH2 100 Ael
* CH3 100 Ele
* CH4 100 Rud
* CH5 100 SC

If you don't want to use the GCS, you can flash one of the example sketches from the receiver library
you downloaded [earlier](https://github.com/simondlevy/Hackflight/wiki/B:-Choosing-a-receiver): either
<b>File/Examples/SpektrumDSM/ReadSpektrum</b> or <b>File/Examples/BreezyCPPM/RXTest</b>.  Then launch
the serial monitor and move the transmitter sticks to see the channel values coming into your LadybugFC.  Don't 
forget to go back and flash the Hackflight sketch again once you're done!

<hr>

<b>Next</b>: [Power connection](https://github.com/simondlevy/Hackflight/wiki/G.-Power-connection)
