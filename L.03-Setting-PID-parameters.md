<img src="images/pids.png" width=500>

To make it easier to adapt the firmware to different vehicles, we've place the
PID parameter declarations in a C++
[Stabilizer](https://github.com/simondlevy/Hackflight/blob/master/src/stabilizer.hpp)
class, which you can subclass to 
[set](https://github.com/simondlevy/Hackflight/blob/master/examples/LadybugDSMX/LadybugDSMX.ino#L35-L41)
the actual values for a model (airframe)
like the [3D Fly](https://www.thingiverse.com/thing:2519301).  We've found
[this video](https://www.youtube.com/watch?v=30Au6sEv6-o) helpful for
understanding the basics of PID tuning.

As as alternative or addition to using the trim tabs on our transmitters, we
find it useful to be able to trim-out the vehicle with a set of
parameters passed to the constructor for the 
[Receiver](https://github.com/simondlevy/Hackflight/blob/master/src/receiver.hpp)
class, which you can also
[set](https://github.com/simondlevy/Hackflight/blob/master/examples/LadybugDSMX/LadybugDSMX.ino.hpp#L28-L31)
to override their default of zero.

<hr>

<b>Next</b>: [Flashing the firmware](https://github.com/simondlevy/Hackflight/wiki/L.04-Flashing-the-firmware)
