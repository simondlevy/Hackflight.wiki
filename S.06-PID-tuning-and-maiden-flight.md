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

If you've made it this far, you're ready for your first fight with the SuperFly.  Attach the propellers
(making sure they're [pitched](https://images-na.ssl-images-amazon.com/images/I/61yasO5d0OL._SL1492_.jpg)
in the correction direction)

<hr>

