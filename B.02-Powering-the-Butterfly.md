Like most microcontroller development boards, the Butterfly needs a regulated (steady) power source; attempting
to power it directly from a battery can destroy the board (too much power) or cause &ldquo;brownouts&rdquo;
(too little power).  Here you have three basic options:

1. Power Distribution Board (PDB) with onboard Battery Eliminator Circuit (BEC)

2. PDB without onboard BEC

3. 4-in-1 Electronic Speed Controller (ESC) with onboard BEC.  Although usually the most expensive option, this
solution means you don't have to buy a separate ESC for each motor, as you do with the first two options.

A popular approach to solving this problem is a Power Distribution Board (PDB) that either
has its own regulator, or &ndash; like the 
I used in this project &ndash; has a place to mount a voltage regulator.  In the image below I show the PDB with the
[regulator](https://www.pololu.com/product/2843) soldered on.  Powering the PDB from the 
BATTERY terminal with a 2S (7.4V) or 3S (11.1V) battery will produce a steady 5 Volts on AUX2.

<img src="images/butterfly_pdb.jpg">

<hr>

<b>Next</b>: [](https://github.com/simondlevy/Hackflight/wiki/B.03-)
