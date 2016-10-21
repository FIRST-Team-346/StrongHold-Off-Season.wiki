Welcome to the StrongHold-Off-Season wiki! This document serves to describe the overall design of the robot software and what influenced its design.

# Package Overview

Related classes are contained within packages. These are used to simplify the structure of the program and make it easier to navigate through the file hierarchy. The packages for this project are as follows

* [Autonomous](https://github.com/FIRST-Team-346/StrongHold-Off-Season/wiki/_new#autonomous)
* [Camera](https://github.com/FIRST-Team-346/StrongHold-Off-Season/wiki/_new#camera)
* [Robot](https://github.com/FIRST-Team-346/StrongHold-Off-Season/wiki/_new#robot)
* [Subsystem](https://github.com/FIRST-Team-346/StrongHold-Off-Season/wiki/_new#subsystem)

## Autonomous

This package contains all of the autonomous movement routines, which are used during the Autonomous portion of the match. This package also contains the interface that all autonomous classes must implement.

## Camera

This package contains the code used for vision analysis. The robot for this season uses a Raspberry Pi to offload vision processing in an attempt to reduce the workload of the RoboRIO. This package contains only the code that is used on the RoboRIO; it does not contain the code used on the Raspberry Pi.

## Robot

This package contains the main robot class and the hardware mapping for the components used on the robot. The main robot class is the main entry point for the robot code. It can be thought of as the point where _FIRST_ stops programming and teams start programming. The hardware map is used as a centralized place for all port numbers used for interfacing with the hardware on the robot.

## Subsystem

This package contains all of the subsystems used in the software. A subsystem is a collection of individual components that together give the robot some sort of functionality. For instance, a drive subsystem enables the robot to drive. This package also contains the interface for each subsystem. Each subsystem is required to implement this interface.