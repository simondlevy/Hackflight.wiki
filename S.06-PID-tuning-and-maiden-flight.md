As this
[sketch](https://github.com/simondlevy/Hackflight/blob/master/examples/SuperFly/SuperFly.ino#L46-L61)
shows, it's simple to set the Rate PID and Level PID parameters for your a
model (airframe) like the Syma X5C.  We've found [this
video](https://www.youtube.com/watch?v=30Au6sEv6-o) helpful for understanding
the basics of PID tuning.

Since your game controller may not provide trim tabs, you may also found it
useful to be able to trim-out the vehicle with a set of parameters passed to
the constructor for the
[Receiver](https://github.com/simondlevy/Hackflight/blob/master/src/receiver.hpp)
class, which you can also set to override their default of zero.

If you've made it this far, you're ready for your first fight with the
SuperFly.  Here's a little [video](https://www.youtube.com/watch?v=yZVsUrIpN7k)
of me flying the Syma X5C + SuperFly with the <b>superfly.py</b> script in the
correction transmitter, connected to my laptop via a mini USB cable.
direction) on my laptop.  Because I prefer the feel of a traditional R/C
transmitter to a game controller, I'm using a Taranis X9D transmitter,
connected to my laptop via a mini USB cable &ndash; one of several 
kinds of wired controllers 
[recognized](https://github.com/simondlevy/PySticks/blob/master/pysticks/__init__.py#L132-L147) 
by the PyStick library used by <b>superfly.py</b>.

<hr>

