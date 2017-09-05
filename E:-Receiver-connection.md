As we described [earlier](https://github.com/simondlevy/Hackflight/wiki/B:-Choosing-a-receiver), 
the LadybugFC has a dedicated set of pins for connecting to a DSMX or CPPM receiver:

<img src="images/rxpins.png">

<p>

Now we will show how to connect your receiver to the LadybugFC and test the connection before
your first flight.

## DSMX

For a DSMX receiver like the [Lemon RX DSMX Satellite
Receiver](https://www.amazon.com/gp/product/B00SUM3H6O/ref=oh_aui_search_detailpage?ie=UTF8&psc=1),
you will first need to bind the satellite receiver to your transmitter.  Here you have three choices:

* Use a five-volt Arduino (Uno, Mega) and the 
[BindSpektrum](https://github.com/simondlevy/SpektrumDSM/tree/master/examples/BindSpektrum) 
sketch from the examples in our SpektrumDSM library.
* Use the main receiver, as shown in [this video](https://www.youtube.com/watch?v=28o6O9QUiAI).
* Use Cleanflight with an ordinary flight controller, as shown in 
[this video](https://www.youtube.com/watch?v=JPOvgha9b4w).

