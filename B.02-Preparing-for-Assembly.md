<img src="images/butterflyfc.png">

<p>

Before assembling the parts, you'll want to take a few preliminary steps.

## Soldering a jumper

First, using some [.032" diameter solder](https://www.amazon.com/gp/product/B000G36BYU/ref=oh_aui_search_detailpage?ie=UTF8&psc=1), solder
a bridge across the jumpers on top of the MPU9250 board, as shown below.  Doing this will allow you to use the internal I<sup>2</sup>C pull-up
resistors on the Butterfly.  To hold the board in place while you solder the connectors, you can use a 
[Helping Hand](https://www.amazon.com/SE-MZ101B-Helping-Magnifying-Glass/dp/B000RB38X8/ref=sr_1_3?ie=UTF8&qid=1504559137&sr=8-3&keywords=helping+hands), but make sure to cushion the clip first with some 
[heat-shrink tubing](https://www.amazon.com/gp/product/B00Q7V49RQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1),
and make sure it isn't gripping the delicate components on the board.  If you make a mess with the solder as I did in the image below, 
you can use a [solder sucker](https://www.amazon.com/gp/product/B003FHYL7I/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) to remove the excess.


<img src="images/mpu9250bridge.jpg">

## Testing the connection

Although the boards we've ordered from Pesky Products and Tlera Corp have
always worked as advertised, designer Kris Winer recommends testing the boards
before soldering them together.  We've found [hook test
leads](https://www.sparkfun.com/products/501) to be
an excellent way of doing this.  As shown in the image below, you should attach the leads as follows:

* MPU9250 GND to Butterfly GND
* MPU9250 3.3V to Butterfly 3.3V
* MPU9250 SCL to Butterfly SCL (pin 21)
* MPU9250 SDA to Butterfly SDA (pin 20)
* MPU9250 INT (interrupt) to Butterfly pin 8

<img src="images/hook_test.jpg">

## Protecting the barometer

In addition to the MPU9250 intertial measurement unit (IMU), the MPU92050 add-on board also has a barometer,
which can be used to estimate altitude.  Because air current can affect the accuracy of the barometer's
readings, it is a good idea to cover the barometer with some open-cell foam like the packing foam shown below.
This kind of foam will allow the barometer to &ldquo;breathe&rdquo; (sense pressure variations in the air),
while dampening down rapid pressure fluctuations caused by propeller wash and the like.

<img src="images/foam.jpg">

If you have some foam material on hand and are not sure whether it's open-cell, an easy test is to put it
to your lips and try to blow through it.  Open-cell foam will allow air to pass through, whereas closed-cell
foam will not.  If you don't have any such foam on hand, you can purchase an inexpensive foam 
[paint brush](https://www.walmart.com/ip/Nour-8500-D1-Paint-Brush-1-in-Foam-Polyester/23217901)
from your local hardware store or Walmart for under a dollar.

From your block of open-cell foam you, use a sharp pair of scissors or an X-Acto knife to cut off a very
small (around 8&times;6&times;5mm) block.  Then, using 
[E6000](https://www.amazon.com/E6000-237032-Craft-Adhesive-Clear/dp/B004BPHQWU) or a similar
non-conductive adhesive, glue this foam block as shown to the bottom of the
Butterfly board:

<img src="images/foamglued.jpg">

Gluing the foam to the Butterfly, rather than to the MPU9250 add-on board, allows you avoid getting glue
into the barometer.

<hr>

<b>Next</b>: [Assembling the Board](https://github.com/simondlevy/Hackflight/wiki/B.03-Assembling-the-Board-Part-1)
