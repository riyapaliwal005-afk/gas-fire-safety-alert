# Gas and Fire Detection and Safety Alert System

An Arduino-based prototype that monitors LPG, methane, smoke and flame, and raises an alert when readings cross safe limits.

## Features
- Detects LPG, methane and smoke using an MQ-2 gas sensor
- Detects flame using an infrared flame sensor
- Shows live readings on a 16x2 LCD
- Triggers a buzzer, LEDs and a relay-driven safety actuator when calibrated thresholds are crossed
- Tested against structured test cases

## Hardware
- Arduino board
- MQ-2 gas sensor
- IR flame sensor
- 16x2 LCD
- Buzzer and LEDs
- Relay module

## How it works
The Arduino reads both sensors continuously and shows the values on the LCD. If a reading goes above its calibrated threshold, it sounds the buzzer, lights the LEDs and switches the relay to run the safety actuator.

## Code and circuit
Coming soon: Arduino code, circuit diagram and photos.

## Author
Riya, B.Tech Electronics and Communication Engineering, CGC Landran
