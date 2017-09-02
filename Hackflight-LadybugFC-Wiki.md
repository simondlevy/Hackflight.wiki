
Welcome to the Hackflight wiki! Although the Hackflight firmware is hardware-independent, our focus has shifted to the Arduino-compatible, STM32L4-based [Ladybug](http://diydrones.com/profiles/blogs/flight-of-the-ladybug) flight controller.  So getting up and flying with this controller will be the focus here.  Steps that are optional but highly recommended are indicated with an asterisk (*).

## Arduino setup

If you haven't already installed the latest version of the [Arduino IDE](https://www.arduino.cc/en/Main/Software), you should do that now.  Please consider donating to the Arduino Foundation as part of the download.

Once you've installed the Arduino IDE, you'll need to install the [arduino-STM32L4](https://github.com/GrumpyOldPizza/arduino-STM32L4) support library from Thomas "GrumpyOldPizza" Roell, following the instructions in his README.  This will put a bunch of new files in your <b>Arduino15</b> folder (on my Windows 10 computer it's in <b>C:\Users\<USERNAME>\AppData\Local\Arduino15</b>, and on my Linux computer its in <b>~/.arduino15</b>).  

Drilling down from that folder, you'll see <b>packages/grumpyoldpizza/hardware/stm32l4/\<VERSION\></b>, containing <b>cores</b>, <b>drivers</b>, <b>libraries</b>, etc. (At the time we're writing this, \<VERSION\> is 0.0.26). For the final stage in this Arduino setup step, you're going to replace the contents of this folder with a special version of the arduino-STM32L4 support library that Thomas wrote to support the Ladybug Flight Controller.  Clone that replacement version from [this repository](https://github.com/simondlevy/arduino-STM32L4) and copy/paste the entire contents into the \<VERSION\> folder.  

## EM7180 SENtral Sensor Hub setup

The EM7180 SENtral Sensor Hub onboard your LadybugFC has already been flashed with its own firmware for fusing the the accelerometer, gyrometer, and magnetometer into a set of [quaternion](http://www.chrobotics.com/library/understanding-quaternions) readings from which the vehicle's orientation (roll, pitch, yaw) will be [computed](https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/ladybug.hpp#L169-L184). To get the EM7180 to talk to your LadybugFC (or other Arduino-compatible board), we've provided a [library](https://github.com/simondlevy/EM7180) that you can clone into your Arduino libraries folder (typically, <b>Documents/Arduino/libraries</b>).  As usual with Arduino, you'll need to close and re-open the Arduino IDE to access the new library.  Under <b>File/Examples</b>, you should see a new menu <b>EM1780</b>.  

In the Arduino IDE, use <b>Tools/Board</b> to select <b>Ladybug-LK432KC</b>, and <b>Tools/Port</b> to choose the serial port on which you've connected the LadybugFC. Then flash the sketch in <b>File/Examples/EM7180/GetInfo</b> onto your LadybugFC.  In the Serial Monitor (<b>Tools/Serial Monitor</b>) you should see a report showing you status of the EM7180. The report will repeat every second, so you can view it at any time after flashing the GetInfo sketch.

## EM7180 SENtral Sensor Hub calibration *

Now would be a good time to calibrate the EM7180 onboard your LadybugFC, as described in this  [tutorial](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/F.--Magnetometer-and-Accelerometer-Calibration).  Although the LadybugFC will fly your vehicle pretty well without calibration, you'll want to calibrate it to get the full [advantage](https://github.com/kriswiner/EM7180_SENtral_sensor_hub/wiki/H.-Typical-Results-Using-the-SENtral) of accuracy provided by this remarkable little gizmo.  Using the Arduino IDE, flash the sketch in <b>File/Examples/EM7180/WarmStartAccCal</b> onto your LadybugFC.  Follow the directions in the tutorial to complete the calibration.