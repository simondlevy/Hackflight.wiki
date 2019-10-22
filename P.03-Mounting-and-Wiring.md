To attach the TinyPICO using the standard 30.5mm mounting holes in the PDB, you can use this 
[3D-printable mount](https://www.thingiverse.com/thing:3926131).  Two layers of 
[VHB tape](https://www.amazon.com/gp/product/B00XIMFZVQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1),
trimmed to the width of the central piece on the mount, will keep the board in place and provide some
vibration damping:

<img src="images/TinyPICO_mount.jpg">

<i>It is worth emphasizing at this point that <b>all this should be done with the propellers removed 
from the vehicle</b>.  Until you've tested the vehicle (as described in the next page) and are ready for 
the maiden flight, working with the propellers on &ndash; whether or not the
battery is plugged in &ndash; is a habit that will eventually lead to
injury!</i>

The image below shows the TinyPICO controller mounted on the vehicle (using
standard M3 nylon spacers and nuts), along with color-coded labels for the
wiring, using standard female jumper wires
[these](https://www.adafruit.com/product/266), soldered to the PDB and the
signal lines from the ESCs.  The receiver (RX) I used for this project was a
[Lemon RX DSMX Satellite
Receiver](https://www.amazon.com/Lemon-RX-DSMX-Satellite-Receiver/dp/B00SUM3H6O),
but Hackflight will also work with an SBUS receiver, and the wiring will be
the same (see [this
page](https://github.com/simondlevy/Hackflight/wiki/L.02-Choosing-a-receiver)
for details).  The ESP32 supports using any pair of GPIO pins as a UART (serial
i/o); here, I've arbitrarily chosen pin 32 for the serial signal from the receiver.
Note that the regulated 5V output from the PDB is conneected to the 5V pin on the TinyPICO, 
and not to the TinyPICO's battery input, as the latter contains a charging circuit that should be
connected only to a single-cell (3.7) lipo battery.  

<img src="images/TinyPICO_wiring.png">

<hr>

<b>Next</b>: [Preflight Check with GCS](https://github.com/simondlevy/Hackflight/wiki/B.04-Preflight-Check-with-GCS)
