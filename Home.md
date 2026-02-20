# Laboratory Report for Lab 4 of BAE305 Spring 2026

# Lab 4 – The Brain: Microcontrollers

By: Evie Hamilton and Cami Morgan

Submitted February 22, 2026

# Introduction

The goal of this lab is to learn the basics of using microcontrollers. We used the Arduino IDE software to program and control the blinking of an LED, the LED brightness with a potentiometer, the LED brightness with a photoresistor, and the brightness with pulse width modulation (PWM). We learned that there are multiple ways to use microcontrollers to do a task depending on your situation. We also became more familiar with PWM, how it works, and how it looks on the oscilloscope. 

# Materials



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

Assembly: 

Tests:

Task: LED dimmer using PWM

Assembly: 

Tests:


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






# Laboratory Report for Lab 4 of BAE305 Spring 2026

# Lab 4 – The Brain: Microcontrollers

By: Evie Hamilton and Cami Morgan

Submitted February 23, 2026

# Introduction

# Materials

# Methods

Task: 

Assembly: 

Tests:

# Results

Task:

# Discussion

Discussion Question 1: 

# Conclusion