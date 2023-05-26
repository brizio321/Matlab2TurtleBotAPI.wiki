The software interface is composed of three parts:
1. A class hierarchy modeling mobile robots and their physical attributes like weight, dimensions, wheel radius, ecc; at the time of writing this documentation the class hierarchy concretizes just TurtleBot3 series's models.
2. A group of classes managing the communication between Matlab and ROS network.
3. An abstract class, named **Action**, which is the root for a hierarchy of classes that define new activities/procedures to be performed.
The two hierarchies (the one modeling robots, the other defining actions) are linked through *Bridge design pattern*, so an instance of **Action** class keep a reference to the instance of the class modeling mobile robot that's performing the action.

<img src="https://user-images.githubusercontent.com/101990157/236799587-c70c0b9f-df08-4889-99a0-88f9eefaef82.png" width="50%" height="50%"/>

Even though the first class hierarchy covers physical descriptions just for TurtleBot3 series, the adopted structure is flexible enough to be extended and (eventually) supports others wheeled mobile robots.

---

## ROSTalker
All communications exchanged between Matlab and ROS network are managed by **ROSTalker** class. ROSTalker provides a set of methods to connect Matlab and ROS, transmit signals to control actuators or retrieve data from sensors; behind the scenes, it uses ROS Toolbox to send/receive messages. <br>
If you define a new action for your robot using just the ROS Toolbox, you need to care about how each message is exchanged: you have to create *publishers* and *subscribers*, link them to the correct ROS *topic*, fill *message objects* with sent/receive data. ROSTalker class does all for you, providing a set of methods ready to be used. Of course the list of available method does not cover all the operations achievable using plain ROS Toolbox; anyway, all the fundamentals are supported: setting speed, read odometry information and acquire LDS measurements.

### Manage Matlab-ROS connection
To interact with other ROS components, Matlab need to set up a connection toward ROS network. <br>
ROSTalker class offers a couple of methods to open and close the connection between Matlab and ROS; they are:
1. **openConnection(String ip)**
2. **closeConnection()**

A new connection must be established before starting any kind of interaction with a TurtleBot. The *ip address* **openConnection**
method *asks for* is the *address of the computer/sbc running the **ROS Master** node*.<br>
*The ROS Master node, in a ROS1 network, is the process tracking information about which ROS processes are in execution over the whole network, on which device each process is running, and how a process contributes to network activities.* To contribute means these processes are either sharing information measured by a sensor or waiting for signals to control actuators. <br>
The ROS Master can run directly on a robot's sbc, or it can be launched from an external computer (obviously with ROS installed) 
sharing the same robot's network (wired or wireless makes no difference). To launch it independently on a second computer open a new
terminal and launch the **roscore** command before any robot is turned on.<br>
After all actions are performed and there's nothing left to do with our robots, call closeConnection method to drop off the connection
between Matlab and the ROS network.

### Control actuators
ROSTalker class provides three methods to control TurtleBot's motors or reset information related to them. <br>
These methods are:
1. **setSpeed(v, w)**: it receives in input target cruising and an angular speeds to make the robot move; note that Differential Drive is TurtleBot's kinematic model, but it is controlled as an Unicycle.
2. **stop()**: use this method to stop the robot;
3. **restOdometry()**: this method just reset odometry-based robot state, so localization and speed estimation obtained integrating wheel's circular motion over operative time.

### Retrieve data
A series of methods to read messages from TurtleBot is available. All the methods have the same name structure **read(*topic*)**, where *topic* express which information you are asking for. At the moment of writing this wiki, four read methods can be called:
1. **read*Odometry*()**: return a ROS message containing pose and speed estimated integrating wheels' circular motion over time;
2. **read*Scan*()**: return a ROS message enclosing LDS measurements;
3. **read*Imu*()**: return a ROS message keeping pose, speed and acceleration estimation calculated through IMU sensor;
4. **read*CoordinateTf*()**: return a ROS message storing the cooridnate transformations between sensors over TurtleBot's structure.

All **read(*topic*)** methods return a *ROS message*, a data structure. **A set of static classes is available to extract data of interest from each type of message in a ready-to-use format.**

### The role of utility classes
### Simulation

---

## Models
TODO