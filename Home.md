# Embedded Systems - Smart Lab System (SLS)

Done By:
* Andrew Zaki
* Seif Rady
* Youssef Hussien
* Seif Ashraf



# Background & Motivation
Saving energy reduces air and water pollution and conserves natural resources, which in turn creates a healthier living environment for people everywhere. Turning the lights off when you leave your room is necessary to help save electricity and lower your utility bills. Turning your lights off can help save energy and money. It can also help reduce carbon emission and other harmful greenhouse gases. Hence, turning off your lights is a simple way to help protect the environment and save the planet [Link1](https://www.google.com/search?q=why+to+save+eneregey&rlz=1C1GCEA_enEG997EG997&oq=why+to+save+eneregey+&aqs=chrome..69i57j0i22i30l9.159219j0j7&sourceid=chrome&ie=UTF-8), [Link2](https://www.astralenergyllc.com/5-essential-facts-about-turning-off-your-lights-to-save-energy/).

We noticed in our department, Computer Science and Computer Engineering department @The American University in Cairo that we do not have energy saving methods. All labs are 24/7 powered on unless someone turns them off. Another flaw we noticed was the security at the labs. Our labs are secure however, we thought if we can connect the authentication method available at our labs so that we can use this to save energy. 

# Project Idea

We plan to introduce an intelligent lab monitoring system, "Smart Lab System." Our system comprises two main modules. Firstly, the security module is responsible mainly for allowing/disallowing the user from entering the lab. The user enters his password through a keypad, and an alarm is issued if he exceeds the maximum number of wrong password entries. However, if the user enters the password successfully then he can enter the lab successfully and an electric relay strike opening the door for the user. The second module is the lighting control module, which is responsible for controlling the light in the lab, this module checks the current lightening in the lab. If there is no sufficent lightening and there is current movement in the lab then it turns on the light. However, if we do not have movement in the lab, i.e. there are no people in the lab or there is sufficient lighting then there is no need to turn on the lights and thus we turn them off saving energy.  

When the user enters the room, the system checks if the intensity of the current lightning is sufficient or not, in other words, if we have sunlight illuminating the lab. If it is not, the system opens the lights and keeps them on for a certain period or as long as motion is detected in the lab. However, if the timeout passes and there is no motion in the lab, the light control module closes off the lights. 
In a nutshell, our project aims to save the lights in labs by checking if there is a need to turn on the lights. Also, our system serves as authentication to allow/disallow the user from entering the lab.

# Requirements and Main Features

* Authenticate the user to allow or disallow him from entering the lab through a password entered through a keypad.
* Issue an alarm if the password is entered wrong three times an alarm is issued.
* Open the door if the user is able to enter the correct password. 
* Check current lightening intensity, whether the place is illuminated with sunlight or not.
* Turn on the light if it is dark and there is movement detected.
* Turn off the light when there is no movement detected or there is sunlight detected. 


# Components

## Software Components

| Software Name  | Details |
| ------------- | ------------- |
| Keil uVision 5  | The µVision IDE combines project management, run-time environment, build facilities, source code editing, and program debugging in a single powerful environment [Link.](https://www2.keil.com/mdk5/uvision/) |
| STM32CubeMX   | A graphical tool that allows a very easy configuration of STM32 microcontrollers and microprocessors [Link.](https://www.st.com/en/development-tools/stm32cubemx.html)  |


## Hardware Components
| Component Name  | Details | Image |
| ------------- | ------------- |  ------------- |
| STM32 Nucleo-32: STM32L432KC | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller [Link.](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic1.jpg" width="200"  /> |
| Pmod KYPD: 16-button Keypad  | The Pmod KYPD is a 16-button keypad arranged in a hexidecimal format (0-F). By digitally driving a column line to a logic low level and digitally reading each of the rows, users can determine which button is currently pressed. [Link.](https://digilent.com/shop/pmod-kypd-16-button-keypad/) | <img src="https://user-images.githubusercontent.com/51879475/204665421-b5450d56-9341-4cfe-acd7-973e7150073e.png" width="200"  /> |
| PIR motion detection sensor | PIR sensors allow you to sense motion, almost always used to detect whether a human has moved in or out of the sensors range [Link.](https://learn.adafruit.com/pir-passive-infrared-proximity-motion-sensor) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic3.jpg" width="200"  /> |
| LCD Module Display I2C 1602 QAPASS  | LCD screen can display 2-lines x 16-characters [Link.](hhttps://www.amazon.eg/-/en/Module-Shield-Backlight-Interface-Display/dp/B08PTS8RGC/ref=asc_df_B08PTS8RGC/?tag=egoshpadde-21&linkCode=df0&hvadid=544916735712&hvpos=&hvnetw=g&hvrand=16650696931466534274&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9112362&hvtargid=pla-1756481293645&th=1) | <img src="https://user-images.githubusercontent.com/51879475/204666353-9e42b77b-a8c2-4185-9b60-a02d6dbf96f5.png" width="200"  /> |
| Relay | A relay is an [electrically](https://en.wikipedia.org/wiki/Electric) operated [switch](https://en.wikipedia.org/wiki/Switch). It consists of a set of input terminals for a single or multiple control signals, and a set of operating contact terminals [Link.](https://www.puntoflotante.net/HOW-A-RELAY-WORKS-CONTROL-FROM-MICROCONTROLLER.htm#:~:text=A%20microcontroller%20can%20activate%20the,%2C%20in%20this%20case%2C%20RA0.) | <img src="https://user-images.githubusercontent.com/51879475/204666684-c9cdd329-4cbc-42e5-a5c1-a927b918fb88.png" width="200"  /> |
| LEDs  | A light-emitting diode (LED) is a semiconductor device that emits light when current flows through it. Electrons in the semiconductor recombine with electron holes, releasing energy in the form of photons [Link.](https://en.wikipedia.org/wiki/Light-emitting_diode) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic6.jpg" width="200"  /> |
| Photoresistor Sensor Module | Also known as light dependent resistors (LDR), are light sensitive devices most often used to indicate the presence or absence of light, or to measure the light intensity.[Link.](https://eepower.com/resistor-guide/resistor-types/photo-resistor/#) | <img src="https://user-images.githubusercontent.com/51879475/204666873-ccf70735-d90a-4e26-8dbc-bf2ad36cf6d7.png" width="200"  />|
| Buzzer| A buzzer or beeper is an audio signaling device, which may be mechanical, electromechanical, or piezoelectric.[Link](https://en.wikipedia.org/wiki/Buzzer) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic8.png" width="200"  /> |

## Data Sheets & Helping resources

<ol>

<li>
  <span>  PIR motion detection sensor </span>
  (<a href="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/DataSheets/MotionSensor.pdf">datasheet</a>)
  (<a href="https://components101.com/sensors/hc-sr501-pir-sensor">Helping resources</a>) 
</li>
<li>
  <span> LCD Module Display I2C 1602 QAPASS  </span>
  (<a href="https://datasheet4u.com/datasheet-pdf/CA/LCD-1602A/pdf.php?id=519148">Helping resources</a>)
</li>
<li>
   <span> Relay </span>
   (<a href="https://microcontrollerslab.com/5v-single-channel-relay-module-pinout-working-interfacing-applications-datasheet/">Helping resources</a>)
</li>
<li>
    <span> Photoresistor Sensor Module</span>
  (<a href="https://www.sunfounder.com/products/photoresistor-sensor-module">Helping resources</a>)
</li>
</ol>

# Architecture

We have two block diagrams, one for the security module and one for the lightening module incorporating both the whole system.
## Block diagram of the Security Module

<img src="https://user-images.githubusercontent.com/51879475/208502941-58257412-ef33-4c96-818b-e8237688bce1.png"   width="1000"/>

## Block diagram of the Lightening Module

<img src="https://user-images.githubusercontent.com/51879475/204672103-56191552-497c-425a-ba28-1137e4292d93.png"   width="1000"/>

## Flow Chart for module 1 (Lab Security)

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/flowchart1.jpeg"  width="600"/>

## Description of the flow chart for module 1:

1.	The system starts in a waiting state.
2.	Then, it intializes a counter of password trials to 0.
3.	A user enters a password on ArduinoBlue after connecting to HC-06 Bluetooth module.
4.	The password is sent to MCU via Bluetooth from the user's mobile phone.
5.	We check if the password is correct to open the door, and return to waiting state.
6.	 If password is incorrect:
 
	    ⦁      =>  Display Error Message.

	    ⦁      =>  Increment counter of password trials.

	    ⦁      =>  Check if password trial count is greater than 3, turn the buzzer on.

	    ⦁      =>  Check if password trial count is less than 3, return to the stage of entering password.

## Flow Chart for module 2 (Lightening control system)

<img src="https://user-images.githubusercontent.com/92097748/202000630-cf9503b3-b2c8-496b-8fcc-0b83117e3724.jpg"  width="600"/>

## Description of the flow chart for module 2:

1.	Start the system by checking motion using PIR motion detection sensor.
2.	If no motion detected, turn LEDs OFF if they were ON. 
3.	If motion detected, check light intensity in the room.
4.	If light intensity is High, keep LEDs OFF.
5.	If light intensity is low, turn lights ON.
6.	Initialize timer for 30 minutes, to keep LEDs ON.
7.	After 30 minutes, start the system again by checking motion then the previously mentioned steps. 

# First Milestone Outcomes

In the first milestone we were able to construct the security module except for the LCD part that we will continue working on in the next sprint. Also, we were able to complete the lightening module in its entirety. In the next sprint we will continue working on the missing deliverables and will try to make the system work using interrupts instead of polling. We will also make the relay work on a real door instead of only sending an electric strike without real output to test it on which we are doing in this sprint only for demo purposes.

Below are two images showing the two modules of the system (Security and Lightening) that we finished in this sprint.
<br></br>

Lightening Module Connections
<br></br>

<img src="https://user-images.githubusercontent.com/51879475/204672781-25ef3611-4dab-4a4a-bd1d-dba416c54ce4.png"  width="600"/>

Security Module Connections 
<br></br>
<img src="https://user-images.githubusercontent.com/51879475/204673026-42bee2c4-0557-4bbd-b5f4-47db9139fc84.png"  width="600"/>



# Final Project Connections
## Final Security module connections
<img src="https://user-images.githubusercontent.com/51879475/208463721-6b589f31-5d8e-4296-8830-fe0c09a2a560.jpeg"  width="600"/>

## Final lightening control system connections
<img src="https://user-images.githubusercontent.com/51879475/208480040-35afd95b-4cbe-42d5-ae95-2ed499e18a5f.png"  width="600"/>



# Project Demos

## Lightening Control System Demo (Light Setup)
[![Lightening Module Light Setup](https://user-images.githubusercontent.com/51879475/208482782-ad396d0b-b8a3-4830-aea3-e17dc5e2a6ff.png)](https://youtu.be/63N0Faf06Qw)

## Lightening Control System Demo (Dark room)

[![Lightening Module](https://user-images.githubusercontent.com/51879475/208477622-967550ef-3c1a-43bc-8c5b-450f158bfec6.png)](https://youtu.be/1XSapxhTxU0)

## Security module Demo
[![Lightening Module](https://user-images.githubusercontent.com/51879475/208482515-44286241-3ed0-4575-b41e-985ddcb90f90.png)](https://youtu.be/Yk4lhI8Cy_Y)


# Code tutorial
## Security module code walk-through
### KeyPad
Here is how to connect it to your MCU
![image](https://user-images.githubusercontent.com/61450720/208615509-4c42445b-54f4-4c1a-bd59-b74e66243d49.png)

in order to be able to detect which key to be pressed, you need to make 4 GPIO,s output to drive the columns and 4 GPIO inputs to check which row was chosen by the user. so you need to initialize all columns by low voltage at first and then drive one column at a time with high voltage and keep interesting 
![image](https://user-images.githubusercontent.com/61450720/208615723-16a5f4de-3a38-4134-98cc-8e17a5e10da3.png)
#### Part of Read character function
As as you can see in the first part I driver column 1 to check if the user has pressed any of this columns buttons and do the same to other columns (check code)
![image](https://user-images.githubusercontent.com/61450720/208616856-b4cf19a0-e906-48c9-b834-6be7751a5ce8.png)

### LCD
First of all here is how to connect the LCD 16x2, you will need 7 GPIO's pins in the 4 pins mode: Data pin4-pin7, en, RS, RW. you need to connect both grounds and VCC to the ground and 3.3v. Moreover, you need to connect contrast control to 3.3v (and in case you need to control the contrast, you may use potentiometer)
![LCD16x2 Pins](https://user-images.githubusercontent.com/61450720/208611523-a7c17a5d-b766-4765-8d51-65620a8c0c15.png)
#### Send to LCD
This function send 8 bits only

![image](https://user-images.githubusercontent.com/61450720/208612844-7500a2cf-2dab-4f31-ac62-ef00eae71388.png)
#### LCD send command and data 
in order to differentiate whether it is data or not, RS should be 1 while sending data and zero while sending command
![image](https://user-images.githubusercontent.com/61450720/208613590-f4e27012-04a9-4a50-baa1-79aefc7e08ff.png)
#### clear and put cursor
in order to clear, you just send a command=0x01 and in order to specify where to put the cursor, you may notice that each combination uses different command
![image](https://user-images.githubusercontent.com/61450720/208614087-eb68c9b2-50e4-47f6-a487-34a2a3706721.png)
#### initialize the LCD
as we are using the 4 bit mode, so we need to initialize this mode first and then initialize the display a you can see, it is just sending some commands in row
![image](https://user-images.githubusercontent.com/61450720/208614590-b4d1b6f7-e02d-4144-92f3-8f281859b488.png)
### Relay
Here is the pinout for the relay, all you need to do to connect VCC and GND with VCC and GND and connect signal pin with GPIO output. 

![5V-single-channel-relay-module-pinout-diagram](https://user-images.githubusercontent.com/61450720/208617265-febd9a09-4b5b-4b65-a258-259b3fbfd5d0.jpg)
### Active buzzer
in order to use the active buzzer you need to configure the timer and change the prescaler to change the frequency

![image](https://user-images.githubusercontent.com/61450720/208617853-7ccc2534-ac31-42c8-9915-9004fc123739.png)

## Lightning control module code walk-through
Here is the pinout for the Lighting resistor module

![LDR-Sensor-Module-Hardware-Overview](https://user-images.githubusercontent.com/61450720/208618689-c7d39951-ecda-41f2-ab48-69cf575adc95.jpg)

Here is the pinout for the PIR sensor

![Motion-sensor-connection](https://user-images.githubusercontent.com/61450720/208618940-14da2cb0-ef84-4265-8f9c-a86b861fe0b1.png)

In order to be able to use the light resistor, we need ADC input. Moreover, PIR need GPIO input. 

![image](https://user-images.githubusercontent.com/61450720/208618154-ccaa296e-820f-4701-aa03-79482b95d720.png)
![image](https://user-images.githubusercontent.com/61450720/208618014-77fbe33f-a4cc-4a82-9f83-d6f406c72085.png)

# Limitations
Limitations

Security Module Limitations:

- We were not able to use the RFID sensor to use the user ID card as authentication method.
- We were not able to connect to the authenitcation module to an online database of users as we faced problems with the WiFi module. Instead of that, we tested the security module on a local database of user IDs and their respective passwords.

Lightening Module Limitations

- The resistor sensor is not of high accuracy and can be substituted with better sensors such as Ambient light sensors. 
Time Constraints Limitations: 
- Due to the time constraints posed by the semester, we were not able to integrate the above limitations in our project.
# Future Work
Some potential features that could be included in our system might include:
<ul>
<li> Remote access: The system could be accessed and controlled remotely using a smartphone app or web interface, allowing users to monitor and control the system from anywhere with an internet connection.

<li> Motion detection: The PIR sensor could be used to detect movement and trigger additional alerts or other actions (such as activating cameras or turning on lights).

<li> Security access control: The system could include a a finger print or other type of access control device such as RFID that allows users to enter a the lab through their fingerprints or using their IDs.

<li> LCD display: The LCD display could be used to display information about the system (such as the current time, security status, or light level).
</ul>

# Conclusion

In conclusion, the "Smart Lab System" is an intelligent monitoring system that is designed to improve security and turn off lights when not needed in laboratories. The system consists of two main modules: a security module and a lighting control module. The security module is responsible for verifying the user's password and allowing or denying access to the lab, while the lighting control module is responsible for turning the lights on or off based on the level of ambient light in the lab and the presence of motion. The goal of the system is to minimize electricity waste in the labs by only turning on the lights when necessary and to ensure the security of the lab by allowing validated users.


# Slides
<a  href="https://docs.google.com/presentation/d/1rVD_XjUft_Yuvk1VKmTtUG_57Ld8dP1usq8P8Bi_Oiw/edit#slide=id.g18da42d0d16_0_14"> Proposal Slides</a>
<br></br>
<a  href="https://docs.google.com/presentation/d/1cUk5VqtMSJAH1yEN_lDx_qgr3SoCK0dqWozv5HfQhyI/edit?usp=sharing"> First Milestone Slides</a>
<br></br>
<a  href="https://docs.google.com/presentation/d/1i4Dl1XnJGslQbzZDDKrjTf26s6Z9c1DvQZlwQM1C1VM/edit?usp=sharing"> Final Milestone Slides</a>


***
# References
Note, All references are linked in hyperlinks.