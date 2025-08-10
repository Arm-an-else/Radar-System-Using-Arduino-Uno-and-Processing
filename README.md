# Radar-System-Using-Arduino-Uno-and-Processing
About The Arduino Radar System uses ultrasonic sensors and an Arduino microcontroller to detect objects by measuring the time it takes for sound waves to return. It provides real-time distance readings on a display, making it ideal for learning distance measurement and radar systems. Applications include security, robotics, and obstacle avoidance.
This project demonstrates how to build a radar system using Arduino Uno, servo motor, ultrasonic sensor, and Processing. The system is designed to scan the environment using an ultrasonic sensor and visualize the scanned data on a graphical interface. The radar system detects objects and displays their distance in real-time using the Processing framework.

The radar system uses the Arduino board to control the hardware components and Processing to create a graphical interface that shows the scanned data in the form of a radar-like display.

Components Required
Arduino Uno
Servo Motor (SG90 or similar)
Ultrasonic Sensor (HC-SR04)
DC Motor
Motor Driver (L298N or similar)
Breadboard
Jumper Wires
Power Supply (for Arduino and motors)
Circuit Setup<img width="580" height="431" alt="Screenshot 2025-08-11 001507" src="https://github.com/user-attachments/assets/cf3ae1aa-6cf5-45f2-baf4-dcc78ebcbf61" />
Installation Steps
1. Set Up Hardware
Follow the wiring guide above to connect the components on the breadboard and Arduino.
Make sure the power connections are correct for each component.
Power the Arduino using USB or external power.
If necessary, power the DC motor using an external power supply.
2. Arduino IDE Code
Open the Arduino IDE, write or paste the provided Arduino code.
Upload the code to the Arduino board using the Arduino IDE.
3. Processing Code
Open Processing and create a new .pde file to visualize the data from the Arduino.
The Processing sketch will communicate with the Arduino over the serial port to receive distance readings and display them in real-time.
4. Run Both Software
Run the Processing sketch to display the graphical interface.
Ensure the Arduino IDE is running and the code is uploaded to the Arduino board.
How It Works
Arduino Controls the Hardware:
The Arduino controls the servo motor to rotate the ultrasonic sensor and scan the environment.
The ultrasonic sensor measures the distance of objects in front of it by emitting a sound wave and measuring the time it takes for the wave to return.
The DC motor rotates the entire radar system, providing a broader scanning angle.
Processing Visualizes the Data:
The Processing software reads data from the Arduino via a serial connection.
The received distance data is visualized as a radar scan, showing the distance of detected objects as dots around a central radar display.
How It Works
Arduino Controls the Hardware:
The Arduino controls the servo motor to rotate the ultrasonic sensor and scan the environment.
The ultrasonic sensor measures the distance of objects in front of it by emitting a sound wave and measuring the time it takes for the wave to return.
The DC motor rotates the entire radar system, providing a broader scanning angle.
Processing Visualizes the Data:
The Processing software reads data from the Arduino via a serial connection.
The received distance data is visualized as a radar scan, showing the distance of detected objects as dots around a central radar display.
Features
Radar Display: Real-time radar-like display showing distances of objects in different directions.
Smoothing Effect: Objects are displayed as semi-transparent dots with a trailing effect for smoother visualization.
Distance Measurement: Measures the distance of objects within a defined range (0 to 40 cm).
Servo Sweep: The ultrasonic sensor scans from 0° to 180° and back, providing a sweeping radar effect.
Data Display: Displays angle and distance data on the screen for detailed feedback.
Troubleshooting
Servo Not Moving

Ensure the servo is properly connected to the correct Arduino pin and powered sufficiently.
No Distance Reading

Verify that the Trig and Echo pins are correctly connected to the ultrasonic sensor and that it is powered.
Processing Not Displaying Data

Ensure the correct serial port is selected in the Processing code and that the Arduino is sending data correctly.
Enhancements
Increased Radar Range: Use a more powerful ultrasonic sensor for a greater detection range.
Real-Time Data: Improve the visualization by adding distance markers or grid lines to the radar.
Wireless Communication: Integrate Bluetooth or Wi-Fi for remote communication between Arduino and the Processing application.
Multi-Sensor Setup: Add more ultrasonic sensors for wider coverage or more precise readings.
![WhatsApp Image 2025-08-11 at 00 22 52_95dde572](https://github.com/user-attachments/assets/47a1a96e-6fda-4645-8730-c2ace6ebfd8a)
#define trigPin 13
#define echoPin 12
#define servoPin 9

int pos = 0;
int angle = 0;
long duration;
int distance;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(servoPin, OUTPUT);
}

void loop() {
  for (angle = 0; angle <= 180; angle += 1) { 
    pos = map(angle, 0, 180, 0, 180); 
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    duration = pulseIn(echoPin, HIGH);
    distance = duration * 0.034 / 2;
    Serial.print(distance);
    Serial.print("cm ");
    if (distance < 10) {
      Serial.print(" *");
    }
    Serial.println();
    delay(50);
    }
  for (angle = 180; angle >= 0; angle -= 1) { 
    pos = map(angle, 0, 180, 0, 180);
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    duration = pulseIn(echoPin, HIGH);
    distance = duration * 0.034 / 2;
    Serial.print(distance);
    Serial.print("cm ");
    if (distance < 10) {
      Serial.print(" *");
    }
    Serial.println();
    delay(50);
    }
}
![WhatsApp Image 2025-08-11 at 00 23 34_63e72da4](https://github.com/user-attachments/assets/ab2ed92a-f253-4e31-9b0c-edc5031733ea)
#include <Servo.h>

// Define the pins for the ultrasonic sensor
const int trigPin = 9;
const int echoPin = 10;

// Define the servo object
Servo servo;

void setup() {
  // Initialize the serial communication
  Serial.begin(9600);

  // Initialize the servo
  servo.attach(8);

  // Initialize the pins for the ultrasonic sensor
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
}

void loop() {
  // Rotate the servo from 0 to 180 degrees
  for (int angle = 0; angle <= 180; angle++) {
    servo.write(angle);

    // Calculate the distance to the object in front of the sensor
    long duration, distance;
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    duration = pulseIn(echoPin, HIGH);
    distance = duration / 58.2;

    // Print the angle and distance to the object
    Serial.print(angle);
    Serial.print(",");
    Serial.println(distance);

    // Wait for a short time before measuring the next angle
    delay(10);
  }

  // Rotate the servo from 180 to 0 degrees
  for (int angle = 180; angle >= 0; angle--) {
    servo.write(angle);

    // Calculate the distance to the object in front of the sensor
    long duration, distance;
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    duration = pulseIn(echoPin, HIGH);
    distance = duration / 58.2;

    // Print the angle and distance to the object
    Serial.print(angle);
    Serial.print(",");
    Serial.println(distance);

    // Wait for a short time before measuring the next angle
    delay(10);
  }
}

Ye code hai Processing Code

import processing.serial.*;
import java.awt.event.KeyEvent;
import java.io.IOException;
Serial myPort;// defubes variables
String angle=””;
String distance=””;
String data=””;
String noObject;
float pixsDistance;
int iAngle, iDistance;
int index1=0;
int index2=0;
PFont orcFont;
void setup() {

size (1366, 768);
smooth();
myPort = new Serial(this,”COM4″, 9600); // change this accordingly
myPort.bufferUntil(‘.’); // reads the data from the serial port up to the character ‘.’. So actually it reads this: angle,distance.
}
void draw() {

fill(98,245,31);
// simulating motion blur and slow fade of the moving line
noStroke();
fill(0,4);
rect(0, 0, width, height-height*0.065);

fill(98,245,31); // green color
// calls the functions for drawing the radar
drawRadar();
drawLine();
drawObject();
drawText();
}
void serialEvent (Serial myPort) { // starts reading data from the Serial Port
// reads the data from the Serial Port up to the character ‘.’ and puts it into the String variable “data”.
data = myPort.readStringUntil(‘.’);
data = data.substring(0,data.length()-1);

index1 = data.indexOf(“,”); // find the character ‘,’ and puts it into the variable “index1”
angle= data.substring(0, index1); // read the data from position “0” to position of the variable index1 or thats the value of the angle the Arduino Board sent into the Serial Port
distance= data.substring(index1+1, data.length()); // read the data from position “index1” to the end of the data pr thats the value of the distance

// converts the String variables into Integer
iAngle = int(angle);
iDistance = int(distance);
}
void drawRadar() {
pushMatrix();
translate(width/2,height-height*0.074); // moves the starting coordinats to new location
noFill();
strokeWeight(2);
stroke(98,245,31);
// draws the arc lines
arc(0,0,(width-width*0.0625),(width-width*0.0625),PI,TWO_PI);
arc(0,0,(width-width*0.27),(width-width*0.27),PI,TWO_PI);
arc(0,0,(width-width*0.479),(width-width*0.479),PI,TWO_PI);
arc(0,0,(width-width*0.687),(width-width*0.687),PI,TWO_PI);
// draws the angle lines
line(-width/2,0,width/2,0);
line(0,0,(-width/2)*cos(radians(30)),(-width/2)*sin(radians(30)));
line(0,0,(-width/2)*cos(radians(60)),(-width/2)*sin(radians(60)));
line(0,0,(-width/2)*cos(radians(90)),(-width/2)*sin(radians(90)));
line(0,0,(-width/2)*cos(radians(120)),(-width/2)*sin(radians(120)));
line(0,0,(-width/2)*cos(radians(150)),(-width/2)*sin(radians(150)));
line((-width/2)*cos(radians(30)),0,width/2,0);
popMatrix();
}
void drawObject() {
pushMatrix();
translate(width/2,height-height*0.074); // moves the starting coordinats to new location
strokeWeight(9);
stroke(255,10,10); // red color
pixsDistance = iDistance*((height-height*0.1666)*0.025); // covers the distance from the sensor from cm to pixels
// limiting the range to 40 cms
if(iDistance<40){
// draws the object according to the angle and the distance
line(pixsDistance*cos(radians(iAngle)),-pixsDistance*sin(radians(iAngle)),(width-width*0.505)*cos(radians(iAngle)),-(width-width*0.505)*sin(radians(iAngle)));
}
popMatrix();
}
void drawLine() {
pushMatrix();
strokeWeight(9);
stroke(30,250,60);
translate(width/2,height-height*0.074); // moves the starting coordinats to new location
line(0,0,(height-height*0.12)*cos(radians(iAngle)),-(height-height*0.12)*sin(radians(iAngle))); // draws the line according to the angle
popMatrix();
}
void drawText() { // draws the texts on the screen

pushMatrix();
if(iDistance>40) {
noObject = “Out of Range”;
}
else {
noObject = “In Range”;
}
fill(0,0,0);
noStroke();
rect(0, height-height*0.0648, width, height);
fill(98,245,31);
textSize(25);

text(“10cm”,width-width*0.3854,height-height*0.0833);
text(“20cm”,width-width*0.281,height-height*0.0833);
text(“30cm”,width-width*0.177,height-height*0.0833);
text(“40cm”,width-width*0.0729,height-height*0.0833);
textSize(40);
text(“Harsh Sharma”, width-width*0.875, height-height*0.0277);
text(“Angle: ” + iAngle +” °”, width-width*0.48, height-height*0.0277);
text(“Distance: “, width-width*0.26, height-height*0.0277);
if(iDistance<40) {
text(” ” + iDistance +” cm”, width-width*0.225, height-height*0.0277);
}
textSize(25);
fill(98,245,60);
translate((width-width*0.4994)+width/2*cos(radians(30)),(height-height*0.0907)-width/2*sin(radians(30)));
rotate(-radians(-60));
text(“30°”,0,0);
resetMatrix();
translate((width-width*0.503)+width/2*cos(radians(60)),(height-height*0.0888)-width/2*sin(radians(60)));
rotate(-radians(-30));
text(“60°”,0,0);
resetMatrix();
translate((width-width*0.507)+width/2*cos(radians(90)),(height-height*0.0833)-width/2*sin(radians(90)));
rotate(radians(0));
text(“90°”,0,0);
resetMatrix();
translate(width-width*0.513+width/2*cos(radians(120)),(height-height*0.07129)-width/2*sin(radians(120)));
rotate(radians(-30));
text(“120°”,0,0);
resetMatrix();
translate((width-width*0.5104)+width/2*cos(radians(150)),(height-height*0.0574)-width/2*sin(radians(150)));
rotate(radians(-60));
text(“150°”,0,0);
popMatrix();
}
