Like most microcontroller development boards, the Butterfly needs a regulated (steady) power source; attempting
to power it directly from a battery can destroy the board (too much power) or cause &ldquo;brownouts&rdquo;
(too little power).  To provide regulated power you have three basic options:

1. Power Distribution Board (PDB) with onboard Battery Eliminator Circuit (BEC)

2. PDB without onboard BEC

3. 4-in-1 Electronic Speed Controller (ESC) with onboard BEC.  Although usually the most expensive option, this
solution means you don't have to buy a separate ESC for each motor, as you do with the first two options.

Because the
[Altair Aerial Blackhawk](https://altairaerial.com/products/altair-aerial-blackhawk) I was
using for this project came with its own ESCs, I had to choose between options 1 and 2.  Thankfully, I found
[this](https://www.getfpv.com/electronics/power-distribution-boards-pdb/lumenier-4power-mini-pdb.html) inexpensive PDB,
which has a place to mount a voltage regulator.  In the image below I show the PDB with the
[regulator](https://www.pololu.com/product/2843) soldered on.  Powering the PDB from the 
BATTERY terminal with a 2S (7.4V) or 3S (11.1V) battery will produce a steady 5 Volts on AUX2.

<img src="images/butterfly_pdb.jpg">

<br><br>
Here is an image of the PDB mounted in the Blackhawk, after removing the original flight controller
that came with the vehicle (for details, see this [blog post](https://diydrones.com/profiles/blogs/hackhawk-hacking-the-altair-aerial-blackhawk-with-your-own-flight?xg_source=activity).)

<img src="images/butterfly_pdb_mounted.jpg">

The remainder of this tutorial will show the Butterfly with the PDB from the image above, but will still be 
applicable if you've taken one of the other two approaches.

<hr>

<b>Next</b>: [Mounting the controller and testing with GCS](https://github.com/simondlevy/Hackflight/wiki/B.03-Mounting-and-Testing.md)
