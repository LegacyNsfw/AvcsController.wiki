I was too chicken to interface directly with the factory crank sensor, so I added an optical sensor to get crank position information. The crank position sensor is actually mounted on the outside of a cam pulley, but since the crank and cam pulley are synchronized by the timing belt... if you get a signal from one, that tells you what you need to know about the other. 

I painted a white timing mark on the pulley, and used flat black paint around the rest of the pulley to keep it balanced:

![](https://github.com/LegacyNsfw/AvcsController/raw/master/Images/CrankSensor_CamPulleyTimingMark.jpg)

I cut a small hole in the timing belt cover:

![](https://github.com/LegacyNsfw/AvcsController/raw/master/Images/CrankSensor_TimingCoverHole.jpg)

And used a small 3D-printed case for the optical sensor:

![](https://github.com/LegacyNsfw/AvcsController/raw/master/Images/CrankSensor_CaseMounted.jpg)

I have included STL and .scad files for the case. The case has ridges that mate up with the ridges in the timing cover, so if you press it into place and mark the shroud behind the holes in the case, that should put the sensor right where you need it. However I have only ever done this once, on my car, so I can't really promise.

The sensor itself is a widely available board with a TCRT5000 IR emitter/detector and a few extra components that convert the detector's analog signal into a crisp digital signal at whatever threshold you choose. [Click here](https://www.google.com/search?q=tcrt5000+ir+sensor) to find a million sources for them.