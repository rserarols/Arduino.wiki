**1. Height sensor**

Detects the person and starts to count his water consumption.

**2. Shower sensor**
* Counts the water flow
* Sends the data via Bluetooth / Wifi / RF
* It is translated to the liquid unity
* Motor pushes the mechanism according to consumption

## Interior

![Arduino Nano](https://s18.postimg.org/rszpg88fd/IMG_5758.jpg)
_Arduino Nano board_

**Arduino 1**

* Height sensor (input)
* 2 Servo Motors (output)
* Bluetooth slave

**Arduino 2**

* Shower sensor
* Bluetooth master

## Mechanisms

At first, for the servomotors we were going to use a rack and pinion mechanism to lower the pistons; but finally we thought the best option was to use a metal **spring** that pushes the pistons up & down.

![circuit](http://i66.tinypic.com/2ns84lk.png)

![](https://s28.postimg.org/6wljg7lbh/IMG_0796.jpg)
_The mechanism that runs the pistons_