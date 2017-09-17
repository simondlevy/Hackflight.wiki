To make it easier to adapt the firmware to different vehicles, we've place the PID parameters in their
own [file](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/3dfly.hpp).
These values should be fine for a variety of micro-scale vehicles like the 3D
Fly.  As with the receiver-selection code, we import this file at the top of
[hackflight.ino](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/hackflight.ino#L25-L26),
making it easy to maintain a separate PID file for each vehicle.
We've found [this video](https://www.youtube.com/watch?v=30Au6sEv6-o) helpful for understanding the basics of PID tuning.

As as alternative or addition to using the trim tabs on our transmitters, we also find it useful to be able to trim-out the vehicle 
with some parameters, which you can also [adjust](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/3dfly.hpp#L37-L41)
in this file. 

<hr>

<b>Next</b>: [Flashing the firmware](https://github.com/simondlevy/Hackflight/wiki/D.-Flashing-the-firmware)
