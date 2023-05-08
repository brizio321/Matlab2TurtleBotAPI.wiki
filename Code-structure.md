The software interface is composed of three parts:
1. A class hierarchy modeling mobile robots and their physical attributes like weight, dimensions, wheel radius, ecc; at the time of writing this documentation the class hierarchy concretizes just TurtleBot3 series's models.
2. A group of classes managing the communication between Matlab and ROS network.
3. An abstract class, named **Action**, which is the root for a hierarchy of classes that define new activities/procedures to be performed.
The two hierarchies (the one modeling robots, the other defining actions) are linked through *Bridge design pattern*, so an instance of **Action** class keep a reference to the instance of the class modeling mobile robot that's performing the action.

<img src="https://user-images.githubusercontent.com/101990157/236799587-c70c0b9f-df08-4889-99a0-88f9eefaef82.png" width="50%" height="50%"/>

Even though the first class hierarchy covers physical descriptions just for TurtleBot3 series, the adopted structure is flexible enough to be extended and (eventually) supports others wheeled mobile robots.
