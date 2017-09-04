Welcome to the Hackflight wiki! Although the Hackflight firmware is
hardware-independent, our focus has shifted to the Arduino-compatible,
STM32L4-based
[Ladybug](http://diydrones.com/profiles/blogs/flight-of-the-ladybug) Flight
Controller.  So getting up and flying with this controller will be the focus
here.  We suggest reading through the entire wiki before proceeding further.
This will allow you to see what kinds of skills are required (soldering, Arduino)
and what kinds of additional hardware you will need.  Steps that are optional
but highly recommended are indicated with an asterisk (*).

## Arduino setup

<img src="images/screenshot.png" width=500>

<p>

If you haven't already installed the latest version of the [Arduino
IDE](https://www.arduino.cc/en/Main/Software), you should do that now.  Please
consider donating to the Arduino Foundation as part of the download!

Once you've installed the Arduino IDE, you'll need to install the
[arduino-STM32L4](https://github.com/GrumpyOldPizza/arduino-STM32L4) support
library from Thomas "GrumpyOldPizza" Roell, following the instructions in his
README.  This will put a bunch of new files in your <b>Arduino15</b> folder (on
my Windows 10 computer it's in
<b>C:\Users\<USERNAME>\AppData\Local\Arduino15</b>, and on my Linux computer
its in <b>~/.arduino15</b>).  

Drilling down from that folder, you'll see 

  <b>packages/grumpyoldpizza/hardware/stm32l4/\<VERSION\></b>

containing <b>cores</b>, <b>drivers</b>, <b>libraries</b>, etc. (At the time we're writing this, \<VERSION\> is 0.0.26). For the final stage in this Arduino setup step, you're going to replace the contents of this folder with a special version of the arduino-STM32L4 support library that Thomas wrote to support the Ladybug Flight Controller.  Clone that replacement version from [this repository](https://github.com/simondlevy/arduino-STM32L4) and copy/paste the entire contents into the \<VERSION\> folder.  

## Blinky

<img src="images/blinky.png" width=500>

<p>

Of course, no Arduino setup can be complete until you test your board with the beloved
Blink sketch! Launch the Arduino IDE, under <b>Tools/Board</b> choose 
<b>Ladybug-L432KC</b>, and under <b>Tools/Port</b> select the serial port on which your
LadybugFC is connected.  Under <b>File/Examples/01. Basics</b> chose <b>Blink</b>.  Save
a copy of this sketch in a temporary location (like your Desktop), and modify line 13 so
that it reads

```int led = A1;```

Flash the Blink sketch, and the little Blue LED on the LadybugFC should start blinking on and
off.  If you can't flash the sketch (countdown <i>10 9 .. 1 FAIL</i>), disconnect the LadybugFC,
reconnect it while holding down the Boot button (labeled <b>BTN</b>), and try again.
