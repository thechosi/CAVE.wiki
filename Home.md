Welcome to our Wiki for **Jenga VR**!

This Wiki is for our Jenga project **Jenga VR** and includes all information about it.

# The project

The project started in 2017 at the Technical University of Ingolstadt (Technische Hochschule Ingolstadt, THI) as a student task in the field of computer science. At this time the THI got a CAVE for the virtual reality research. 

Our main task was to run a Unity project at the CAVE. In this case, different scenes with particles and animations should be used, as well as multiple controllers (such as a steering wheel or a fly-stick). For demonstration we created two example projects.

# The CAVE

The CAVE is a cubic space for the projection of a three-dimensional illusion world. 

Four sides (front, bottom, right and left) are irradiated by two beams each, resulting in a 3D effect. Using 3D glasses creates the illusion that the object is in the middle of the room.

The structure is as follows

* Master-Computer:
    * Starts the Application (also on all Clients)
    * calculate the tracking data 
    * synchronized the clients
    * refreshed the clients

* Clients (Slave-Computer):
    * One Graphic-Card
    * Two Projectors
    * Blending between top and bottom part of the screen

![](https://raw.githubusercontent.com/thechosi/CAVE/master/documentation/images/home/cave1.png)

# Additional Information (working environment)

This project was tested on Windows machines. We cannot promise it works fine with Linux or Mac-Devices. 
