_All images used are not owned and are simply used as visual aids for the sake of better informing_

# Intro

We'll be covering a couple of basic components here and showing you how they work/how to control them. Fundamentally, there are two things you have to understand - voltage and current. You've probably encountered them is GCSE/A-Level already, but if you haven't here is a reminder after the tutorial (also if my voice is still gone).

## Voltage 

The charge difference between two points (difference in potential/electric field integrals for nerds). Think of it as a difference in height between two balls. The two balls are at different potentials and can both release that potential energy by falling. Now imagine these balls are just points in space and the height is the amount of charge (generally electrons) at that point. Similarly, water at a certain height can be thought of as a potential source.

![](https://cdn.sparkfun.com/assets/e/8/8/4/8/5113d1c3ce395fc87d000000.png) 

## Current

Whereas voltage was the difference in charge, a current is a flow of the charge in a certain direction (and area). Going back to the commonly used ball analogy, if there are many balls at a great height and a ramp is provided to a lower height (potential) the balls will roll down to the bottom. Similarly, electrons will flow to a point of lower voltage when a conductor is placed between the high and low voltage points. Electrons are negatively charged so flow from the negative to the positive on the supply. Unfortunately, somebody defined current as flowing from positive to negative. 

## Why Voltage and Current Matter

We need to supply a high enough voltage and a large enough current to certain devices for them to run. You probably encountered P = I*V at school. It's a simple fact, we need to supply enough *power* to things or they won't run. 

In order for most devices (Arduino, LIDAR, Motor, Ultrasonic detector etc.) to function a complete path must be made from the supply's positive terminal (battery, cell, wall socket) to the device and back to a low potential point, commonly referred to as *ground* (most for most supplies you can simply return the path to the negative terminal to have a "floating ground"). 

>We usually refer to ground as being at a potential of 0, or 0V. The Arduino requires a 5V input and has a few 5V and 3.3V outputs (but you can simply power it from a laptop). Arduinos don't usually require large amounts of current (100mA or so depending on what functions are being used). Motors are very current hungry.

![](https://www.teachengineering.org/content/cub_/lessons/cub_images/cub_electricity_lesson05_figure1.jpg)

That is the gist of it - but for a much better explanation look [online](https://learn.sparkfun.com/tutorials/voltage-current-resistance-and-ohms-law/all).

# Components
 
## LIDAR (Light Detection and Ranging if you want to be fancy)

Basically we have an infrared laser that shoots forward and a photodetector which captures how long the light takes to bounce off a surface and return. Simple as that - well maybe...

![](https://a.pololu-files.com/picture/0J149.1200.jpg?1072490e4e4bbd08443c814c561dcf2c)

The LIDAR has 3 terminals:
* Positive supply 
* Negative supply (ground)
* Signal

>The Signal terminal sends back a voltage level between what is supplied (5V) and ground. Depending on the distance in front of the LIDAR this voltage changes. 

For most components, it is useful to have a quick look at the [datasheet](https://www.pololu.com/file/0J85/gp2y0a21yk0f.pdf). See how it tells you the voltage and current requirements.
Other information that can be found here is:
* Operational distance
* Description of the device's internal (electronic) and external (mechanical) structure - with images. 
* The relationship between the distance and the voltage that is returned by the Signal terminal.

![](https://piccircuit.com/picture/sensor/GP2Y0A21YK0F_Distance.png)






