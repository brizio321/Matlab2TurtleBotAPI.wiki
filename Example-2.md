# Go straight (distance based)
This example shows how to make a TurtleBot move forward for a certain distance with a constant speed. <br>
Since currently I don't have a real TurtleBot available, I'm going to test the example in a simulated world in *Gazebo*.

## Divide the task in an Action-like structure 
*If you had not already checked out what's the scheme of Action abstract class, please read how to [define new actions](https://github.com/brizio321/Matlab2TurtleBotAPI/wiki/Define-new-actions).*<br>
First of all, write down an accurate description of what the TurtleBot has to do. This will help us in splitting up the whole task in the four methods characterizing an Action's sub-class: the couple of mandatory methods **execute()** and **loop()**; the couple of optional ones, **preAction()** and **postAction()**.

In this case, the setted **goal** is easy to **describe**: we want the TurtleBot to **move forward with a constant speed $v$**; in details, the TurtleBot has to **reach a certain distance $\Delta x$** from starting point.

**How can we define this task using the four derived methods?**
1. We need to <u>measure the travel distance</u> in order to decide whether to keep moving or not; **preAction()** and **loop()** are the methods useful for this scenario. In **preAction()** method we can store the initial pose right before **execute()** method start to be periodically invoked. Each call to **loop()** method evaluates the distance between initial and actual pose, testing the goal-achieved condition.
2. We have to keep sending to TurtleBot the control signal to move forward with the target speed $v$. **execute()** method, since it embraces the "control-loop" role, is the right one to implement this simple control strategy. The command can be sent using the attribute **talker** and its methods.

## Create a new Action sub-class
Let's start defining our new Action sub-class. Make sure Matlab2TurtleBotAPI has been added to your Matlab's path. <br>
Despite the name of the class, the following snippet of code is a blueprint for each new action you'll implement.

```matlab
classdef MoveForwardDist < Action

    properties(SetAccess=private, GetAccess=private)
    end

    methods

        function obj = MoveForwardDist(loopRate, model)
            obj = obj@Action(loopRate, model);
        end

        function preAction(obj)
        end

        function postAction(obj)
        end
        
        function check = loop(obj)
        end

        function execute(obj)
        end

    end
end
```

As already stated, **loop()** and **execute()** method must be re-implemented by a concrete class. <br>
On the other hand, **preAction()** and **postAction()** are not required but we'll use them in this example. <br>
In the constructor, the call to the Action super-class is necessary to instantiate a new object. <br>
About properties, you are free to change access modifiers as you desire.

## Adding attributes
Attributes help us storing information in time. An attribute may be:
* An object we use during the execution;
* A numerical constant value we need during the execution; now we want the TurtleBot to travel a certain distance $\Delta x$, so we can store the distance as an attribute;
* A math function expressing something about the action we are implementing.

To develop this example we store three attributes: two constant values, one for target distance and the other for the constant cruising speed; an (initially) empty attributes to store current TurtleBot's pose.

```matlab
classdef MoveForwardDist < Action
    
    properties(SetAccess=private, GetAccess=private)
        targetDistance = 2; %m

        startPose; %[x, y, theta]'
        pose;

        v = 0.15; %m/s
    end

   ...

end
```

## Use odometry to read initial pose
Right before **execute()** method start to be periodically invoked, we may store TurtleBot's starting pose. *The pose of a mobile wheeled robot, like TurtleBot, is a vector of three components: two coordinate for position* $(x, y)$ *; and an orientation angle* $(\theta)$ *.* A handy way to store it is using the **preAction()** method. <br>

```matlab
classdef MoveForwardDist < Action
    ...
    methods
        ...
        function preAction(obj)
            % Read a new odometry message
            poseMsg = obj.talker.readOdometry();

            % Use Odometry static class to extract information from an odometry message
            [~, obj.startPose, ~] = Odometry.poseEstimation( poseMsg );

            % Pose attributes stores turtlebot's current pose; 
            %  at the beginning, this coincides with initial pose.
            obj.pose = obj.startPose;
        end
        ...
    end
end
```

*Odometry* is a utility class that provides two static method to read *pose* or *speed* estimation from an odom message. [Click here](https://github.com/brizio321/Matlab2TurtleBotAPI/blob/main/Odometry.m) to read more about Odometry class, its methods and their input-output parameters.

## Check Action's realization
Both target distance and current pose are available as attributes in *MoveForwardDist* class. Also, they're both accessible from **loop()** method, so we can express through it if the goal has been reached or not. As said, **loop()** returns true if *the action is not completed*, false otherwise.

```matlab
classdef MoveForwardDist < Action
    ...
    methods
        ...
        function check = loop(obj)
            check = norm( obj.pose(1:2) - obj.startPose(1:2) ) < ...
                    obj.targetDistance;
        end
        ...
    end
end
```

### Quick note about differences between real and simulated Turtlebot:
In a real scenario, odometry estimates robot's pose integrating wheel motion over time. A three-components vector $[x, y, \theta]^T$ represents robot's pose with respect to an *origin point*. <br>
* **Gazebo has a fixed origin point**, used to simulate pose estimation obtained through odometry;
* A **real TurtleBot** places an origin point in the exact position occupied when it start to move. 

This means that, in real world the origin point can change depending on the occupied position. But the origin *can be resetted* too. <br>
The possibility to *reset* the origin point is an important difference between using a real TurtleBot and a simulated one in Gazebo. <br>
The existance of two different classes, *TBBurger* as well as *TBBurgerSim*, is due to the availability of *resetOdometry()* method:
* If you're dealing with a real model, you'll be able to define (see the launch script paragraph) a model based on *TBBurger* class; also, in your Action sub-class you'll be able to call *obj.talker.resetOdometry()* method to reset odometry estimation.
* In case you're simulating a TurtleBot, you'll have to create a model based on *TBBurgerSim* class which does not provide *resetOdometry()* method; trying to use TBBurger class to work in a simulation will prompt an error.

Despite this little difference, for both real and simulated models the coordinate system has always the same structure:
* $x$ positive direction (red arrow) placed according to TurtleBot's front direction;
* $y$ positive direction (green arrow) defining a $\frac{pi}{2}$ angle with $x$ direction, measured in counter-clockwise direction;
* $z$ positive direction (blue arrow) obtained as vector product between $x$ and $y$ positive directions.

<img src="https://github.com/brizio321/Matlab2TurtleBotAPI/assets/101990157/52c76e32-5ebb-4157-947b-dc6338b74edd" width="40%" height="40%"/>

## Realize the control strategy
The outcome of this example is to make TurtleBot move forward covering a distance $\Delta x$. This could be obtained implementing a simple control strategy: periodically, until the distance between start and actual position reaches $\Delta x$ meters, communicate to TurtleBot to move with a constant travel speed. <br>
Target travel speed is stored as an attribute. To send/acquire data to/from TurtleBot use the *talker* attribute provided form *Action* super-class. <br>
Before applying any kind of control strategy, remember to read the estimed pose. The code is the same as showed for **preAction()** method, except that the pose vector is now directly stored in *pose* attribute.

```matlab
classdef MoveForwardDist < Action
    ...
    methods
        ...
        function execute(obj)
            poseMsg = obj.talker.readOdometry();
            [~, obj.pose, ~] = Odometry.poseEstimation( poseMsg );

            obj.talker.setSpeed( obj.v, 0 )
        end
        ...
    end
end
```

Remember a TurtleBot requires always two velocity: a cruising speed and an angular one. The method *setSpeed(v, w)* accept as first parameter the target cruising speed, as second parameter the target angular speed. [Click here](https://github.com/brizio321/Matlab2TurtleBotAPI/wiki/Code-structure#rostalker) to see more about ROSTalker class.

## Stop at the end
Last step is to stop the TurtleBot motion when it reaches action's goal. Use **postAction()** method to define tasks that have to be executed just at the end of the whole action.

```matlab
classdef MoveForwardDist < Action
    ...
    methods
        ...
        function postAction(obj)
            obj.talker.setSpeed(0, 0);
        end
        ...
    end
end
```

## Create a launch script
Finally, let's create a launch script to execute the developed *Action*. Remember (eventually read about [code structure](https://github.com/brizio321/Matlab2TurtleBotAPI/wiki/Code-structure)) that an Action object always holds a *model object*, which is an object modeling the "physical" structure of the mobile robot used; moreover, an Action object need also a frequency (in Hz) to be created. <br>
**Most important, pay attention to open and close a connection (using ROSTalker static methods) towards the computer/laptop/robot running ROS Master node.** In my case, since I executed the example in a Gazebo simulation, the Master node is running on localhost.

```matlab
ROSTalker.openConnection("127.0.0.1");

model = TBBurgerSim("");
action = MoveForwardDist(8, model);

action.startWithRate();

ROSTalker.closeConnection();
```

https://github.com/brizio321/Matlab2TurtleBotAPI/assets/101990157/7e659ff0-a483-455e-8c9f-acaff5d6a29a

