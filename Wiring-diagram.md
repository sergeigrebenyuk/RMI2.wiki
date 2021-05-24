![](https://github.com/sergeigrebenyuk/RMI2/blob/master/schemef.png)

A non-real-time nature of Windows does not allow precise timing of the hardware. On the other hand, one needs to open and close the shutter at specific instants of time. Scientific grade cameras normally offer a way to synchronize their work with other equipment exposing dedicated TTL lines. In our case, a simple wiring of _SCAN ACTIVE_ TTL output of Princton Instruments CCD camera with the dedicated input of [Sutter Lambda 10-2 controller](http://www.sutter.com/manuals/LB10-2_OpMan.pdf) (pin 14 of 25-pin connector) solves the problem partially. There are certain aspects, however, explained below.

![](https://github.com/sergeigrebenyuk/RMI2/blob/master/RMI%20connections2.png)

1. Mechanical shutter can't open/close instantly and by the time the camera starts reading a frame, the shutter just starts to open. In most applications this issue may be considered as non-critical.
2. Filter wheel needs some time to settle in the new position upon switching the filter. In the software, I introduce a pause (which is determined experimentally) between commanding a new filter position and acquiring an image.



