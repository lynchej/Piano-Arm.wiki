#Embedded System

The embedded system used in this project is the servo motor. The servo motors can rotate 180 degrees, and can be controlled by the Arduino Uno. Below are the specs for the servo motors:

![Servo Motor](http://i.imgur.com/7gKKR9u.png)

![Servo Specs](http://i.imgur.com/01RydbT.png)

**Note that the servo motors use 6V, not the 4.8V listed in the sepcs**

#Arduino Uno Specs

Below are the specs for the Arduino Uno:

![Arduino Uno Specs](http://i.imgur.com/QFcmoIt.png)

#Frame Design

In order to construct the Piano Arm, the instructions to Hackaday's MeArm were used. The following components are necessary for construction:

* [MeArm Kit](http://store.hackaday.com/products/mearm-pocket-sized-robot-arm)
* DC Power Source
* Arduino Uno
* Wires
* Breadboard
* Weight

To construct the frame, follow [the instructions](http://mearm.io/guides/%5bv1.0%5dMeArm%20v1.0%20Manual%20for%20Arduino.pdf) from Hackaday.

After following the instructions in the above manual, the MeArm should look like: 
![MeArm](http://cdn.shopify.com/s/files/1/0187/3430/products/Blue_on_White_Chess_Close_Crop_3000_large.jpg?v=1450283155)

The MeArm Kit is necessary as it is the frame of the Piano Arm. The Arduino Uno produces an output voltage of 5V, however for this project, I chose to use 6V as this would increase the speed and torque with which the Piano Arm could turn. To adjust for this, a battery pack of four AA batteries (6V) was used. 

In order for the MeArm to be able to play the piano, it is necessary to increase the weight of the claw. I used some spare change to do this, but any weight (like washers) can be used. After adding the extra weight, your Piano Arm will look like this:

![Piano Arm](http://i.imgur.com/HIA9WSU.jpg?3)


#Circuit Design

The design of the Piano Arm circuit is relatively simple. For this stage, you will use the 
* Breadboard
* Wires
* DC Source
* All four servo motors
* Arduino

The circuit will look like:
![Circuit Design](http://i.imgur.com/zcGkEhQ.png)

**Putting more than 6V into the servo motors can cause irreversible damage!**

It is best to place the DC source in the rails on the side, and connect all of the servo motors in with connecting wires. Notice that with the servo motors, red is VCC, brown is GND, and yellow is the programmable port. This programmable port will connect with the Arduino Uno. Connect the servo motor that will control the claw to port 6 on the arduino, the motor for the right arm to port 9 on the arduino, the motor for the left arm to port 10, and the motor for the base to port 11.