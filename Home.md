Welcome to the Hackflight wiki! Although the Hackflight firmware is
hardware-independent, our focus has shifted to the Arduino-compatible,
STM32L4-based
[Ladybug Flight Controller](http://diydrones.com/profiles/blogs/flight-of-the-ladybug).
So getting up and flying with this controller will be the focus
here.  We suggest reading through the entire wiki first.  This will allow you
to see what kinds of skills are required (soldering, Arduino) and what kinds of
additional hardware you may need.  Steps that are optional but highly
recommended are indicated with an asterisk.

## Arduino setup

<img src="images/screenshot.png" width=500>

<p>

If you haven't already installed the latest version of the [Arduino
IDE](https://www.arduino.cc/en/Main/Software), you should do that now.  If you're running Windows 10, you should choose <b>Windows zip file for non admin install</b> (instead of the top-listed Windows installer, which will send you to the Windows app store).  Using the zip-file version will allow you to get the support for 32-bit Arduino boards that you're going to need to talk to the LadybugFC. Whichever OS you're running, please consider donating to the Arduino Project as part of the download!

Once you've downloaded and unzipped the zipfile, you'll see a folder named <b>arduino-<i>VERSION</i></b> (at the time we're writing this, <i>VERSION</i> is 1-8.4). Put this folder some place sensible (ours is directly under our C: drive).  Windows users can then open the folder and double-click <b>arduino.exe</b> to launch the Arduino IDE.  Linux users can follow [these instructions](https://www.arduino.cc/en/Guide/Linux), and Mac OS X users can follow [these](https://www.arduino.cc/en/Guide/MacOSX).

To get 32-bit Arduino support, go to <b>Tools/Board/Boards Manager ...</b> (top of the <b>Boards</b> menu), and select the box for <b>Arduino SAM Boards (32-bits ARM Cortex M3)</b>, and click the Install button.  Although the Ladybug is a ARM Cortex M4 board, this step will install the gnu-arm compiler that will work with Ladybug and other ARM Cortex boards.

Next you're going to add some OS-specific support allowing your computer to talk to the LadybugFC:

##### Linux

 1. Go to ~/.arduino15/packages/grumpyoldpizza/hardware/stm32l4/```<VERSION>```/drivers/linux/
 2. sudo cp *.rules /etc/udev/rules.d
 3. reboot

#####  Windows

###### STM32 BOOTLOADER driver setup for Tlera Corp boards

 1. Download [Zadig](http://zadig.akeo.ie)
 2. Plugin STM32L4 board and toggle the RESET button while holding down the BOOT button
 3. Let Windows finish searching for drivers
 4. Start ```Zadig```
 5. Select ```Options -> List All Devices```
 6. Select ```STM32 BOOTLOADER``` from the device dropdown
 7. Select ```WinUSB (v6.1.7600.16385)``` as new driver
 8. Click ```Replace Driver```

###### USB Serial driver setup for Tlera Corp boards (Window XP / Windows 7 only)

 1. Go to ~/AppData/Local/Arduino15/packages/grumpypoldpizza/hardware/stm32l4/```<VERSION>```/drivers/windows
 2. Right-click on ```dpinst_x86.exe``` (32 bit Windows) or ```dpinst_amd64.exe``` (64 bit Windows) and select ```Run as administrator```
 3. Click on ```Install this driver software anyway``` at the ```Windows Security``` popup as the driver is unsigned


Once you've installed the Arduino IDE, clone [this repository](https://github.com/simondlevy/grumpyoldpizza)
into your <b>Arduino/hardware</b> folder. (Typically, your <b>Arduino</b> folder is in your <b>Documents</b>
folder on Windows and OS X, and in your home folder on Linux.  Keeping your hardware support and libraries in this folder, instead of in arduino-<i>VERSION</i>, will ensure that they persist after you download subsequent versions of the Arduino IDE.) Launch the
Arduino IDE and under <b>Tools/Boards</b> you should see several new boards
toward the bottom of the menu, including <b>Ladybug-L432KC</b>.

## Blinky

<img src="images/blinky.png" width=500>

<p>

Of course, no Arduino setup can be complete until you test your board with the beloved
Blink sketch! Having launched the Arduino IDE, under <b>Tools/Board</b> choose 
<b>Ladybug-L432KC</b>, and under <b>Tools/Port</b> select the serial port on which your
LadybugFC is connected.  Under <b>File/Examples/01. Basics</b> chose <b>Blink</b>.  Save
a copy of this sketch in a temporary location (like your Desktop), and modify line 13 so
that it reads

```int led = A1;```

Flash the Blink sketch, and the little Blue LED on the LadybugFC should start blinking on and
off.  If you can't flash the sketch (countdown <i>10 9 .. 1 FAIL</i>), disconnect the LadybugFC,
reconnect it while holding down the Boot button (labeled <b>BTN</b>), and try again.
