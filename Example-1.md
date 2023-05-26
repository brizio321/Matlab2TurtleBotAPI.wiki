# Go straight (time based)
In this first example we'll see how to make a TurtleBot move forward for a certain time and with a constant speed. <br>
Since currently I don't have a real TurtleBot available, I'm going to test the example in a simulated world in *Gazebo*.

## Divide the task in an Action-like structure 
*If you had not already checked out what's the scheme of Action abstract class, please read how to [define new actions](https://github.com/brizio321/Matlab2TurtleBotAPI/wiki/Define-new-actions).*<br>
First of all, write down an accurate description of what the TurtleBot has to do. This will help us in splitting up the whole task in the four methods characterizing an Action's sub-class: the couple of mandatory methods **execute()** and **loop()**; the couple of optional ones, **preAction()** and **postAction()**.

The **goal** setted for this first example is easy to **describe**: we want the TurtleBot to **move forward with a constant speed $v$**; the movement has to last **for a finite timespan $\Delta t$**.

**How can we define this task using the four derived methods?**
1. We need to <u>measure the operative time</u> in order to decide whether to keep moving or not; **preAction()** and **loop()** are the methods useful for this scenario. Using the **preAction()** method a new timer can be fired right before **execute()** method start to be periodically invoked. Reading the timer value in the **loop()** method we will be able to verify the goal-achieved condition (in this case, how much time has passed).
2. We have to keep sending to TurtleBot the control signal to move forward with the target speed $v$. **execute()** method, since it embraces the "control-loop" role, is the right one to implement this simple control strategy. The command can be sent using the attribute **talker** and its methods.

## Create a new Action sub-class
Let's start defining our new Action sub-class. Make sure Matlab2TurtleBotAPI has been added to your Matlab's path. <br>
Despite the name of the class, the following snippet of code is a blueprint for each new action you'll implement.

```matlab
classdef MoveForward < Action

    properties(SetAccess=private, GetAccess=private)
    end

    methods

        function obj = MoveForward(loopRate, model)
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
On the other hand, **preAction()** and **postAction()** are not required but we'll use them for this example. <br>
In the constructor, the call to the Action super-class is necessary to instantiate a new object. <br>
About properties, you are free to change access modifiers as you desire.

## Adding attributes
Attributes help us storing information in time. An attribute may be:
* An object we use during the execution; for example, in this case we use a timer to measure operative time;
* A numerical constant value we need during the execution; now we want the TurtleBot to go on for a finite timespan $\Delta t$, so we can store the timespan as an attribute;
* A math function expressing something about the action we are implementing.

To develop this example we store three attributes: two constant values, one for timespan and the other for the constant cruising speed; an (initially) empty attributes to measure operative time through *tic* and *toc* Matlab function.

```matlab
classdef MoveForward < Action
    
    properties(SetAccess=private, GetAccess=private)
        cruisingSpeed = 0.10; %m/s

        targetTime = 10; %seconds
        elapsedTime
    end

   ...

end
```

## Start measuring operative time
To measure from how long the action is in execution we can use *tic* and *toc* functions. The attribute *elapsedTime* stores the output value of tic function: that is the starting time. The "timer" must be fired right before **execute()** method start to be periodically invoked. So, we can fire it using the **preAction()** method.

```matlab
classdef MoveForward < Action
    ...
    methods
        ...
        function preAction(obj)
            obj.elapsedTime = tic;
        end
        ...
    end
end
```

## Check Action's realization
Now, both target timespan and operative time are available as attributes in *MoveForward* class. Also, they're both accessible from **loop()** method, so we can express through it if the goal has been reached or not. As said, **loop()** returns true if *the action is not completed*, false otherwise.

```matlab
classdef MoveForward < Action
    ...
    methods
        ...
        function check = loop(obj)
            check = toc(obj.elapsedTime) < obj.targetTime;
        end
        ...
    end
end
```

## Realize the control strategy
The outcome of this example is to make TurtleBot move forward for a finite time $\Delta t$. This could be obtained implementing a simple control strategy: periodically, for a $\Delta t$ time, communicate to TurtleBot to move with a constant travel speed. <br>
Target travel speed is stored, as for timepsan, as an attribute. To send/acquire data to/from TurtleBot use the *talker* attribute provided form *Action* super-class.

```matlab
classdef MoveForward < Action
    ...
    methods
        ...
        function execute(obj)
            obj.talker.setSpeed(obj.cruisingSpeed, 0);
        end
        ...
    end
end
```

Remember a TurtleBot requires always two velocity: a cruising speed and an angular one. The method *setSpeed(v, w)* accept as first parameter the target cruising speed, as second parameter the target angular speed. [Click here](https://github.com/brizio321/Matlab2TurtleBotAPI/wiki/Code-structure#rostalker) to see more about ROSTalker class.

## Stop at the end
Last step is to stop the TurtleBot motion when it reaches action's goal. Use **postAction()** method to define tasks that have to be executed just at the end of the whole action.

```matlab
classdef MoveForward < Action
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
action = MoveForward(4, model);

action.startWithRate();

ROSTalker.closeConnection();
```

https://github.com/brizio321/Matlab2TurtleBotAPI/assets/101990157/750d5ea0-368f-4675-b5bc-aed0b91de6b0