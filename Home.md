# Laboratory Report for Lab 4 of BAE305 Spring 2026

# Lab 4 – The Brain: Microcontrollers

By: Evie Hamilton and Cami Morgan

Submitted February 23, 2026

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

Assembly: After attaching our breadboard and RedBoard to the base from our SparkFun kit, we connected the RedBoard to one of our computers and opened the Arduino IDE. Then we selected the Arduino UNO board and the corresponding COM port on our computer. For our circuit we connected a 330Ω resistor and a green LED in series to pin 13 on the RedBoard and to ground. 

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
_Figure 3. Circuit with 330Ω resistor, green LED, and potentiometer, connected to the Oscilloscope to observe LED brightness when potentiometer knob is turned_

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

Task: Blinking an LED

For this task, we opened the premade Blink program in Arduino IDE to use to control the blinking of the LED. After observing what happened, we noticed the LED was blinking with a delay. This is due to the value 1000 contained within our delay() functions within Code 1 above. After we changed the delay values after providing high and low voltages to the circuit to be 10 and 1000 respectively, we observed constant illumination from the LED. This was only observed, however, as the LED did turn off for a very short period of time which was almost undetectable by the human eye.

Task: Controlling an LED with a potentiometer

We ran the code from the premade Analog Read Serial on Arduino IDE for our circuit. We inserted some code from the previous task, which is the blink LED code. Arduino IDE outputted the current Baud Rate with the circuit. In our code for this task, we adjusted the blinking time of the LED to be the value on the potentiometer. This meant that when we turned the knob, the speed of the LED blinking would change in result. 

Task: Controlling an LED with a photoresistor

After adding an if else statement to the previous task's code allowed us to tell the LED to turn on only when the photoresistor is below a small value, essentially creating a flashlight. We were able to do this by testing the maximum and minimum values the photoresistor would pick up and then output to us from our code. We tested this by covering the photoresistor with a sweatshirt sleeve (for minimum values) and shining a flashlight directly onto the photoresistor (for maximum values). 

![IMG_4](https://github.com/user-attachments/assets/7752ca1a-afea-4e86-8087-889b5a5a1269)

_Figure 4. Covering the photoresistor to obtain a minimum value for our "flashlight"_

Task: LED dimmer using PWM

This task required us to connect the oscilloscope to the circuit, shown in Figure 3 above. We also reintroduced the potentiometer to the circuit, reusing the circuit from part 2 of the lab. As we moved the potentiometer, it increased the length of the maximum and minimum voltage values on the oscilloscope, and created a smooth dimmer switch for the LED.

![IMG_5](https://github.com/user-attachments/assets/182741a0-3845-4c1d-85d0-ee53071725f5)

_Figure 5. Oscilloscope depiction of the circuit with the LED and potentiometer_

# Discussion

Discussion Question 1: Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated. What is the value of your delay now? What field may this “persistence of vision” play a greater role in?

The values for our delay were 1000 and 10 for the high and low voltages, respectively. Though the low voltage delay time was not 0, it appeared to us as though the LED was constantly illuminated without ever turning off. We can see through the code that this is not true, but there is a "persistence of vision" (which is an optical illusion where the visual perception of an object does not stop even though that light is not entering the eye anymore). Our eyes cannot tell that the LED is still blinking due to the extremely small amount of time in between blinks. 

Discussion Question 2: What is the difference between an analog and a digital signal? In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal? What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?

The difference between an analog and digital signal is that an analog signal is smooth and continuous, and a digital signal is discrete and does not vary smoothly with time. Some examples of an analog signal are microwaves, speakers, watches, and clocks. The two states which can be conveyed by a digital signal are On and Off. As we move the potentiometer to control the LED blinking time, the Serial Monitor Refresh rate does not change. 

Discussion Question 3: Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?

No, the LED does not turn on immediately after blocking the light, nor does it turn off immediately after removing the object from the light. This is due to the Serial Monitor Refresh rate. In our code, we have Serial.begin(9600);, which is the speed of data transmission in bits per second (bps). This dictates how often the circuit will reread input values to determine the actions of the circuit. There is a slight lag between removing the source from the light and the corresponding action from the LED (as well as when providing the source with light).

Discussion Question 4: Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.

The oscilloscope displayed a square wave, with essentially two voltage values observed (high and low). The length for which these voltage values were experienced changed as the potentiometer dial was moved. In addition, the LED would gradually brighten or dim depending on the direction the potentiometer was turned.

# Conclusion

From this lab, we learned the basics of using microcontrollers, utilizing both a potentiometer and a photoresistor to control the light output of our LED. We learned to troubleshoot premade code from Arduino IDE to function the specific ways we wanted it to for this lab. We learned about how certain lines of code affected the physical circuit as we changed the code from task to task. In addition, this lab also allowed us to become even more proficient at building physical circuits based on written descriptions and given schematics. The most important takeaways for this lab were learning how the circuit changed according to the specific code we ran from Arduino IDE, as well as 





