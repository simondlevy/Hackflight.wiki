
Welcome to the Hackflight wiki! Although the Hackflight firmware is platform-independent, our focus has shifted to the Arduino-compatible, STM32L4-based [Ladybug](http://diydrones.com/profiles/blogs/flight-of-the-ladybug) flight controller.  So getting up and flying with this controller will be the focus here.

## Getting Started

In addition to the firmware in the <b>include</b> directory of this repository, you'll need a couple of Arduino libraries.  As usual, these should go into your Arduino libraries folder; typically, <b>Documents/Arduino/libraries</b>.

First, clone our [library](https://github.com/simondlevy/EM7180) library for the EM7180 SENtral Sensor Fusion Solution chip that's onboard the Ladybug.  This EM7180 on your Ladybug has already been flashed with its own firmware for fusing the the accelerometer, gyrometer, and magnetometer into a set of [quaternion](http://www.chrobotics.com/library/understanding-quaternions) readings from which the vehicle's orientation (roll, pitch, yaw) will be [computed](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/ladybug.hpp#L169-L184) by the Ladybug firmware. 
