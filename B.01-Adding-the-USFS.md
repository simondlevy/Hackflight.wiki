In addition to the Butterfly and Ultimate Sensor Fusion Solution (USFS) boards, you
will need a set of breakout pin headers to connect the two boards.  I found
these 
[extra-long headers](https://www.amazon.com/Gikfun-2-54mm-Single-Breakaway-Arduino/dp/B00U8OCENY)
well-suited to the task, because they will protrude enough to allow you to
attach jumper wires on top of the &ldquo;sandwich&rdquo; made by the two
boards.  

After breaking off two rows of 14 pins each, I pushed the yellow plastic brackets
down a bit to further lengthen the pins on one side of each row. Then I inserted the headers
long-side-down in a prototyping board (breadboard), and mounted the Butterfly on the headers
as shown here, making it easy to solder the headers onto the board:

<img src="images/butterfly_soldering2.jpg">

<br><br>

Once you've soldered the headers onto the Butterfy, you can turn it over and solder the USFS on top, 
as shown below.  <b>Be careful to note the position and orientation of the USFS with respect to the Butterfly: the
SDA pin of the USFS should be correspond to location D7 on the Butterfly</b>. 
Note that I've also soldered headers onto the remaining pins on the board, after
pushing down the yellow brackets to even them up with the other headers:

<img src="images/butterfly_fc.jpg">

<hr>

<b>Next</b>: [Testing the USFS](https://github.com/simondlevy/Hackflight/wiki/B.02-Testing-the-USFS)
