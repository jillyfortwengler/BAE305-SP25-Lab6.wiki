Welcome to the BAE305-SP25-Lab6 wiki!
# Laboratory 6 - Moving with Purpose: Sensing and Mobility

Jilly Fortwengler and Lauren Kargas

3/12/2025

# Introduction
In this lab, we became familiar with the ultrasonic sensor which is able to detect distance and record distance measurements. We used an H bridge to operate the electric motors with the Arduino. The H-Bridge allows the direction and speed of the motor to be controlled with the Arduino's PWM output. During the lab procedures, we began to understand the use of the motor driver and used a program to control the movement of the two motors in the circuit. At the end of the lab we had a program that is able to stop the motors when a certain distance is detected by the ultrasonic sensor. 
# Methods
## Instruments and Componenets
* A computer running Arduino IDE
* SparkFun Inventor's kit RedBoard
* SIK Ultrasonic sensor
* SIK Two motors
* SIK Motor driver
* Ruler

## Part 1 - Learn to Listen
The ultrasonic sensor must be wired to the RedBoard and connected to the computer to begin programming. The connection of the ultrasonic sensor is shown in Figure 2. 

![image](https://github.com/user-attachments/assets/779a37fe-3100-4be8-b767-0afd7889b150)

Utilizing the Arduino project hub base code (linked below) for the ultrasonic sensor we are able to test the algorithm. To confirm the code is working, measure the distance from the ultrasonic sensor using a ruler. Compare the measured values with the values displayed in the serial monitor from the Arduino code. The code from Arduino Project Hub must be edited to work with your circuit.  
https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1 

![image](https://github.com/user-attachments/assets/41aa72d7-9b16-4034-9ee5-01dbf011188a)

## Part 2 - Move It
Keeping the ultrasonic sensor on the breadboard, change the pins in the RedBoard to pins 7 and 6. Connect the motor driver and two motors to the redboard following the schematic in Figure 3. 

![image](https://github.com/user-attachments/assets/e52cd7bf-9098-4b04-95b4-b21c0e08bf24)

Using a base code from sparkfun (linked below) , write a program that controls the movement of both motors. The code will be altered depending on the inputs of the RedBoard. Insert commands to move the motors at three different speeds. It was easier for my group to edit the distance commands into speed commands. Test the program and fix errors by making the motors move at the three set speeds and test directions (turning right, left, and backward at various speeds). After the code is confirmed to be working, alter it again with an if statement to make the motors stop when the distance is measured to be less than 10cm. 

https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot

~~~~
/*
  SparkFun Inventor’s Kit
  Circuit 5B - Remote Control Robot

  Control a two wheeled robot by sending direction commands through the serial monitor.
  This sketch was adapted from one of the activities in the SparkFun Guide to Arduino.
  Check out the rest of the book at
  https://www.sparkfun.com/products/14326

  This sketch was written by SparkFun Electronics, with lots of help from the Arduino community.
  This code is completely free for any use.

  View circuit diagram and instructions at: https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40
  Download drawings and code at: https://github.com/sparkfun/SIK-Guide-Code
*/


//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String distance;               //the distance to travel in each direction

/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a distance.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("Example command: f 50");
}

/********************************************************************************/
void loop()
{
  if (digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(200);                                //drive the right wheel forward
        leftMotor(200);                                 //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-200);                               //drive the right wheel forward
        leftMotor(255);                                 //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(255);                                //drive the right wheel forward
        leftMotor(-200);                                //drive the left wheel forward
        delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        rightMotor(0);                                  //turn the right motor off
        leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
} 

~~~~
# Results
## Part 1 - Learn to Listen

Once the RedBoard is connected to the Arduino, we altered the code to match our circuit. This code displayed the distance measured from the ultrasonic sensor in the Serial Monitor output. We tested the ultrasonic sensor by comparing the sensor measured values to a ruler measured values. They were very similar, but the sensor jumped between values very fast which made it hard to take precise measurements. Below is our altered code we used that displayed the measured distance. 
~~~~
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
~~~~

## Part 2 - Move it
After moving the pins that connected the ultrasonic sensor, connecting the RedBoard, motor driver, and motors we altered the code to match our specific circuit. To make altering the code easier, we changed the commands that affected distance to alter the speed instead. There are three speed settings, slow, medium, and fast. This lab only required us to be able to change the speed, so the distance was irrelevant. Within the code, the program prompts the user to input a direction followed by a speed (speed replaced direction). We tested the program and made changes when it popped up red. Most of the errors we made were missing brackets. Our circuit is shown below. 

![image](https://github.com/user-attachments/assets/0e322fd4-a911-4dfa-83df-e13b3876251d)


Finally, after we confirmed our code worked with all speed and directions we adjusted the code one last time. This time we added an "if" statement for when the distance is read by the Arduino to be greater than 10 the motor will run, "else" the motor will stop. This means when an object gets within 10cm of the sensor the motor will stop automatically. 

~~~~



//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 100;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

const int trigPin = 6;
const int echoPin =7;



float duration, distance;

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
//String distance;               //the distance to travel in each direction
String speed;
/********************************************************************************/
void setup()
{
 // pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  Serial.begin(9600);           //begin serial communication with the computer

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left");
  Serial.println("1 = low, 2 = medium, 3 = fast");
  Serial.println("Example command: f 2 ");

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);


if (distance > 10)
  {                                                   //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      //distance = Serial.readStringUntil(' ');          
      speed = Serial.readStringUntil(' ');//read the characters in the command until you reach the double space

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(speed);

       int mSpeed = 0; 
       if (speed == "1") 
       { 
        mSpeed = 100; // Set low speed 
      }
       else if (speed == "2") 
       { 
        mSpeed = 150; // Set medium speed 
      } 
      else if (speed == "3")
      { 
        mSpeed = 200; // Set high speed 
      } 

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(mSpeed);                                //drive the right wheel forward
        leftMotor(mSpeed);                                 //drive the left wheel forward
        //delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
       // rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-mSpeed);                               //drive the right wheel forward
        leftMotor(-mSpeed);                                //drive the left wheel forward
       // delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
       // rightMotor(0);                                  //turn the right motor off
       // leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-mSpeed);                               //drive the right wheel forward
        leftMotor(mSpeed);                                 //drive the left wheel forward
       // delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(mSpeed);                                //drive the right wheel forward
        leftMotor(-mSpeed);                                //drive the left wheel forward
       // delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        //rightMotor(0);                                  //turn the right motor off
       // leftMotor(0);                                   //turn the left motor off
      }
    }
  
 else
  {
   rightMotor(0);                                  //turn the right motor off
   leftMotor(0);                                   //turn the left motor off
  }
}

/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}
~~~~

# Discussion
## Part 1 - Learn to Listen
Using the ruler we tested the resolution of the sensing system. Resolution is the smallest measurement the system can define. We tested the accuracy of the ultrasonic sensor and found that the system was not exactly precise, but always within at least a millimeter. However, other groups had a different experience, in which reliability and distance had an inverse relationship, decreasing as the distance became farther away. The discrepancy between groups can be attributed to multiple factors, the most likely of which being the quality of the part itself. Manufacturing can introduce small discrepancies in the process and affect the efficiency of the sensing system overall.

When we tried to move the obstacle by a millimeter this helped us determine how precise the system is. The values being read by the sensor were computing fast the number kept changing within small increments. This made it difficult for us to notice a measurable difference when the distance was only changed by a millimeter.  

## Part 2 - Move it  
After edidting e found through trial and error that the minimum speed to move the motor forward was 30. Although it makes sense that the value should be 1, there are outside factors that influence the minimum speed. One contributing factor is that there is a level of friction accompanied with turning the motor that must be overcame before it can move. Another reason could have to do with the voltage drop across the H-bridge. If it is too great it can prevent current from reaching the motor, which in turn would prevent the motor from turning properly.


# Conclusion
In this lab, we were introduced to three new components: an ultrasonic sensor, actuator, and an H-bridge. The motors provided in the SparkFun kit were also used in this lab, and focus was placed on how the motors would interact with these components. All three have different functions, but we used them in tandem during this lab exercise. The first component was the ultrasonic sensor, which utilizes echolocation to measure the distance of an object from the sensor. The second was the actuator, which is a device that converts electrical energy into mechanical motion. The final component was the H-bridge, which was utilized in this case to control the speed and direction of the motors. 
 
Overall, the three main objectives from this lab were instructing the student on how to use an H-bridge to control a brush motor, how to integrate sensors into a system, and how to combine multiple different code components. This lab was more code-heavy than previous labs; however, working with code further improved our familiarity with the software process and encouraged the engineering mindset required to weed out the mistakes in our code. Understanding how to modify multiple inputs within a system will be useful for our final project, as we will be taking readings from multiple sources. (soil moisture sensor, water level sensor, etc.)