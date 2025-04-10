# Laboratory Report for Lab 9 of BAE305 Spring 2025
# Lab 9 – Take Control: The PID Feedback Controller 
*By: Emily Mallory & Chloe Osborne*

**Submitted 4/09/2025**

# Introduction/Summary
Autonomous control systems are a fundamental aspect of robotics, allowing machines to respond dynamically to their environment. In this lab, we will implement a proportional-integral-derivative (PID) controller to maintain a robot car at a set distance from an object using an ultrasonic distance sensor and motor drivers. The control logic will be programmed on an Arduino microcontroller, allowing the robot to adjust its position based on real-time distance measurements. The PID controller works by continuously calculating an error value as the difference between a desired setpoint and a measured process variable. The controller applies corrective adjustments based on proportional (P), integral (I), and derivative (D) terms.

In this lab, we will utilize the PID_v2 library for Arduino to implement and tune a PID loop. The ultimate objective is to program the robot to either stay the same distance from a stationary wall or follow along the wall while maintaining that distance. Through this hands-on lab, we will gain a deeper understanding of closed-loop control systems and how to apply them in a real-world robotic application.


# Materials
• A Computer running Arduino IDE, and Chrome Browser. 

• SparkFun Inventor’s kit 

* RedBoard 

* Ultrasonic sensor 

* Two motors 

* Motor Driver 

* Battery pack 

![image](https://github.com/user-attachments/assets/63e056bf-2ae1-460f-bbff-4db061ddb43e)

> Picture 1; Spark's Kit


![image](https://github.com/user-attachments/assets/312c3fe0-8d45-48af-a356-f7febf87c822)

> Picture 2; Computer Running Arduino


![image](https://github.com/user-attachments/assets/23a73266-f9ca-4237-8f9a-6cfb90d70631)

> Picture 3; Fully assembled Motor Car


# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.


### Part 1: PID Use

In this section, you will make modifications to your Arduino sketch to implement a PID control using the distance measurement from the ultrasonic sensor

### Step 1
Open the Library Manager (Tools>ManageLibraries) and search for PID_V2. Install the latest library by Brett Beauregard




### Step 2
Open your Robot Sketch and modify it according to the following steps.

* a) Include the library (#include <PID_V2.h>).
* b) Define the setpoint, measurement, output, Kp, Ki, and Kd variables as type double.
* c) Before the setup function, create the PID instance: PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); The measurement, output, and setpoint have an ampersand (&) before them because these variables are pointers.
* d) Within the setup function, initialize the PID as follows: myPID.SetTunings(Kp, Ki, Kd); myPID.SetMode(AUTOMATIC);
* e) Within the loop function, run the PID after obtaining the distance: myPID.Compute(); This line will compute the output of the PID according to the tuning and inputs and write the output to its pointer.
* f) Write the setpoint, measurement, and output values to the serial port to verify the operation and verify your code is running correctly.



### Part 2: Keep your Distance

In this section, we will implement the PID controller into the robot movement so if there us an object in front, the robot will move forward or backward to maintain the desired distance

### Step 1: Write a function to indicate the robot to move back or forward depending on the measured distance by implementing a function that obtains this output and moves forward or backward with a fast or slow speed. This is obtained by using a map function.





# Results

### Part 1:

### 1. The results obtained for part 1 of this lab are shown with the code below.



```cpp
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


#include <PID_v2.h>

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 7;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 6;            //control pin 2 on the motor driver for the right motor
const int PWMA = 5;            //speed control pin on the motor driver for the right motor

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
String speedLevel;
int motorspeed;


const int trigPin = 12;
const int echoPin = 11;

float distanceRead, duration;


double setpoint = 15.0;
double measurement = 0.0;
double output = 0.0;

double Kp = 2.0;
double Ki = 5.0;
double Kd = 1.0;


PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);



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
  

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  myPID.SetTunings(Kp, Ki, Kd);
  myPID.SetMode(AUTOMATIC);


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
  distanceRead = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distanceRead);
  

    measurement = distanceRead; 
    
    // Run PID computation
    myPID.Compute();
    
    // Print values to Serial Monitor
    Serial.print("Setpoint: ");
    Serial.print(setpoint);
    Serial.print(" | Measurement: ");
    Serial.print(measurement);
    Serial.print(" | Output: ");
    Serial.println(output);
    
    // Use output to control an actuator (e.g., motor, LED, etc.)
    analogWrite(9, output); // Example: PWM output on pin 9
    
    delay(100); 


 
  
  if (distanceRead > 10)//digitalRead(7) == LOW)
  {                                                     //if the switch is in the ON position
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      speedLevel = Serial.readStringUntil(' ');

       if (speedLevel == "slow") motorspeed=50;
       if (speedLevel == "medium") motorspeed=150;
       if (speedLevel == "fast") motorspeed=255;


      

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(distance.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(-motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                 //drive the left wheel forward
                  
    
       
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-motorspeed);                               //drive the right wheel forward
        leftMotor(motorspeed);                                 //drive the left wheel forward
        
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(motorspeed);                                //drive the right wheel forward
        leftMotor(-motorspeed);                                //drive the left wheel forward
       
      }
      else if (botDirection == "stop")
      {
        rightMotor(0);
        leftMotor(0);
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


  myPID.Compute();
  
}

```

> Code 1; Updated code implementing a PID control.



### Part 2:

### 1. The results obtained for Part 2 of this lab are shown with the code below.



```cpp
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


#include <PID_v2.h>

//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 7;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 6;            //control pin 2 on the motor driver for the right motor
const int PWMA = 5;            //speed control pin on the motor driver for the right motor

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
String speedLevel;
int motorspeed;
int motorSpeed_two;


const int trigPin = 12;
const int echoPin = 11;

float distanceRead, duration;


double setpoint = 15.0;
double measurement = 0.0;
double output = 0.0;

double Kp = 10.0;
double Ki = 5.0;
double Kd = 0.0;


PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);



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
  

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  myPID.SetTunings(Kp, Ki, Kd);
  myPID.SetMode(AUTOMATIC);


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
  distanceRead = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distanceRead);
  

    measurement = distanceRead; 
    
    // Run PID computation
    myPID.Compute();
    
    // Print values to Serial Monitor
    Serial.print("Setpoint: ");
    Serial.print(setpoint);
    Serial.print(" | Measurement: ");
    Serial.print(measurement);
    Serial.print(" | Output: ");
    Serial.println(output);
    
    // Use output to control an actuator (e.g., motor, LED, etc.)
    //analogWrite(9, output); // Example: PWM output on pin 9
    
    delay(10); 

    motorspeed = map(output, 0, 255, -255, 255);


   
  rightMotor(motorspeed);                                //drive the right wheel forward
  leftMotor(motorspeed);                                 //drive the left wheel forward
  
    if (motorspeed<80);
{
  motorspeed=80;
}
    

  
 if (motorspeed>-80);
  {
    motorspeed=-80;
  }

 // if (distanceRead > 10)//digitalRead(7) == LOW)
 // {                                                     //if the switch is in the ON position
  //  if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    //{
      //botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      //distance = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      //speedLevel = Serial.readStringUntil(' ');

       // if (speedLevel == "slow") motorspeed=50;
       // if (speedLevel == "medium") motorspeed=150;
       // if (speedLevel == "fast") motorspeed=255;

 
      

//       //print the command that was just received in the serial monitor
//       Serial.print(botDirection);
//       Serial.print(" ");
//       Serial.println(distance.toInt());



      
//       if (botDirection == "f")                         //if the entered direction is forward
//       {
//         rightMotor(-motorspeed);                                //drive the right wheel forward
//         leftMotor(-motorspeed);                                 //drive the left wheel forward
                  
    
       
//       }
//       else if (botDirection == "b")                    //if the entered direction is backward
//       {
//         rightMotor(motorspeed);                               //drive the right wheel forward
//         leftMotor(motorspeed);                                //drive the left wheel forward
       
//       }
//       else if (botDirection == "r")                     //if the entered direction is right
//       {
//         rightMotor(-motorspeed);                               //drive the right wheel forward
//         leftMotor(motorspeed);                                 //drive the left wheel forward
        
//       }
//       else if (botDirection == "l")                   //if the entered direction is left
//       {
//         rightMotor(motorspeed);                                //drive the right wheel forward
//         leftMotor(-motorspeed);                                //drive the left wheel forward
       
//       }
      if (botDirection == "stop")
      {
        rightMotor(0);
        leftMotor(0);
      }
//     }
//   }
//   else
//   {
//     rightMotor(0);                                  //turn the right motor off
//     leftMotor(0);                                   //turn the left motor off
//   }
 }
/********************************************************************************/
void rightMotor(int motorSpeed_two)                       //function for driving the right motor
{
  if (motorSpeed_two > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed_two < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed_two));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed_two)                        //function for driving the left motor
{
  if (motorSpeed_two > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed_two < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed_two));                 //now that the motor direction is set, drive it at the entered speed


  myPID.Compute();
  
}


```

> Code 2: Code with map function implemented. Many parts were commented out, including parts from the original code to move the car with commands in the serial monitor, since they are not necessary for this Lab, as the car will just move forward on it's own until an obstacle is detected.

![image](https://github.com/user-attachments/assets/10f74f88-dad8-4b40-8a03-3c495bd8c431)

> Figure 3; Car stopping when approaching an object.

### Discussion of Results

The results of Lab 9 consists of two different code adjustments due to not only adjusting the code to intertwine the PID controller and the Ultrasonic sensor, but also to make sure the car moves not according to the forward, backwards, right and left commands from the prior lab. We changed this by commenting out those specific directions, and by mapping the motor speed and putting this in the setup for the right and left motors. 

# Discussion

No discussion questions in this lab.

# Conclusion

In Lab 9- Take Control: The PID Feedback Controller, we learned how to implement the PID controller with the use of the ultrasonic sensor to manipulate the movement of our Spark's Fun Kit robot on wheels. The start of the lab included the code we used from Lab 6 to move the car forward, backwards, right, and left. In Arduino IDE, we worked through the lab to manipulate the code to work with the PID controller movements. The most meticulous part towards the end of the lab was deciding what levels to put Ki, Kd, and Kp to create the perfect sensor with controlled movements and good enough reaction time. This lab demonstrated how feedback control systems can be used to improve accuracy and responsiveness in any system. Overall, this lab pushed us to learn how the PID controller can be used to manipulate and refine automation and robotic systems.