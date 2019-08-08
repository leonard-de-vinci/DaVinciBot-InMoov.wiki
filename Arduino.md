# Concept
You can find the Arduino codes in the folder ```/inmoov_catkin_ws/src/inmoov/arduino```.\
Each microcontroller drive a part of the robot, so there is one Arduino code per microcontroller in use.\
_Don't forget : microcontrollers interact with the main CPU (ROS) through Ethernet !_


# How to use it
Most of the code is the same on every microcontroller, so we created a ```PATRON.INO``` file, which contains all the common code and the places you need to change something from one microcontroller to another one.\
The main differences between 2 microcontroller's code is the IP and MAC address (each microcontroller needs to have a different one), the port and topic name used to interact with ROS (on the main CPU).

The ```ros_lib``` directory contains a library required by the Arduino framework to compile the code.\
The ```servo_control_tcp``` directory contains functionnal codes for parts of the Robot.