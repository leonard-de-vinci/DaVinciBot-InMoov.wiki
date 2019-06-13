# Concepts
The basic idea is to make the robot more scalable.\
So, we organized the project with the follwing idea in mind : 
> The robot is driven by a central computer, which send informations to secondary controllers and their motors through a standard TCP/IP local network. To add a new part to the robot, you just need to create your new controller, give it an IP and create a server to handle it on the main computer. Each module can be activated/deactivated by running or stopping a service on the main computer. 

> Simple users don't need SSH access to interact with the robot : they just need an API token, and the API documentation to move the robot.

# 3D Printed Parts
3D printed parts schemas can be found on the official InMoov site.\
We use the same pieces, so if one breaks, you can easily repair it by downloading the corresponding file and 3D print it again.\
**BE CAREFUL : some pieces can easily broken if you apply too big angles !**

# Hardware
The hardware follows a distributed organization : 
* The main computer is an NVidia Jetson TX2
* Each joint is activated by a motor, which is controlled by an Arduino Nano (it will be another dedicated MCU in the future)

The Jetson carry all the robot logic : web servers, streaming servers, facial recognition, APIs...\
The Arduino Nano's just receive their orders from the Jetson, and apply these to the motor they control.
The protocol used to transport informations from the Jetson to the Arduinos is Ethernet. Each Arduino has an Ethernet adaptater, an IP address, a MAC address and a specific port to talk with the Jetson.\

The camera and microphone are directly connected to the Jetson, because it is the only part of hardware which use them.\

# Alimentation
Currently, there is no dedicated alimentation.\
So, we work with this : 
* The Jetson is connected to mains
* Each Arduino is connected to a 5V alimentation (low frequency generator)
* Each motor is connected to a 7V alimentation (low frequency generator)

**The great solution would be to have a dedicated alimentation card, that we can directly plug in mains.**

# Software
Most of the software is carried by the Jetson : 
* The facial recognition code is a Python script, which uses OpenCV and facial_recognition libraries.
* The admin web interface is a Python script, which uses the Flask library.
* The database used for cookies management, user tokens storage etc. is an mongodb database.
* We use ROS to organize all the parts : Jetson/Arduinos communications, Web UI/Modules communications etc.
