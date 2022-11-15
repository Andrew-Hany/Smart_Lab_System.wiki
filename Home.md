# Embedded Systems - Smart Lab System

Done By:
* Andrew Zaki
* Youssef Hussien
* Seif Ashraf
* Seif Aser

# Project Idea

We plan to introduce a smart lab monitoring system, "Smart Lab System". Our system copmrises of two main modules. Firstly, the security module which is responsiple mainly to allow/disallow the user from the entering the lab. The user enter his password and if he exceeds the maximum limit an alarm is issued. However, if the user is able to enter the lab successfully the second module is called. Secondly, lightining control module, which is responsiple to control the light in the lab. When the user enters the room, the system checks if the intensity of the current lightining is sufficent or not, in other words if we have sunlight illuminating the lab. If it is not, then the system opens the lights and keep it on for a certain period of time or as long as there is motion detected in the lab. However, if the timeout passes and there is no motion in the lab then the ligh control module closes off the lights. In a nutshell, our project aims on saving the lights in labs by checking if there is need to turn on the lights. Also, our system serves as an authentication to allow/disallow the user from entering the lab.

# Objective

# Components

## Software Components

* Keil uVision 5
* STM32CubeMX
* ArduinoBlue Application

## Hardware Components

<ol>
<li>
  <p>STM32 Nucleo-32: STM32L432KC </p>
  <p><img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic1.jpg" width="300"  /></p>
</li>
<li>
  <p>USB-to-TTL Module </p>
  <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic2.jpg" width="300"  />
</li>
<li>
   <p> PIR motion detection sensor</p>
   <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic3.jpg" width="300"  />
</li>
<li>
    <p>SSD1306 0.96 inch I2C OLED </p>
   <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic4.jpg" width="300"  />
</li>
<li>
  <p> Relay </p>
  <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic5.jpg" width="300"  />
</li>
<li>
    <p>LEDs </p>
   <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic6.jpg" width="300"  />
</li>
<li>
    <p> Light Sensor</p>
   <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic7.png" width="300"  />
</li>
<li>
    <p> Buzzer</p>
   <img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic8.png" width="300"  />
</li>
</ol>

## Data Sheets & Helping resources

<ol>
<li>
   <span>  USB-to-TTL Module </span>
  (<a href="https://components101.com/modules/pl2303-usb-to-ttl-serial-converter-module">Helping resources1</a>)
  (<a href="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic6.jpg">Helping resources2</a>)
</li>
<li>

  <span>  PIR motion detection sensor </span>
  (<a href="https://components101.com/sensors/hc-sr501-pir-sensor">datasheet</a>)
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
  (<a href="https://components101.com/wireless/hc-06-bluetooth-module-pinout-datasheet">datasheet</a>)
  (<a href="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/pic6.jpg">Helping resources</a>)
</li>

<li>
  <span>HC-06 wirless bluetooth module :</span> 
(<a href="https://components101.com/sensors/bh1750-ambient-light-sensor">Helping resources</a>)

</li>

</ol>

# Architecture
## Flow Chart for module 1

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/flowchart1.jpeg"  width="600"/>

## Flow Chart for module 2

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/flowchart2.jpeg"   width="600"/>

## Block diagram for the whole system

<img src="https://github.com/Andrew-Hany/Smart_Lab_Lystem/blob/main/Images/blockdiagram.jpeg"   width="1000"/>

***
