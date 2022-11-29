# Embedded Systems - Smart Lab System

Done By:
* Andrew Zaki
* Seif Rady
* Youssef Hussien
* Seif Ashraf


# Motivation
Saving energy reduces air and water pollution and conserves natural resources, which in turn creates a healthier living environment for people everywhere. Turning the lights off when you leave your room is necessary to help save electricity and lower your utility bills. Turning your lights off can help save energy and money. It can also help reduce carbon emission and other harmful greenhouse gases. Hence, turning off your lights is a simple way to help protect the environment and save the planet [Link1](https://www.google.com/search?q=why+to+save+eneregey&rlz=1C1GCEA_enEG997EG997&oq=why+to+save+eneregey+&aqs=chrome..69i57j0i22i30l9.159219j0j7&sourceid=chrome&ie=UTF-8), [Link2](https://www.astralenergyllc.com/5-essential-facts-about-turning-off-your-lights-to-save-energy/).

We noticed in our department, Computer Science and Computer Engineering department @The American University in Cairo that we do not have energy saving methods. All labs are 24/7 powered on unless someone turns them off. Another flaw we noticed was the security at the labs. Our labs are secure however, we thought if we can connect the authentication method available at our labs so that we can use this to save energy. 

# Project Idea

We plan to introduce an intelligent lab monitoring system, "Smart Lab System." Our system comprises two main modules. Firstly, the security module is responsible mainly for allowing/disallowing the user from entering the lab. The user enters his password through a keypad, and an alarm is issued if he exceeds the maximum number of wrong password entries. However, if the user enters the password successfully then he can enter the lab successfully and an electric relay strike opening the door for the user. The second module is the lighting control module, which is responsible for controlling the light in the lab, this module checks the current lightening in the lab. If there is no sufficent lightening and there is current movement in the lab then it turns on the light. However, if we do not have movement in the lab, i.e. there are no people in the lab or there is sufficient lighting then there is no need to turn on the lights and thus we turn them off saving energy.  

When the user enters the room, the system checks if the intensity of the current lightning is sufficient or not, in other words, if we have sunlight illuminating the lab. If it is not, the system opens the lights and keeps them on for a certain period or as long as motion is detected in the lab. However, if the timeout passes and there is no motion in the lab, the light control module closes off the lights. 
In a nutshell, our project aims to save the lights in labs by checking if there is a need to turn on the lights. Also, our system serves as authentication to allow/disallow the user from entering the lab.

# Main Features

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
| ArduinoBlue | ArduinoBlue is an easy to use iOS/Android application that allows Arduino control over bluetooth [Link.](https://sites.google.com/stonybrook.edu/arduinoble/)  |

## Hardware Components
| Component Name  | Details | Image |
| ------------- | ------------- |  ------------- |
| STM32 Nucleo-32: STM32L432KC | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller [Link.](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic1.jpg" width="200"  /> |
| USB-to-TTL Module  | It's a small USB to TTL serial tool, using the PL2303 chip. You can use it to connect some serial device to your PC via USB port [Link.](https://store.fut-electronics.com/products/usb-to-ttl-module-pl2303) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic2.jpg" width="200"  /> |
| PIR motion detection sensor | PIR sensors allow you to sense motion, almost always used to detect whether a human has moved in or out of the sensors range [Link.](https://learn.adafruit.com/pir-passive-infrared-proximity-motion-sensor) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic3.jpg" width="200"  /> |
| SSD1306 0.96 inch I2C OLED  | OLED Module for showing graphical & textual information directly on your micro-controller projects [Link.](https://www.amazon.com/UCTRONICS-SSD1306-Self-Luminous-Display-Raspberry/dp/B072Q2X2LL) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic4.jpg" width="200"  /> |
| Relay | A relay is an [electrically](https://en.wikipedia.org/wiki/Electric) operated [switch](https://en.wikipedia.org/wiki/Switch). It consists of a set of input terminals for a single or multiple control signals, and a set of operating contact terminals [Link.](https://www.puntoflotante.net/HOW-A-RELAY-WORKS-CONTROL-FROM-MICROCONTROLLER.htm#:~:text=A%20microcontroller%20can%20activate%20the,%2C%20in%20this%20case%2C%20RA0.) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic5.jpg" width="200"  /> |
| LEDs  | A light-emitting diode (LED) is a semiconductor device that emits light when current flows through it. Electrons in the semiconductor recombine with electron holes, releasing energy in the form of photons [Link.](https://en.wikipedia.org/wiki/Light-emitting_diode) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic6.jpg" width="200"  /> |
| Light Sensor  | A light sensor is a photoelectric device that converts light energy (photons) detected to electrical energy (electrons)[Link.](https://www.seeedstudio.com/blog/2020/01/08/what-is-a-light-sensor-types-uses-arduino-guide/) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic7.png" width="200"  />|
| Buzzer| A buzzer or beeper is an audio signaling device, which may be mechanical, electromechanical, or piezoelectric.[Link](https://en.wikipedia.org/wiki/Buzzer) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic8.png" width="200"  /> |
| HC-06 wirless bluetooth module | HM-06 is a Bluetooth module designed for establishing short range wireless data communication between two microcontrollers or systems. The module works on Bluetooth 2.0 communication protocol and it can only act as a slave device [Link.](https://components101.com/wireless/hc-06-bluetooth-module-pinout-datasheet) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic9.png" width="200"  /> |
## Data Sheets & Helping resources

<ol>
<li>
   <span>  USB-to-TTL Module </span>
  (<a href="https://components101.com/modules/pl2303-usb-to-ttl-serial-converter-module">Helping resources1</a>)
  (<a href="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Helping_resources/bluetooth_module.pdf">Helping resources2</a>)
</li>
<li>
  <span>  PIR motion detection sensor </span>
  (<a href="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/DataSheets/MotionSensor.pdf">datasheet</a>)
  (<a href="https://components101.com/sensors/hc-sr501-pir-sensor">Helping resources</a>) 
</li>
<li>
  <span> SSD1306 0.96 inch I2C OLED </span>
  (<a href="https://components101.com/displays/oled-display-ssd1306">Helping resources</a>)
</li>
<li>
   <span> Relay </span>
   (<a href="https://microcontrollerslab.com/5v-single-channel-relay-module-pinout-working-interfacing-applications-datasheet/">Helping resources</a>)
</li>
<li>
    <span> Light Sensor</span>
  (<a href="https://components101.com/sensors/bh1750-ambient-light-sensor">Helping resources</a>)
</li>
<li>
  <span>HC-06 wirless bluetooth module :</span> 
 (<a href="https://components101.com/wireless/hc-06-bluetooth-module-pinout-datasheet">Helping resources1</a>)
 (<a href="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Helping_resources/bluetooth_module.pdf">Helping resources2</a>)
</li>
</ol>

# Architecture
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

![module2](https://user-images.githubusercontent.com/92097748/202000630-cf9503b3-b2c8-496b-8fcc-0b83117e3724.jpg)


## Description of the flow chart for module 2:

1.	Start the system by checking motion using PIR motion detection sensor.
2.	If no motion detected, turn LEDs OFF if they were ON. 
3.	If motion detected, check light intensity in the room.
4.	If light intensity is High, keep LEDs OFF.
5.	If light intensity is low, turn lights ON.
6.	Initialize timer for 30 minutes, to keep LEDs ON.
7.	After 30 minutes, start the system again by checking motion then the previously mentioned steps. 


## Block diagram for the whole system

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/blockdiagram.jpeg"   width="1000"/>

# Slides
<a  href="https://docs.google.com/presentation/d/1rVD_XjUft_Yuvk1VKmTtUG_57Ld8dP1usq8P8Bi_Oiw/edit#slide=id.g18da42d0d16_0_14"> Proposal Slides</a>

***

Note, All references are linked in hyperlinks.