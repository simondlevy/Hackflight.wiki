Welcome to the Hackflight wiki! Although the Hackflight firmware is hardware-independent, our focus has shifted to the Arduino-compatible, STM32L4-based [Ladybug](http://diydrones.com/profiles/blogs/flight-of-the-ladybug) Flight Controller.  So getting up and flying with this controller will be the focus here.  Steps that are optional but highly recommended are indicated with an asterisk (*).

## Arduino setup

If you haven't already installed the latest version of the [Arduino IDE](https://www.arduino.cc/en/Main/Software), you should do that now.  Please consider donating to the Arduino Foundation as part of the download.

Once you've installed the Arduino IDE, you'll need to install the [arduino-STM32L4](https://github.com/GrumpyOldPizza/arduino-STM32L4) support library from Thomas "GrumpyOldPizza" Roell, following the instructions in his README.  This will put a bunch of new files in your <b>Arduino15</b> folder (on my Windows 10 computer it's in <b>C:\Users\<USERNAME>\AppData\Local\Arduino15</b>, and on my Linux computer its in <b>~/.arduino15</b>).  

Drilling down from that folder, you'll see 

  <b>packages/grumpyoldpizza/hardware/stm32l4/\<VERSION\></b>

containing <b>cores</b>, <b>drivers</b>, <b>libraries</b>, etc. (At the time we're writing this, \<VERSION\> is 0.0.26). For the final stage in this Arduino setup step, you're going to replace the contents of this folder with a special version of the arduino-STM32L4 support library that Thomas wrote to support the Ladybug Flight Controller.  Clone that replacement version from [this repository](https://github.com/simondlevy/arduino-STM32L4) and copy/paste the entire contents into the \<VERSION\> folder.  

