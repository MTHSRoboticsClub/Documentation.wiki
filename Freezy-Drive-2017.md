<img align="right" width="10%" src="https://github.com/MTHSRoboticsClub/Documentation/blob/master/images/2017_logo.png">

**Chillout 1778 Integrated Driver Control**  
Moving FIRST® Robotics Competition driver control beyond the games. 

## Overview
The Freezy Drive system integrates multiple technologies into a refined driver control system that can be used for various robotics applications. The Freezy Drive system is optimized to give a robot driver higher usable speed and increased control over existing standard FRC driver controls. The upgrades to the control system started with the driver and has had an impact on every level of the technology on the robot.

Our goal from last spring was to create a much faster robot platform. In order to do so, we also needed to learn how to best control that speed without giving up fine control. Existing solutions in FRC are based on game controllers. We looked to bring the technology up to a more professional, industrial quality. As a team, we have been working on refining this control system on a series of prototyping robots. Based on its success to this point, we will continue to research and refine this offseason. We also intend to continue publishing our findings so that other teams can benefit from our work.

Freezy drive includes the integration of these three main areas:

* Custom drive controller
* Advanced software routines
* Upgraded robot technology

To be clear, some of the following technologies are used by other FRC teams, but the specific optimization of mechanical, software, vision, and human ergonomic factors together make this an evolution over any previous system we have seen.

## Controller Evolution

A drive system should start at the driver. So, central to the Freezy Drive system is a custom drive controller. After some research into industrial and professional applications, we decided that a Radio Control two-stick transmitter style controller was a good place to start. There are some advantages to using the RC form factor:

<img align="right" width="40%" src="https://github.com/MTHSRoboticsClub/Documentation/blob/master/images/freezy_gimbal.png">

* The larger RC gimbals have a smoother action than the traditional FRC controllers, due to their relatively tight ball bearings.
* The stick size allows for a high level of accuracy than a gamepad, because the sticks are larger and have more grip. And, RC style sticks allow for a faster response than the larger joystick style because moving only the fingers is faster than having to move the whole arm.
* The sticks can be used in two ways; a driver may use a pinch motion to hold the sticks or a driver can use the thumbs. The knurl patterns on the edge and the spike patterns on the ends of the stick help in both cases. This leads to a very solid connection between the drivers fingers and the joysticks and therefore greater control for the driver.
* Through experimentation, we have modified the gimbals with additional centering yokes and higher spring rates. This has given the driver greater feedback and a stronger centering force. The drivers have reported this is a great improvement.
* The RC controller is a relatively compact form that does not give up control for size.

The Freezy driver separates the throttle from the directional control into two separate joysticks, a much more natural motion of the robot. This allows the driver to command the robot in a much greater range of movements; low speed sharp turns and high speed constant turns are now much more natural. This makes the robot much more difficult to defend on the playing field and the smooth and fast motion is hard to replicate with a standard tank drive system.

Next we looked at the RC controller box. Drivers need a series of additional buttons to control auxiliary systems. Most of the time in FRC there are monetary triggers, but they also can be small toggle switches. We modified the controller switches by installing two momentary switches in the upper corners. This allows for easy access by the drivers for QuickTurn and additional functions.

<img align="center" src="https://github.com/MTHSRoboticsClub/Documentation/blob/master/images/freezy_layout.png">

To keep fine control of turning, yet give the robot the ability to turn within in its own radius like a tank drive when needed, we use a QuickTurn. When the button is depressed, the robot can turn a much tighter radius. This allow for some very tight turns and an almost drifting-like motion at speed. The drivers use it for very short periods of time, but find it very useful.

<img align="right" width="40%" src="https://github.com/MTHSRoboticsClub/Documentation/blob/master/images/freezy_cable.png">

There are other toggle switches on the front of the controller for more permanent mode switching. For instance, we use one toggle to control the angle of the camera to assist with driver vision.

A competition controller takes a lot of abuse. To combat this we have added a kevlar reinforced USB cable to attach the controller to the drivers station. This cable has kevlar strands weaved inside the strands of the wires. This ensures that the wires themselves do not take any loads that can fatigue them over time. We have also added additional strain relief to the ends of the cable with adhesive shrink tubing.

A USB cable is not a twisted pair style cable, so we have added ferrite chokes to both ends of the cables to dissipate any EMI.

## Software

The software code is a key link between the upgraded robot drive and evolved driver controller. Making the robot “feel” smooth and responsive to the drivers input is a fine balance between an tight active software routine and a software lag, which occurs because too much processing is happening before sending a signal to the motors. 

Some of the important aspects of the Freezy code are:

* The Freezy Drive uses a very quick loop to look at the joystick position every 50 ms. The loop saves the last position of the stick and can make instantaneous decisions on sensitivity, speed and motor speed based on the instantaneous motion direction of the stick. Based on the change in position, the loop tries to anticipate the continued movement of the sticks. In this way the software can adjust the output of the motors depending on if the driver is moving into a turn or coming out of a turn.
* While joysticks normally exhibit a linear response to the position of the stick, Freezy Drive uses a function to increase the strength at the initial movement of the stick and then reduces strength of the motion of the stick at its extreme. This makes the sticks feel very sensitive at small movements and less sensitive when the robot is going fast or turning to the extreme. The position of the sticks are plotted onto a non-linear curve by using a specific `Sin()` function three times. Each iteration of the function `{sin(/2*W*C)/sin(/2*C)}` increases the strength of the nonlinear response of the sticks where W is the position of the sticks and C is a constant that can adjust the strength of the effect. The `/2` value shifts the phase of the `Sin()` curves so they start at 0 and go to 1.

<div align="center"><img align="middle" width="80%" src="https://github.com/MTHSRoboticsClub/Documentation/blob/master/images/freezy_sin_curve.png"></div>

We would like to thank team 33, the Killer Bees, creators of “Culver Drive”, and 254, the Cheesy Poofs, creators of “Cheesy Drive”, for sharing their software code. Their work has been critical in understanding what is possible. We have made our drive code public in hopes that other teams can benefit from our work also.

## Robot Technology 
speed, control, vision, and communication

With the new controller and the advanced software routines we then were able to upgrade a number of technologies on the robot to take advantage of the new control system.

* Upgraded gearing to 8.45:1 = robot speed of 12.7 ft/second
    * 27% increase over previous years
* Softer compound wheels 
   * Advantage: Greater traction and control
    * Disadvantage: Wear and maintenance
* Based on testing, Talon brake mode is enabled to increase control of deceleration.
* Camera as a constant aid for vision and targeting (this is a stepping stone to image recognition)
   * Configured image size and framerate to assist driver
   * Added servo control of camera direction by driver
   * Overlay on computer vision for targeting and alignment 
   * LED light rings for signalling robot/driver status. Driver controlled status lights

## Future Development

Based on our experience this season, the new Freezy Drive system has been a big success. The speed we can bring to the field is very useful. But more importantly, the ability for the driver to use that speed along with direction control has made the robot very effective and a very difficult to defend. The team hopes to continue to improve this system over the next off season. Some potential experiments include:
Publish the complete system and our discoveries to help other teams.

* Increase robot speed to 14.7 ft/second through gearing.
* Test 4” wheels and their affect performance and control.
* Test how this system is affected by shifting gearboxes for the drive train. 
* Attach this system to an omni-drive chassis to see how these concepts can be applied there.
* Use real-time Deep Learning image recognition to develop an active heads-up display.
* Continue custom development of a robust and professional grade drive controller.
    * Custom magnetic hall effect gimbals for greater accuracy and smoother response.
    * Refine button placement
    * Experiment with addition joystick tips and textures
    * Develop further grip comfort

## Awards

- [Creativity Award Sponsored by Xerox](https://www.firstinspires.org/resource-library/frc/awards-based-on-creativity-innovation) - Glacier Peak PNW District Event 2017
- [Innovation in Control Award Sponsored by Rockwell Automation](https://www.firstinspires.org/resource-library/frc/awards-based-on-creativity-innovation) - Pacific Northwest Regional 2017

## Contact  

Chill Out 1778 Driver and Software: Mark Takatsuka  
Chill Out 1778 President: Ian Davidson  
first1778mths@gmail.com  
First1778.org  
