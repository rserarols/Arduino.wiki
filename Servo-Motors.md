We are using two Servo Motors (simulating two different people) to try the functioning of our gadget. They are two Servo Motors that rotate 180º, connected via a metal spring that forces to lower the pistons that low the water.

Below there's the code we used to check if they work (extracted from [youtube](https://www.youtube.com/watch?v=cSM0wh97PjM)):

```
#include<Servo.h>
Servo ser1;

void setup() {
  // put your setup code here, to run once:

  ser1.attach(9,650,24000);

}

void loop() {
  // put your main code here, to run repeatedly:
  
  ser1.write(0);
  delay(3000);
  ser1.write(90);
  delay(3000);

}

//code comes from https://www.youtube.com/watch?v=cSM0wh97PjM

```