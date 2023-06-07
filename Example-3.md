# Editing - Using Laser Distance Sensor (LDS)
This example is a demonstration of usage of *Scan* utility class, helpful for acquiring LDS measurements. <br>
Demo's objective is to plot LDS measurements while TurtleBot moves forward in the environment; the example is an extension of [Example 1](https://github.com/brizio321/Matlab2TurtleBotAPI/wiki/Example-1): TurtleBot will move forward for a finite time. To develop this example's code, we'll use Example 1 as starting point: please refer to the linked example if you face problem not related to LDS usage.    
Since currently I don't have a real TurtleBot available, I'm going to test the example in a simulated world in *Gazebo*.

## Example 1 - starting point
Let's begin copying Example 1's code, and just changing the name of the class.
```matlab
classdef LDSDemo < Action

    properties(SetAccess=private, GetAccess=private)
        cruisingSpeed = 0.10; %m/s

        targetTime = 20; %seconds
        elapsedTime
    end

    methods

        function obj = LDSDemo(loopRate, model)
            obj = obj@Action(loopRate, model);
        end

        function preAction(obj)
            %Fire timer
            obj.elapsedTime = tic;
        end

        function postAction(obj)
            %Stop turtlebot
            obj.talker.setSpeed(0, 0);
        end
        
        function check = loop(obj)
            %Check elapsed time
            check = toc(obj.elapsedTime) < obj.targetTime;
        end

        function execute(obj)
            %Send control signal
            obj.talker.setSpeed(obj.cruisingSpeed, 0);
        end

    end
end
```

## Specializing the Action structure 
Now we should expand the goal setted for Example 1; the **whole task** can be **described as**: we want the TurtleBot to **move forward with a constant speed** $\Delta v$ **for a finite timespan** $\Delta t$; **meanwhile** we want to **read** and **plot measurements** provided by *Laser Distance Sensor*.

**How can we define this task based on code already available?** <br>
In this case, the "control-loop" does not only consist of *sending to TurtleBot the control signal to move forward with the target speed* $v$; so, in the **execute()** method it will be necessary to acquire LDS data, parse them using the *Scan* utility class, and finally (in addition to send the speed command) plot the measurements. LDS data messages can be read using the attribute **talker** and its methods.

## Adding attributes
Attributes help us storing information in time. Since in this example we want to read and plot LDS measurements during the same control-loop iteration, the only new attribute we need is the *axes* object to plot measurements. <br>
Instead, LDS's messages and measurements can be treated using variables that are local to *execute()* method. <br>
So, create a new attribute and initialize it to store an *axes*.

```matlab
classdef LDSDemo < Action

    properties(SetAccess=private, GetAccess=private)
        cruisingSpeed = 0.10; %m/s

        targetTime = 20; %seconds
        elapsedTime

        measurementAx
    end

    methods

        function obj = LDSDemo(loopRate, model)
            obj = obj@Action(loopRate, model);
        end

        function preAction(obj)
            % Create the axes
            figure
            obj.measurementAx = axes();
            % obj.measurementPolarAx = polaraxes();

            %Fire timer
            obj.elapsedTime = tic;
        end
        ...
    end
end
```

## Modify the execute() method
The few operations we need to add in order to read and plot LDS data are:
* Through *talker* attribute, acquire a new *message* containing LDS measurements;
* Use *Scan* utility class to extract information of interest from the message.

[Scan utility class](https://github.com/brizio321/Matlab2TurtleBotAPI/blob/main/Scan.m) provides several methods to gather what you need from the message: just extreme values (i.e. min and max distance measured), all points measured in polar or cartesian coordinate, but you have also the possibility to reduce measurements values (to grow obstacles' size).

```matlab
classdef LDSDemo < Action
    ...
    methods
        ...
        function execute(obj)
            % Read a new scan message
            scanMsg = obj.talker.readScan();

            % Use Scan static class to extract information from a scan message
            [~, ~, x, y] = Scan.cartesianScanData( scanMsg );

            % Plot measurements
            plot(obj.measurementAx, x, y, '.');
            axis('equal')

            %Send control signal
            obj.talker.setSpeed(obj.cruisingSpeed, 0);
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
action = LDSDemo(4, model);

action.startWithRate();

ROSTalker.closeConnection();
```

The following recording shows a simulation: notice how measurements change during motion, discovering new obstacles or different sides of already known ones.

https://github.com/brizio321/Matlab2TurtleBotAPI/assets/101990157/06892581-8087-4763-af22-761fd2ee7849