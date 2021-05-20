1. **GESTURE CONTROLLED BOT DEFINITION:**
A gesture controlled bot is controlled by using hand in place of any other method like buttons or joystick. Here one only needs to move hand to control the 
robot. A transmitting device is used in hand which contains RF transmitter and accelero-meter./

2**Required Components:**
Arduino UNO
DC Motors
Accelerometer
HT12D
HT12E
RF Pair
Motor Driver L293D
9 Volt Battery
Battery Connector
USB cable
Robot Chasis
​RF Pair/

3.**WORKING AND EXPLANATION OF GESTURE CONTROLLED BOT:**/

Gesture Controlled Robot is divided into two sections:/


Transmitter part/

Receiver part/

In transmitter part an accelerometer and a RF transmitter unit is used. As we have already discussed that accelerometer gives an analog output so here we need to convert this analog data in to digital. For this purpose we have used 4 channel comparator circuit in place of any ADC. By setting reference voltage we gets a digital signal and then apply this signal to HT12E encoder to encode data or converting it into serial form and then send this data by using RF transmitter into the environment.

At the receiver end we have used RF receiver to receive data and then applied to HT12D decoder. This decoder IC converts received serial data to parallel and then read by using aurdino. According to received data we drive robot by using two DC motor in forward, reverse, left, right and stop direction./

4.**MOVEMENTS OF WORKING OF GESTURE CONTROLLED BOT:**

There are total five conditions for this Gesture controlled Robot which are giving below:/


Movement of hand	Input for Arduino from gesture		
Side	D3	D2	D1	D0	Direction
Stable	0	0	0	0	Stop
Tilt right	0	0	0	1	Turn Right
Tilt left	0	0	1	0	Turn Left
Tilt back	1	0	0	0	Backward
Tilt front	0	1	0	0	Forward/

5.**CODE FOR WORKING OF GESTURE CONTROLLED BOT:**
#define FD 16/

#define BD 17/

#define LD 18/

#define RD 19/


#define m11 3/

#define m12 4/

#define m21 5/

#define m22 6/


void forward()/

{
   digitalWrite(m11, HIGH);/

   digitalWrite(m12, LOW);/

   digitalWrite(m21, HIGH);/

   digitalWrite(m22, LOW);/

}

void backward()/

{
   digitalWrite(m11, LOW);/

   digitalWrite(m12, HIGH);/

   digitalWrite(m21, LOW);/

   digitalWrite(m22, HIGH);/

}

void left()/

{
   digitalWrite(m11, HIGH);/

   digitalWrite(m12, LOW);/

   digitalWrite(m21, LOW);/

   digitalWrite(m22, LOW);/

}

void right()/

{
   digitalWrite(m11, LOW);/

   digitalWrite(m12, LOW);/

   digitalWrite(m21, HIGH);/

   digitalWrite(m22, LOW);/

}

void Stop()/

{
   digitalWrite(m11, LOW);/

   digitalWrite(m12, LOW);/

   digitalWrite(m21, LOW);/

   digitalWrite(m22, LOW);/

}

void setup()/

{
  pinMode(FD, INPUT);/

  pinMode(BD, INPUT);/

  pinMode(LD, INPUT);/

  pinMode(RD, INPUT);/


  pinMode(m11, OUTPUT);/

  pinMode(m12, OUTPUT);/

  pinMode(m21, OUTPUT);/

  pinMode(m22, OUTPUT);/

}

void loop()/
 
{

  int temp1=digitalRead(FD);/

  int temp2=digitalRead(BD);/

  int temp3=digitalRead(LD);/

  int temp4=digitalRead(RD);/

 
  if(temp1==1 && temp2==0 && temp3==0 && temp4==0)/

  backward();/


  else if(temp1==0 && temp2==1 && temp3==0 && temp4==0)/

  forward();/


  else if(temp1==0 && temp2==0 && temp3==1 && temp4==0)/

  left();/


  else if(temp1==0 && temp2==0 && temp3==0 && temp4==1)/

  right();/


  else/

  Stop();/

}//


6.**APPLICATIONS OF GESTURE CONTROLLED ROBOT:**/

1.Gestures can be used for control interactions for entertainment purposes such as gaming to make the game player's experience more interactive or immersive./

2.Through the use of gesture recognition, remote control with the wave of a hand of various devices if possible./

3.Industrial application for trolley control, lift control etc./

4.Military applications to control robotics./

5.Medical application for surgery purpose./

6.Construction application.
