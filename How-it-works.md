**1. Height sensor**

Detects the person and starts to count his water consumption.

**2. Shower sensor**
* Counts the water flow
* Sends the data via Bluetooth / Wifi / RF
* It is translated to the liquid unity
* Motor pushes the mechanism according to consumption

## Interior
**Arduino 1**

* Height sensor (input)
* 2 Servo Motors (output)
* Bluetooth slave

**Arduino 2**

* Shower sensor
* Bluetooth master

## Mechanisms

For the servomotors we are going to use a rack and pinion mechanism to lower the pistons.

![](http://es.tinypic.com/r/2ns84lk/9)