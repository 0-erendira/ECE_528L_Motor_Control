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

# ECE 528/L Lab 0 — GPIO

## Overview

This lab uses the MSP432 LaunchPad's GPIO registers to read the onboard buttons and PMOD switches and control the onboard LEDs and the eight LEDs on the PMOD 8LD. The switch settings select which LED pattern runs.

## Analysis and Results

The onboard buttons are active low, so pressing a button produces a logic 0. The table shows the expected LED outputs for the lab tests.

| Input | Expected result |
| --- | --- |
| Button 1 only, in button-controlled mode | LED1 and the even-numbered PMOD LEDs turn on. The RGB LED is off. |
| Button 2 only, in button-controlled mode | The odd-numbered PMOD LEDs turn on and the RGB LED turns blue. LED1 is off. |
| Both buttons, in button-controlled mode | LED1 and the green RGB channel toggle every second. All PMOD LEDs are off. |
| Neither button, in button-controlled mode | All eight PMOD LEDs turn on. The onboard LEDs are off. |
| SWT2 only | The PMOD LEDs count down in binary from 255 to 0 at 100 ms per count. LED1 is on and the RGB LED is blue. |
| SWT3 only | One lit PMOD LED shifts left every 200 ms and wraps around after the last position. |
| SWT4 only | One lit PMOD LED shifts right every 200 ms and wraps around after the last position. |
| SWT0 and SWT1 only | The Johnson counter fills the PMOD LEDs one bit at a time and then clears them one bit at a time. The 16-state sequence advances every 200 ms. |

## Known Issues or Limitations

- When a pattern uses a blocking delay, switch changes are detected at the next input check. A switch change during the one-second blink delay can take up to about one second to register if the program checks the switches only between blink steps.
- The binary countdown is limited to 0–255 because the PMOD 8LD displays eight bits.

## Author Contributions

Jose Flores and Erendira Miranda worked together on this lab.
