# Introduction

We'll be using some code I've written to simplify controlling the robot. You can grab [the code](https://github.com/Robosoc-Southampton/Tutorials/blob/master/tutorials/week%201/robots.ino) from this repository. (Just copy and paste that into a new Arduino sketch.)

The code provides some functions to use, listed [below](#helper-functions).

Don't worry if there's anything here you don't know how to do. It's deliberately vague about some of the details so just ask and we'll help you out. If you're looking from home, google is your friend. Just try not to ask anything specific about the functions I've written (e.g. "how to use setSpeeds"), but instead C++ related (like "how to call a function in C++").

# Contents

* [Helper functions](#helper-functions)
* [Starting to drive](#starting-to-drive)
* [Moving the tail](#moving-the-tail)
* [Reading a distance](#reading-a-distance)
* [Challenges](#challenges)

# Helper functions

#### `setLeftSpeed`, `setRightSpeed`, `setSpeeds`

These functions control the speeds of the driving motors on the robot. The speed should be between `-255` and `255` inclusive.

Example usage:

```c++
setLeftSpeed(255);
setRightSpeed(-128);
setSpeeds(128, 128);
```

#### `setTailAngle`

This function lets you set the angle of the "tail" on the back of the robot. You pass an angle in degrees (`0`-`180` inclusive).

Example usage:

```c++
setTailAngle(170);
setTailAngle(0);
```

#### `readDistance`

This function reads the distance in centimetres using the ultrasonic sensor and returns it.

Example usage:

```c++
int distance = readDistance();
```

# Starting to drive

Let's get some movement going. Spinning on the spot is a nice way to start so you don't accidentally drive off a table.

To spin on the spot, you want one wheel going forward and one going backwards, at the same speed.

To do this, use the motor speed functions (e.g. `setSpeeds`). You'll want to put it in either `setup` or `loop` as all the instructions you write in your code need to go in a function.

# Moving the tail

Hopefully you've got the robot moving now. Time to move the tail.

Try moving the tail back and forth between two positions, say `60` and `120` degrees, using `setTailAngle`. You'll need to wait some time between setting the angles so the servo has a chance to get to the angle you tell it to go to. You can use a built-in Arduino function called `delay` that waits for a specified number of milliseconds.

As an example,

```c++
setTailAngle(60); // move the tail to 60 degrees
delay(1000); // wait for a second
setTailAngle(120); // move the tail to 120 degrees
```

If it's not already, try to get it moving back and forth forever.

> Hint: don't just copy and paste the code you've got a load of times, there's a better way.

# Reading a distance

Now you've driven and moved the tail, let's read a distance using the ultrasonic sensor on the front.

Use the `readDistance` function and print the distance using `Serial.println`.

If you're up for a challenge, try reacting to the distance in some way. For example, drive forwards until the distance is less than 50cm, or make the tail move based on the distance being read.

# Challenges