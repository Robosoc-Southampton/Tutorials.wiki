### Welcome to week 2

This week we're putting together some robots from ~scratch. The task is to wire up and program a driving robot that can be controlled via Bluetooth, then go head-to-head with some other teams in races and challenges.

> There's example code for all of the components in [this tutorials repository](https://github.com/Robosoc-Southampton/Tutorials/tree/master/example).

## Wiring up the L298

The L298 is the motor controller that distributes power from the battery to the two motors. It will take in two wires connected to the battery, a 5V and ground wire to power the Arduino, wires on each side going to the motors, and also have 6 inputs from the Arduino.

![L298 diagram](https://i.imgur.com/KagaSkv.png)

Stick to using the thicker wires for the 12V power just for good practice and as it's a bit clearer what they are for (power not data).

You'll want
* The battery connector with switch screwed into the 12V input and ground
* The Arduino connected to the 5V output and ground (connect the VIN pin on the Arduino to the 5V output and use normal wires)
* The motors plugged in to each side of the L298. Which wire goes where doesn't really matter as it'll just reverse the direction of the motor, which can be fixed in the code.