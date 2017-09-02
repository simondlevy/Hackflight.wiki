
Welcome to the Hackflight wiki! Although the Hackflight firmware is platform-independent, our focus has shifted to the Arduino-compatible, STM32L4-based [Ladybug](http://diydrones.com/profiles/blogs/flight-of-the-ladybug) flight controller.  So getting up and flying with this controller will be the focus here.

## Arduino setup

If you haven't already installed the latest version of the [Arduino IDE](https://www.arduino.cc/en/Main/Software), you should do that now.  Please consider donating to the Arduino Foundation as part of the download.

Once you've installed the Arduino IDE, you'll need to install the [arduino-STM32L4](https://github.com/GrumpyOldPizza/arduino-STM32L4) support library from Thomas "GrumpyOldPizza" Roell, following the instructions in his README.  This will put a bunch of new files in your <b>Arduino15</b> folder (on my Windows 10 computer it's in <b>C:\Users\<USERNAME>\AppData\Local\Arduino15</b>, and on my Linux computer its in <b>~/.arduino15</b>).  Drilling down from that folder, you'll see <b>packages/grumpyoldpizza/hardware/stm32l4/0.0.26<b>. 

## Arduino libraries

In addition to the firmware in the <b>include</b> directory of this repository, you'll need a couple of Arduino libraries.  As usual, these be cloned into your Arduino libraries folder; typically, <b>Documents/Arduino/libraries</b>.

First, clone our [library](https://github.com/simondlevy/EM7180) for the EM7180 SENtral Sensor Fusion Solution chip that's onboard the Ladybug.  This EM7180 on your Ladybug has already been flashed with its own firmware for fusing the the accelerometer, gyrometer, and magnetometer into a set of [quaternion](http://www.chrobotics.com/library/understanding-quaternions) readings from which the vehicle's orientation (roll, pitch, yaw) will be [computed](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/ladybug.hpp#L169-L184) by the Ladybug firmware. 
