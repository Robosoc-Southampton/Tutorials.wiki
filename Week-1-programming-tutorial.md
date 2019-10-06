# Introduction

We'll be using some code I've written to simplify controlling the robot. You can grab [the code](https://github.com/Robosoc-Southampton/Tutorials/blob/master/tutorials/week%201/robots.ino) from this repository. (Just copy and paste that into a new Arduino sketch.)

The code provides some functions to use, listed [below](#helper-functions).

# Contents

* [Helper functions](#helper-functions)
* [Starting to drive](#starting-to-drive)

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