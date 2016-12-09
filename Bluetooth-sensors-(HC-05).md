To connect the two Arduino Nanos without any cabling between the shower head and the results box, we decided to link them via two Bluetooth sensors (HC-05). To do this, they must be programmed one of them as the **master** and the other one as the **slave**.

First we had to download a driver from [WCH](http://www.wch.cn/download/CH341SER_MAC_ZIP.html) but it didn't work with our Mac because it was working with Sierra's software. What happened was that each time we connected the Arduino Nano into our computer it collapsed. What next? We looked for another driver according to our software, and we found [this one](https://github.com/jdunmire/HC05).

![Bluetooth sensor](https://s18.postimg.org/rszpg88fd/IMG_5758.jpg)
_Bluetooth sensor_


Once we had the driver we needed to detect correctly the bluetooth sensor (without collapsing the computer just plugging in the Arduino Nano),we followed all the steps seen in [instructables](http://www.instructables.com/id/Arduino-Bluetooth-Master-and-Slave-Using-Any-HC-05/) to program the sensors.

We did all the tasks step by step until entering the AT mode in the sensors. When in AT mode it didn't work. We tried connecting it to different computers or restablishing the code looking it from top to bottom but nothing changed. The issue is that in AT mode writing in the monitoring screen, the sensor doesn't answer. Anyway, below there's the code we used to check that the Bluetooth sensors work:

```
//  by Brandon Plumbo AKA Riftliger
//  original version from Martyn Currey http://www.martyncurrey.com/
//  HC-05 universal test sketch to enter AT-commands
//  Uses hardware serial to talk to the host computer and software serial for communication with the bluetooth module
//
//  Pins
//  BT VCC to Arduino 5V out.
//  BT GND to GND
//  Arduino D11 to BT RX
//  Arduino D10 BT TX
//
//  When a command is entered in the serial monitor on the computer
//  the Arduino will relay it to the bluetooth module and display the result.
//
//  The HC-05 modules require both CR and NL

#include <SoftwareSerial.h>
SoftwareSerial BTSerial(10, 11); //  TX,RX

char c = ' ';
boolean NL = true;

void setup()
{

  Serial.begin(9600);
  Serial.println("Sketch HC-05");
  Serial.println("Arduino with HC-05 is ready");
  Serial.println("Make sure Both NL & CR are set");
  Serial.println("");

  //Set to HC-05 default baud rate, found using AT+UART.  It is usually 38400.
  BTSerial.begin(38400);
  Serial.println("BTserial started at 38400");
  Serial.println("");
  
}

void loop()
{
  // Read from the Bluetooth module and send to the Arduino Serial Monitor
  if (BTSerial.available())
  {
    c = BTSerial.read();
    Serial.write(c);
  }

  // Read from the Serial Monitor and send to the Bluetooth module
  if (Serial.available())
  {
    c = Serial.read();
    BTSerial.write(c);

    // Echo the user input to the main window. The ">" character
    // indicates the user entered text.
    if (NL) {
      Serial.print(">");
      NL = false;
    }
    Serial.write(c);
    if (c == 10) {
      NL = true;
    }
  }
}
```