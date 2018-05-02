<img src="images/receivers.png" width=500>

Through the virtual methods in its
[Receiver](https://github.com/simondlevy/Hackflight/blob/master/src/receiver.hpp#L50-L56)
class, Hackflight allows you to use different kinds of R/C
receivers (and potentially other kinds of wireless controllers).  Currently, we
are supporting the protocols used in three popular micro-copter receivers, for
which you should now clone the appropriate repository into your Arduino
libraries folder:

1. DSMX serial receiver protocol used in the [Lemon RX DSMX Satellite
Receiver](https://www.amazon.com/gp/product/B00SUM3H6O/ref=oh_aui_search_detailpage?ie=UTF8&psc=1):
use [SpektrumDSM](https://github.com/simondlevy/SpektrumDSM)

2. SBUS serial receiver protocol used in the 
[FrSky XM SBUS Micro Receiver](https://www.getfpv.com/frsky-xm-receiver.html?gclid=CjwKCAjwj8bPBRBiEiwASlFLFfyMip17lmdiJT4BskYb8G7f4PpzJ2PTm1pnQ4K3G6fUhPdPV75TuxoCtq4QAvD_BwE):
use [SBUS](https://github.com/simondlevy/SBUS)

3. CPPM protocol used in the FrSky-compatible [MicroFrX
receiver](https://www.getfpv.com/microfrx-receiver-8-ch-ppm-receiver-for-frsky-accst.html):
use [BreezyCPPM](https://github.com/simondlevy/BreezyCPPM).  <b>NOTE: Because of the decreasing
popularity of the CPPM protocol, we have not had time to maintain and test Hackflight with this kind of 
receiver.</b>

Later in this wiki we will show you how to wire up one of these receivers to your LadybugFC.  
The point of cloning the repository now is to enable you to flash the Hackflight firmware in the next step.

## What about PWM receivers?

Although we have an Arduino [library](https://github.com/simondlevy/RXInterrupt)
for working with PWM (one-wire-per-channel) receivers like the FrSky
[VD5M](https://hobbyking.com/en_us/frsky-vd5m-2-4ghz-5ch-micro-receiver-telemetry-capable.html),
we do not recommend using this kind of a receiver with the LadybugFC. We designed
the LadybugFC with a dedicated connector for single-wire receivers like the ones depicted above.
This design keeps the wiring clean, reduces weight, and saves the other pins for use with sensors.

<hr>

<b>Next</b>: [Setting PID parameters](https://github.com/simondlevy/Hackflight/wiki/L.03-Setting-PID-parameters)
