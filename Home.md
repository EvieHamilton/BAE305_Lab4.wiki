Welcome to the BAE305_Lab4 wiki!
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

# Lab 4 – 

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