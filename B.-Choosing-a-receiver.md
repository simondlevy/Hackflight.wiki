<img src="images/receivers.png">

Through the virtual methods in its
[Receiver](https://github.com/simondlevy/Hackflight/blob/master/include/receiver.hpp#L64-L67)
class, Hackflight allows you to use different kinds of R/C
receivers (and potentially other kinds of wireless controllers).  Currently, we
are supporting the protocols used in two popular micro-copter receivers, for
which you should now clone the appropriate repository into your Arduino
libraries folder:

1. DSMX serial receiver protocol used in the [Lemon RX DSMX Satellite
Receiver](https://www.amazon.com/gp/product/B00SUM3H6O/ref=oh_aui_search_detailpage?ie=UTF8&psc=1):
use [SpektrumDSM](https://github.com/simondlevy/SpektrumDSM)

2. CPPM protocol used in the FrSky-compatible [MicroFrX
receiver](https://www.getfpv.com/microfrx-receiver-8-ch-ppm-receiver-for-frsky-accst.html):
use [BreezyCPPM](https://github.com/simondlevy/BreezyCPPM)

We are also looking into supporting the SBUS protocol used by another popular
[micro-receiver](http://www.getfpv.com/frsky-xm-receiver.html).

Later in this wiki we will show you how to wire up one of these receivers to your LadybugFC.  
The point of cloning the repository now is to enable you to flash the Hackflight firmware in the next step.
Before flashing the firmware, you should examine the 
[lines](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/hackflight.ino#L32-L38)
in the <b>hackflight.ino</b> main firmware sketch, to make sure that the
<b>#include</b> for the type of receiver that you are <i>not</i> using is commented out, and the
<b>#include</b> for the type of receiver that you <i>are</i> using is uncommented. Doing this will
cause the appropriate Arduino library to be included in your firmware.

## What about PWM receivers?

Although we have an Arduino [library](https://github.com/simondlevy/RXInterrupt)
for working with PWM (one-wire-per-channel) receivers like the FrSky
[VD5M](https://hobbyking.com/en_us/frsky-vd5m-2-4ghz-5ch-micro-receiver-telemetry-capable.html),
we do not recommend using this kind of a receiver with the LadybugFC. We designed
the LadybugFC with a dedicated connector for single-wire receivers like the Lemon RX and MicroFrX.
This design keeps the wiring clean, reduces weight, and saves the other pins for use with sensors.

<hr>

<b>Next</b>: [Setting PID parameters](https://github.com/simondlevy/Hackflight/wiki/C.-Setting-PID-parameters)
