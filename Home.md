# Laboratory Report for Lab 9 of BAE305 Spring 2025
# Lab 9 – Take Control: The PID Feedback Controller 
* By: Emily Mallory & Chloe Osborne

**Submitted 4/09/2025**

# Introduction/Summary



# Materials
- A Computer running Arduino IDE, and Chrome Browser.
- SparkFun Inventor’s kit
- RedBoard
- Ultrasonic sensor
- Two motors
- Motor Driver
- Battery pack


![image](https://github.com/user-attachments/assets/312c3fe0-8d45-48af-a356-f7febf87c822)

> Figure 1; Computer Running Arduino



> Figure 2; Fully assembled Motor Car


# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.


### Part 1: PID Use

In this section, you will make modifications to your Arduino sketch to implement a PID control using the distance measurement from the ultrasonic sensor.

### Step 1
Open the Library Manager (Tools>ManageLibraries) and search for PID_V2. Install the latest library by Brett Beauregard.


> Figure _; 
 



> Figure _;


### Step 2
Open your Robot Sketch and modify it according to the following steps.

* a) Include the library (#include <PID_V2.h>).
* b) Define the setpoint, measurement, output, Kp, Ki, and Kd variables as type double.
* c) Before the setup function, create the PID instance: PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT); The measurement, output, and setpoint have an ampersand (&) before them because these variables are pointers.
* d) Within the setup function, initialize the PID as follows: myPID.SetTunings(Kp, Ki, Kd); myPID.SetMode(AUTOMATIC);
* e) Within the loop function, run the PID after obtaining the distance: myPID.Compute(); This line will compute the output of the PID according to the tuning and inputs and write the output to its pointer.
* f) Write the setpoint, measurement, and output values to the serial port to verify the operation and verify your code is running correctly.

### Step 3
Program an algorithm to read the distance from the sensor and send the value over serial communications.



> Figure 7; 


### Step 4



### Part 2:

### Step 1




> Figure __;




> Figure __;


### Step 2



### Step 3


### Step 4



# Results

### Part 1:

### 1. The results obtained for part 1 of this lab are shown with the code below.



> Code 1; 



> Figure __; 



> Figure __; 


### Part 2:

### 1. The results obtained for step 2 of this lab are shown with the code below.


> Code 2:

### 2. The results obtained for step 3 of this lab are shown with the code below.




> Code 3; 





# Discussion







# Conclusion





