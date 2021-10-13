_All images used are not owned and are simply used as visual aids for the sake of better informing_

# Intro Info

We'll be covering a couple of basic components here. There are many different components that go into robotics and all of them work in different ways. So this is a little intro of how to take a component and learn how to use it. Also, I'll go through a couple of other components and tell you what they are used for. But first, a *hopefully* quick info dump.

## Voltage 

Fundamentally, there are two things you have to understand - voltage and current. You've probably encountered them is GCSE/A-Level already, but if you haven't here is a reminder after the tutorial (also if my voice is still gone).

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

## The Arduino

**What is an Arduino?**

It is a microcontroller. That is a much simpler and smaller computer (compared to your laptop for example) which can perform a limited amount of tasks such as:
* A number of communication protocols.
* Digital and Analogue input reading.
* Digital and PWM outputs. 
* Timers
* And much more...

>PWM is pulse width modulation. It uses short bursts of on and off to mimic analogue signals with a digital one. More info can be found [here](https://learn.sparkfun.com/tutorials/pulse-width-modulation/all)

With all these things we can control a number of different components. Think of the Arduino as the 'brain' of the robot deciding what moves where and when.

![](https://www.robomart.com/blog/wp-content/uploads/2015/07/Arduino_Components_layout-1024x675.png)
 
If you look closer at the Arduino (or the image above), you can see lots of smaller complex components on the board (resistors, capacitors, regulators, oscillators etc.). The main important parts are the large rectangular block which is the actual microcontroller chip and the ports. All the ports on the Arduino are labelled and can be identified in the above diagram. If you need to find out what does what either ask me <3 or google if I'm too intimidating. 

>The PWM pins are the ones with the ~ before the pin number.

We upload code onto the Arduino to run and perform a certain number of tasks. Arduino code is separated into two sections:
* setup() - which executes once at the start when the Arduino is turned on.
* loop() - which repeats constantly executing the code inside of it.

## LIDAR (Light Detection and Ranging if you want to be fancy)

Basically we have an infrared laser that shoots forward and a photodetector which captures how long the light takes to bounce off a surface and return. Simple as that - well maybe...

![](https://a.pololu-files.com/picture/0J149.1200.jpg?1072490e4e4bbd08443c814c561dcf2c)

The LIDAR has 3 terminals:
* Positive supply (Red wire coming out from the LIDAR)
* Negative supply (ground - Black wire coming out of the LIDAR)
* Output Signal (Yellow wire coming out of the LIDAR)

>The Output Signal terminal sends back a voltage level between what is supplied (5V) and ground. Depending on the distance in front of the LIDAR this voltage changes. 

For most components, it is useful to have a quick look at the [datasheet](https://www.pololu.com/file/0J85/gp2y0a21yk0f.pdf). This lets you learn how the component works and how to use it. Example code can usually be found online also <3. See how it tells you the voltage and current requirements.
Other information that can be found here is:
* Operational distance
* Description of the device's internal (electronic) and external (mechanical) structure - with images. 
* The relationship between the distance and the voltage that is returned by the Signal terminal.

![](https://piccircuit.com/picture/sensor/GP2Y0A21YK0F_Distance.png)

This is a tricky relationship as we do not have a direct relationship between the distance and the voltage signal. But let's give it a shot because you're probably bored af right now.

### Step 0 - We need to install the [Arduino IDE](https://www.arduino.cc/en/Guide/windows)

This lets you write, build and upload code onto the Arduino.

### Step 1

Plugin your LIDAR detector into the Arduino with the following connections:

* Plug the LIDAR ground into any of the ground ports in the Arduino.
* Plug the LIDAR positive supply into the Arduino 5V output.
* Plug the Signal wire into one of the Analogue Input Ports (numbered A0-A5)

### Step 2

Open up the Arduino IDE and create a new sketch:
* In the {} brackets of the setup() function put the following statement.

```c++
Serial.begin(9600);
```
>This will begin communication via serial with your PC when the Arduino starts up. The 9600 is the frequency at which the communication occurs.

* In the {} brackets of the loop() function declare a variable. Then use the analogRead() function to read the Signal line and write it to that variable. Remember to put the pin you used (A0-A5) in the brackets of analogRead. (If you don't know what anything in this bullet point means ask/see the [c++](https://github.com/Robosoc-Southampton/Tutorials/wiki/CPP-cheat-sheet) and [Arduino](https://github.com/Robosoc-Southampton/Tutorials/wiki/Arduino-cheat-sheet) cheat sheets.

* Then put the following statement:

```c++
Serial.println();
```
Put the variable name you declared earlier in the brackets of the above function. This prints out to the computer the LIDAR signal value. You can also put another one of these functions to print whatever you want (as long as it is in brackets), for example,

```c++
Serial.println("Sup Earth");
```

* You might also want to put in a delay to prevent you from being spammed with numbers from the Arduino.

```c++
delay();
```
Put the number of milliseconds you want to wait for between each reading in the brackets of the above function.

### Step 3

* Plug the Arduino into a USB port on your laptop. 

* Go to Tools -> Port, and choose one of the COM ports which should be available (this is the USB port where the Arduino is plugged in).

* Press the arrow at the top left of the IDE to upload your code.

* Go to Tools -> Serial Monitor to observe the output

**And voilà, that is how you use a LIDAR.**

>If you want to do extra stuff, try and use the graph for the LIDAR and some maths to make an actual distance be printed from the Arduino. Don't worry, it's quite difficult to do exactly so just estimate.

## [Servo  Motors](https://www.youtube.com/watch?v=MCYJAyIXBdA)

For this one just open up the Servo example in the Arduino IDE. Have a go and plug in the power and ground (red and black). Then plug the signal wire into Pin 9. Upload the example code and see what happens. Then change some numbers and try and work out what is happening (if you don't know ask me 👍 ). 

![](https://a.pololu-files.com/picture/0J4341.1200.jpg?5b92aec39c34c9bd6cf6d0293c98612b)

## Other More Fun Stuff

Depending on time I'll try and explain a number of commonly used components. Honestly, there are so many components if you want something just ask and I/google can always give you an answer. There is also example code which lets you run various components in the IDE itself (File -> Examples).

* Motor Controllers

![](http://cdn1.bigcommerce.com/server800/a8995/products/205/images/412/L298StepperController__79861.1342485907.1280.1280.jpg)

![](https://www.robot-electronics.co.uk/images/md25connection.jpg)

* [Stepper Motors](https://www.youtube.com/watch?v=CCgI4R1TEzI)

![](https://www.omc-stepperonline.com/image/cache/catalog/stepper-motor/34/nema-34-cnc-stepper-motor-707nm-1001ozin-86x86x98mm-8-wires-147-1000x1000.jpg)

* Geared Drive Motors

![](https://www.wiltronics.com.au/wp-content/uploads/images/make-and-create/gear-motor-dc-toy-car-wheel-arduino.jpg)

![](https://www.robotshop.com/media/files/images/drive-system-12-volt.jpg)

* Ultrasonic Rangers

![](https://www.bananarobotics.com/shop/image/cache/data/sku/BR/0/1/0/0/2/BR010020-HC-SR04-Ultrasonic-Distance-Sensor-Module/HC-SR04-Ultrasonic-Distance-Sensor-Module-600x600.png)

* Bluetooth Boards

![](https://www.davidgouveia.net/wp-content/uploads/2014/06/hc06.jpg)

### And many, many, many, more...


