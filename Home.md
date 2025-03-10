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



# Results

# Discussion

# Conclusion