# The basics

You need a `setup` and `loop` function defined, each taking no parameters and returning `void`.

```c++
void setup() {
    // do stuff
}

void loop() {
    // do stuff
}
```

`setup` is called once at the beginning then `loop` is called repeatedly after that.

# Writing a value to a pin

```c++
digitalWrite(pin, value); // value is HIGH or LOW
analogWrite(pin, value); // value is 0-255 inclusive
```

> Don't forget to use `pinMode(pin, OUTPUT);` first.

# Reading a pin

```
value = digitalRead(pin);
value = analogRead(pin);
```

> Don't forget to use `pinMode(pin, INPUT);` first.