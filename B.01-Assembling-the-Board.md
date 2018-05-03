<img src="images/butterflyfc.png">

<p>

Unlike the LadybugFC, which uses surface-mount components, the ButterflyFC currently must be assembled from components before you
can load the firmware and test it.  The good news is, there are very few components to order:

1. The [Butterfly STM32L433 Development Board](https://www.tindie.com/products/TleraCorp/butterfly-stm32l433-development-board/) itself.
2. The [MPU9250 add-on shield](https://www.tindie.com/products/onehorse/mpu9250-teensy-3x-add-on-shields/), <b>Mini</b> version (not Micro!)
Although originally designed for the Teensy board, this shield works just as well with the Butterfly.
3. The [ButteflfyFC](https://oshpark.com/shared_projects/1HY8Qm8i) Printed Circuit Board
4. [Breakaway header pins](https://www.sparkfun.com/products/116)

If you want to experiment with additional sensors, you might subsitute [Long breakaway headers](https://www.sparkfun.com/products/12693) 
for the normal-length ones.  

If you prefer to work with a DSMX-compatible receiver like the 
[Lemon RX Satellite](https://www.amazon.com/gp/product/B00SUM3H6O/ref=oh_aui_search_detailpage?ie=UTF8&psc=1), 
you might also want to order 
[JST B3B-ZR connectors](https://www.digikey.com/product-detail/en/jst-sales-america-inc/B3B-ZR(LF)(SN)/455-1658-ND/926565),
which allow you to attach your receiver using these handy 
[cables](https://micro-motor-warehouse.com/collections/flight-controllers/products/alien-receiver-cable).

<hr>

## Preparing for assembly

Before assembling the parts, you'll want to take two preliminary steps

First, using some [.032" diameter solder](https://www.amazon.com/gp/product/B000G36BYU/ref=oh_aui_search_detailpage?ie=UTF8&psc=1), solder
a bridge across the jumpers on top of the MPU9250 board, as shown below.  Doing this will allow you to use the internal I<sup>2</sup>C pull-up
resistors on the Butterfly.

<b>Next</b>: [](https://github.com/simondlevy/Hackflight/wiki/B.02-)
