If you've successfully flashed the Hackflight firmware onto your SuperFly, the SuperFly will be serving up
a WiFi network that you can connect to as you would with the WiFi network in your home, office, coffee shop, etc.
By default the network does not require a password, so if you are concerned about security, un-comment the
<tt>/*, "Password" */</tt> code in the 
[sketch](https://github.com/simondlevy/Hackflight/blob/master/examples/SuperFly/SuperFly.ino#L42) and
replace <tt>"Password"</tt> with a password of your choice. Now would be a good time to check, using the
WiFi settings on your computer (or cellphone or tablet) to make sure that you can see the <b>SuperFly</b> 
wireless network.

Once you're sure the network is available, you'll need a way to use it to send commands to your SuperFly.
I found that the easiest way to do this was to write a little
[Python program](https://github.com/simondlevy/Hackflight/blob/master/extras/superfly/superfly.py)
(included in the Hackflight repository that you cloned earlier), which reads commands from a game controller
and sends them to the SuperFly. Before
you can run this program, you'll need to take the following additional steps:

1. [Install pygame](https://www.pygame.org/wiki/GettingStarted) on your computer

2. Clone the [PySticks](https://github.com/simondlevy/PySticks) repository

3. From a command (terminal) window, change to the <b>PySticks</b> directory
   and run the command <tt>python3 setup.py install</tt> (Windows) or <tt>sudo
   python3 setup.py install</tt> (Linux).

4. After plugging in your controller, run the <b>tester.py</b> script in the
   <b>PySticks</b> directory, to make sure that your controller is working
   correctly with PySticks.

5. Install
   [MSPPG](https://github.com/simondlevy/Hackflight/tree/master/extras/parser),
   a parser generator for the Multiwii Serial Protocol (MSP) messages used by
   the Hackflight firmware and the superfly.py script. 

Finally run the <b>superfly.py</b> script.  You should see a scrolling output with the current stick
demands, ranging betwee -1 and +1.

Now you're ready to connect to the SuperFly and do the first pre-flight check. 

<p>

<b>Next</b>: [Pre-flight check with GCS](https://github.com/simondlevy/Hackflight/wiki/S.04-GCS-Preflight-Check)
