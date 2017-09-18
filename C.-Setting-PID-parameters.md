<img src="images/pids.png" width=500>

<p>

To make it easier to adapt the firmware to different vehicles, we've place the PID parameter declarations in a
C++ [Model](https://github.com/simondlevy/Hackflight/blob/master/include/model.hpp) class, which you can 
subclass to set the actual values for a model (airframe) like the 
[3D Fly](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/3dfly.hpp#L31-L46).
As with the receiver-selection code, we import this file at the top of
[hackflight.ino](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/hackflight.ino#L27-L30),
making it easy to maintain a separate PID file for each vehicle.
We've found [this video](https://www.youtube.com/watch?v=30Au6sEv6-o) helpful for understanding the basics of PID tuning.

As as alternative or addition to using the trim tabs on our transmitters, we find it useful to be able to trim-out the vehicle 
with another set of parameters, which you can also [set](https://github.com/simondlevy/Hackflight/blob/master/include/model.hpp#L41-L42)
to override their default of zero.

<hr>

<b>Next</b>: [Flashing the firmware](https://github.com/simondlevy/Hackflight/wiki/D.-Flashing-the-firmware)
