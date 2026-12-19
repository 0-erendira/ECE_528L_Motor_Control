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

This lab uses the MSP432's Timer_A0 to generate pulse-width modulation (PWM) signals for the TI-RSLK robot's two DC motors. GPIO outputs set each motor's direction, and bumper switch interrupts detect contact with obstacles.

## Analysis and Results

- **PWM and motion.** Timer_A0 is configured for a 20 ms period (50 Hz). Changing the duty cycle changes how long each motor is driven during that period. Driving the wheels in opposite directions is expected to rotate the robot in place.
- **Bumper response.** Pressing a bumper is expected to produce a serial terminal message and toggle the rear-right LED. An oscilloscope can show the bumper's falling edge and the corresponding LED transition.
- **Collision recovery.** The robot is expected to stop for 2 seconds, reverse at 30% duty cycle for 2 seconds, stop for 1 second, turn right at 10% duty cycle for 4 seconds, and stop for 2 seconds. The program then clears the collision flag so it can respond to another bumper press.

## Known Issues or Limitations

- The bumper switches have no hardware debounce filter. A single press can trigger multiple interrupts, producing extra LED toggles or terminal messages.
- The recovery maneuver uses fixed times and duty cycles. The distance traveled in reverse and the final turn angle can vary with battery charge and floor traction.

## Author Contributions

Jose Flores and Erendira Miranda worked together on this lab.
