# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Motor Control Lab
The Motor Control lab interfaces with the following:

* User LEDs of the TI MSP432 LaunchPad
* Pololu Gearmotor with Encoder - [Product Link](https://www.pololu.com/product/3675)
* Left Bumper Switches for TI-RSLK MAX - [Product Link](https://www.pololu.com/product/3673)
* Right Bumper Switches for TI-RSLK MAX - [Product Link](https://www.pololu.com/product/3674)
* HS-485HB Servo-Stock Rotation - [Product Link](https://www.servocity.com/hs-485hb-servo/)

# ECE 528/L Lab 1 — Motor Control

## Overview

This lab uses the MSP432's Timer_A0 to generate PWM signals for the two DC motors on the TI-RSLK robot. GPIO outputs control motor direction, and bumper switch interrupts notify the program when the robot hits an obstacle.

## Analysis and Results

- **PWM and motion.** Timer_A0 is configured for a 20 ms period (50 Hz). The duty cycle determines how long each motor is powered during a PWM period. Driving the two motors in opposite directions is expected to rotate the robot in place.
- **Bumper response.** Pressing a bumper is expected to produce a serial terminal message and toggle the rear-right LED. A single press can produce multiple messages or LED transitions because the mechanical contacts can bounce.
- **Collision recovery.** The expected sequence is to stop for 2 seconds, reverse at 30% duty cycle for 2 seconds, stop for 1 second, turn right at 10% duty cycle for 4 seconds, and stop for 2 seconds. The program then clears the collision flag so it can respond to another bumper event.

## Author Contributions

Jose Flores and Erendira Miranda worked together on this lab.
