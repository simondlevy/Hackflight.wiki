Here's the completed vehicle, ready for its maiden flight:

<img src="images/maiden.png"> 

<p>

We used:

* [Four-inch cable ties](https://www.amazon.com/gp/product/B0002GX1XA/ref=oh_aui_search_detailpage?ie=UTF8&psc=1)
to secure the motor wires
* Clear [0.5" heat-shrink tubing](https://www.mcmaster.com/#7856K17) to secure the motors
* Double-sided [VHB tape](https://www.amazon.com/gp/product/B00XIMFZVQ/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) to 
secure the receiver
* [3/4" Velcro tape](https://www.amazon.com/VELCRO-Brand-Thin-Fasteners-Tape/dp/B00006RSWT) to secure the battery 
to the bottom of the vehicle

Using one color of [propeller](https://www.amazon.com/gp/product/B01MSIB7WC/ref=oh_aui_search_detailpage?ie=UTF8&psc=1) for the front of the vehicle and another for the back helps you see the vehicle's orientation in flight.  Note also
the pitch of each propeller: the <i>leading edge</i> (high edge of the blade) of each propeller points in the
direction it will spin to create lift.

The default PID values used by the LaydbugFC firmware should be fine for a variety of micro-scale vehicles like the
3D Fly.  To tune them, just edit the appropriate lines in 
<a href="https://github.com/simondlevy/Hackflight/blob/master/ladybug/hackflight/ladybug.hpp#L78-L86">ladybug.hpp</a>.
We've found [this video](https://www.youtube.com/watch?v=30Au6sEv6-o) helpful for understanding the basics of PID tuning.

Once you've connected the battery to the LadybugFC and placed the vehicle on the ground, you can arm the board 
in the most common way, by pushing the collective (left) stick to its extreme lower-right position.  The LED will turn on, indicating that the board is armed.  Disarm
by moving the same stick to lower-left.  Flipping the auxiliary switch from its default position will put the vehicle
into altitude-hold mode, which uses the barometer onboard the LadybugFC and the PID parameters defined 
<a href="https://github.com/simondlevy/Hackflight/blob/master/include/config.hpp#L109-L112">here</a>.  As we have not tested
the altitude-hold feature, we suggest you use it with caution, staying alert to flip the switch back off quickly if 
the vehicle starts to climb or drop.

Happy flying!  In future posts to this wiki we'll talk more about altitude-hold, as well as the use of new
features like optical flow.
