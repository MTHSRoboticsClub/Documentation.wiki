<img align="right" width="15%" src="https://github.com/MTHSRoboticsClub/Documentation/blob/master/images/2017_logo.png">

**Chillout 1778 Driver Control Comparison**  
Taking a technical look at driver control. 

## Overview
In our development of Freezy Drive we took a look at existing drive controller in FRC.  Here is a summary of some of those findings.

<img align="right" width="40%" src="https://github.com/MTHSRoboticsClub/Documentation/blob/master/images/joystick_resolution_sketch.png">

## The Gaming Joystick

The default controller in FRC for many years has been the standard gaming joystick.

Pros:
* They are readily available.
* They are inexpensive
* They are ergonomic with well placed triggers and buttons.
* They have many buttons.
* They can also have a 3rd twist axis on the joystick
* Generally rugged construction, they will last for years.

Cons:
* Because of their large size they demand a lot movement between extremes. The need for the drive to move their complete arm to manipulate the joystick makes the motions clumsy compared to other controls. This can slow the ability to change the direction quickly.
* They must be mounted to a solid place on the drivers station.  This limits the drivers movement to be able to see during the matches.
* Our tests show that the joysticks has only 127 steps across each axis extreme.  This Is quite low and does not allow for fine control.
* The physical tension, centering and the feel of the joystick cannot be adjusted.
* They are difficult to transport because of the size and awkward shape.'

## Gamepad
The Logitech F310 and Playstation controller are typical here.

Pros:
* Small portable controller, easy to transport.
* Ergonomic, easy to hold.
* Many driver familiar with the control.
* Many well places buttons and triggers.
* Well supported.
* The joysticks support 256 (8-bit) steps across each axis. This is twice the resolution of the standard joystick. This is a noticeable improvement over the standard Joystick.

Cons:
* The joysticks are very small. This makes the fine control difficult.  We see this in tests when position values can be noisy. The quality of the potentiometer pots is not great.
* The physical tension, centering and the feel of the joystick cannot be adjusted.

## Video Game Racing Wheel

## USB RC Style Flight Simulator

## Higher End RC Controller

## Freezy Drive 2.0
