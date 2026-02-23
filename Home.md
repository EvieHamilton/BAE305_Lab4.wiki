# Laboratory Report for Lab 4 of BAE305 Spring 2026

# Lab 4 – The Brain: Microcontrollers

By: Evie Hamilton and Cami Morgan

Submitted February 22, 2026

# Introduction

The goal of this lab is to learn the basics of using microcontrollers. We used the Arduino IDE software to program and control the blinking of an LED, the LED brightness with a potentiometer, the LED brightness with a photoresistor, and the brightness with pulse width modulation (PWM). We learned that there are multiple ways to use microcontrollers to do a task depending on your situation. We also became more familiar with PWM, how it works, and how it looks on the oscilloscope. 

# Materials

• A Computer running Arduino IDE

• 330Ω and 10kΩ resistor

• RedBoard and Breadboard

• Photoresistor

• An LED

• 10 kΩ potentiometer

• An oscilloscope

# Methods

Task: Blinking an LED

Assembly: After attaching our breadboard and RedBoard to the base from our sparkfun kit, we connected the RedBoard to one of our computers and opened the Arduino IDE. Then we selected the Arduino UNO board and the corresponding COM port on our computer. For our circuit we connected a 330Ω resistor and a green LED in series to pin 13 on the RedBoard and to ground. 

Tests: We opened the premade Blink Program in Arduino IDE and downloaded it to our Arduino. The code we used is Code 1 below. We looked over the code to see what each section should do. Then we ran it on our circuit and observed what happened. 

**Code 1. Blink LED**

void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(10);                      // wait for a second
}


Task: Controlling an LED with a potentiometer

Assembly: Keeping the circuit from the previous task, we added a potentiometer as shown in Figure 1 below with the potentiometer connected to 5V and ground and the variable resistance pin connected to A0.

![IMG_4829](https://github.com/user-attachments/assets/569472eb-2a44-44ca-b69c-d168a6ad06fa)

_Figure 1. Circuit with 330Ω resistor, green LED, and potentiometer_

Tests: We ran the premade code from Arduino IDE called Analog Read Serial on our circuit. We observed if the program was running correctly and verified the Baud Rate. Then we changed the code to set the blinking time as the value of the potentiometer. This can be seen below in Code 2 where we put sensorValue, which has the values from the potentiometer, into the delay() in our loop, which controls the blinking time.

**Code 2. Potentiometer with LED**

void setup() {
  // initialize serial communication at 9600 bits per second:
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue); 
  
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);                      // wait for a second
}


Task: Controlling an LED with a photoresistor

Assembly: Taking the circuit from the previous task, we replaced the potentiometer with a photoresistor and 10 kΩ in series, and the analog input is connected to the node between the photoresistor and 10 kΩ resistor, as seen in Figure 2.

![IMG_6735](https://github.com/user-attachments/assets/72797c1f-916c-4567-945c-deb891e11e8b)

_Figure 2. Circuit with photoresistor, green LED, and 10 kΩ resistor_

Tests: First, we found the maximum and minimum analog values for the photoresistor by shining light and covering up the photoresistor. Then we used Code 2 from the previous task and added an if else statement that makes the LED turn on when the brightness on the photoresistor is below a certain level based on our minimum and maximum values. This can be seen in Code 3.

**Code 3. Photoresistor with LED**

void setup() {
  // initialize serial communication at 9600 bits per second:
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  

  if(sensorValue < 100) {
  delay(1);  // delay in between reads for stability
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(10); 
//run if true
} else{
  delay(1);  // delay in between reads for stability
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);
//run if false
}
}

Task: LED dimmer using PWM

Assembly: We used the same circuit with the potentiometer from the second task, so the same circuit seen in Figure 1, except we changed the pin connected to the LED to pin ~11 which is PWM capable. 

![IMG_6741](https://github.com/user-attachments/assets/bfbaaeed-a278-475c-a41b-dce8f5d10e96)
_Figure 3. Circuit with 330Ω resistor, green LED, and potentiometer, connected to the Oscilloscope to observe LED brightnesswhen potentiometer knob is turned_

Tests: We read the voltage value from the potentiometer and edited our code to have a map() function that includes high and low voltage values as seen in Code 4 below. We also added the analogwrite() function, which writes the mapped value to the ~11 LED pin. Finally, we connected the oscilloscope to the LED as shown in Figure 3 and observed what happens to the signal or oscilloscope graph and the LED brightness when we turn the potentiometer knob.

**Code 4. PWD with LED**

void setup() {
  // initialize serial communication at 9600 bits per second:
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue); 
  int mappedvalue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(11, mappedvalue);
  /*digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);                      // wait for a second
  */
}


# Results

Task: 

Task: 

Task: 

Task: 

# Discussion



# Conclusion














part 1 
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(10);                      // wait for a second
}





part 2
void setup() {
  // initialize serial communication at 9600 bits per second:
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue); 
  
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);                      // wait for a second
}




Part 3 code
void setup() {
  // initialize serial communication at 9600 bits per second:
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue);
  

  if(sensorValue < 100) {
  delay(1);  // delay in between reads for stability
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(1000);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(10); 
//run if true
} else{
  delay(1);  // delay in between reads for stability
  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);
//run if false
}
}




part 4
void setup() {
  // initialize serial communication at 9600 bits per second:
  pinMode(LED_BUILTIN, OUTPUT);
  Serial.begin(9600);
}

// the loop routine runs over and over again forever:
void loop() {
  // read the input on analog pin 0:
  int sensorValue = analogRead(A0);
  // print out the value you read:
  Serial.println(sensorValue); 
  int mappedvalue = map(sensorValue, 0, 1023, 0, 255);
  analogWrite(11, mappedvalue);
  /*digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)
  delay(sensorValue);                      // wait for a second
  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
  delay(sensorValue);                      // wait for a second
  */
}


