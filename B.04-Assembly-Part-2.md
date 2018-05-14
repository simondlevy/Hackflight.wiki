Here are the pieces  you will need for the next part of the assembly process.  (The PCB shown is an older
version that does not have the <i>Butterfly Flight Controller</i> logo stencilled on.)

<img src="images/all_boards_and_headers.jpg">

To get the pin headers to fit onto the Butterfly dev board, we found it necessary to sand down the plastic mount
at one end of each header 
strip.  ([2000 Grit wet-or-dry sandpaper](https://www.amazon.com/3M-32044-Imperial-Wetordry-Sheet/dp/B0002MSY90) 
worked well.) Then, inserting the end nearest the USB first, the headers snapped neatly onto the Butterfly.
The image below shows this, along with a small piece of double-sided 
[VHB tape](https://www.amazon.com/gp/product/B00XIMFZVQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
that we attached to secure the Butterfly to the PCB:

<img src="images/snapon-vhb.jpg">

<p>

Once you've soldered the MPU9250 to the Butterfly, you can use the VHB tape to affix the MPU9250/Butterfly 
sandwich to the PCB:

<img src="images/together.jpg">

All that remains to do is solder on the two-pin header for power, the four-pin
header for the motors, and either a three-pin header for SBUS receivers or a
[JST B3B-ZR connectors](https://www.digikey.com/product-detail/en/jst-sales-america-inc/B3B-ZR(LF)(SN)/455-1658-ND/926565)
if you prefer to use a DSMX receiver.  In the image below we've shown both receiver options.  Note the
orientation of the the B3B-ZR connector, whose polarity you don't want to get backwards.  The two 
little holes on the side of the connector should face outwards.

<img src="images/completed_dsmx.jpg">

<hr>

<b>Next</b>: [](https://github.com/simondlevy/Hackflight/wiki/B.05-)
