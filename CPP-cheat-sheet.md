# Constants and variables

## Numbers

```c++
1.3
5
```

## Strings

```c++
"hello world"
"I am a \"string\""
```

## Variables

```c++
somevar
Any_VariABle
```

# Calling functions

```c++
<name>(<parameters>);
```

```c++
digitalWrite(LED_BUILTIN, HIGH);
Serial.println("hello world");
```

# If statements and loops

## If statement

```c++
if (<condition>) {
    <code>
}
else {
    <code>
}
```

```c++
if (x > 1) {
    Serial.print("X is ");
    Serial.println(x);
}
```

## For loops

```c++
for (<init>; <condition>; <update>) {
    <code>
}
```

```c++
for (int i = 0; i < 10; ++i) {
    Serial.println(i);
}
```

## While loops

```c++
while (<condition>) {
    <code>
}
```

```c++
while (angle < 10) {
    turn();
}
```

# Defining variables

```c++
<type> <name>;
<type> <name> = <value>;
```

```c++
int x = 1;
Servo grabber;
```

# Defining functions

```c++
<type> <name>(<parameters>) {
    <code>
}
```

```c++
int add(int x) {
    return x + 1;
}
```