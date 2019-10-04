The Huzzah32 can be powered directly from a one-cell 3.7V lipo battery; however, for higher-voltage (multi-cell) batteries you'll
want a power regulator.  Here you have three options:

1. Power Distribution Board (PDB) with onboard Battery Eliminator Circuit (BEC)

2. PDB without onboard BEC

3. 4-in-1 Electronic Speed Controller (ESC) with onboard BEC.  Although usually the most expensive option, this
solution means you don't have to buy a separate ESC for each motor, as you do with the first two options.

Because the
[Altair Aerial Blackhawk](https://altairaerial.com/products/altair-aerial-blackhawk) I was
using for this project came with its own ESCs, I had to choose between options 1 and 2.  Thankfully, I found
[this](https://www.getfpv.com/electronics/power-distribution-boards-pdb/lumenier-4power-mini-pdb.html) inexpensive PDB,
which has a place to mount a voltage regulator.  In the image below I show the PDB with the
[regulator](https://www.pololu.com/product/2843) soldered on.  

The remainder of this tutorial will show the Huzzah32 with the PDB from the image above, but will still be 
applicable if you've taken one of the other two approaches.

<hr>

<b>Next</b>: [Mounting and wiring the controller](https://github.com/simondlevy/Hackflight/wiki/H.03-Mounting-and-Wiring)
