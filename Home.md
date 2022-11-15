# Embedded Systems - Smart Lab System

Done By:
* Andrew Zaki
* Youssef Hussien
* Seif Ashraf
* Seif Aser

# Project Idea

We plan to introduce an intelligent lab monitoring system, "Smart Lab System." Our system comprises two main modules. Firstly, the security module is responsible mainly for allowing/disallowing the user from entering the lab. The user enters his password, and an alarm is issued if he exceeds the maximum limit. However, if the user can enter the lab successfully, the second module is the second lighting control module, which is responsible for controlling the light in the lab. When the user enters the room, the system checks if the intensity of the current lightning is sufficient or not, in other words, if we have sunlight illuminating the lab. If it is not, the system opens the lights and keeps them on for a certain period or as long as motion is detected in the lab. However, if the timeout passes and there is no motion in the lab, the light control module closes off the lights. 
In a nutshell, our project aims to save the lights in labs by checking if there is a need to turn on the lights. Also, our system serves as authentication to allow/disallow the user from entering the lab.


# Objective

# Components

## Software Components

| Software Name  | Details |
| ------------- | ------------- |
| Keil uVision 5  | The µVision IDE combines project management, run-time environment, build facilities, source code editing, and program debugging in a single powerful environment [Link.](https://www2.keil.com/mdk5/uvision/) |
| STM32CubeMX   | A graphical tool that allows a very easy configuration of STM32 microcontrollers and microprocessors [Link.](https://www.st.com/en/development-tools/stm32cubemx.html)  |
| ArduinoBlue | ArduinoBlue is an easy to use iOS/Android application that allows Arduino control over bluetooth [Link.](https://sites.google.com/stonybrook.edu/arduinoble/)  |

## Hardware Components
| Software Name  | Details | Image |
| ------------- | ------------- |  ------------- |
| STM32 Nucleo-32: STM32L432KC | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic1.jpg" width="75"  /> |
| USB-to-TTL Module  | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic2.jpg" width="75"  /> |
| PIR motion detection sensor | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic3.jpg" width="75"  /> |
| SSD1306 0.96 inch I2C OLED  | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic4.jpg" width="75"  /> |
| Relay | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic5.jpg" width="75"  /> |
| LEDs  | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic6.jpg" width="75"  /> |
| Light Sensor  | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic7.png" width="300"  />|
| Buzzer| The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic8.png" width="75"  /> |
| HC-06 wirless bluetooth module | The STM32 Nucleo-32 board provides an affordable and flexible way for users to try out new concepts and build prototypes by choosing from the various combinations of performance and power consumption features, provided by the STM32 microcontroller. [Link](https://www.st.com/en/evaluation-tools/nucleo-l432kc.html) | <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic9.png" width="75"  /> |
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
## Flow Chart for module 1

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/flowchart1.jpeg"  width="600"/>

## Flow Chart for module 2

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/flowchart2.jpeg"   width="600"/>

## Block diagram for the whole system

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/blockdiagram.jpeg"   width="1000"/>

# Slides
<a  href="https://docs.google.com/presentation/d/1rVD_XjUft_Yuvk1VKmTtUG_57Ld8dP1usq8P8Bi_Oiw/edit#slide=id.g18da42d0d16_0_14">proposal Slides</a>

***
