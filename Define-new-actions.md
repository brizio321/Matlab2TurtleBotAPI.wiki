Using Matlab2TurtleBotAPI you can define new activities executable by your TurtleBot. The development of new acitivities is achieved extendig the **Action** abstract class. <br>
So, **Action** is the base-class for a hierarchy of possible actions/activities/goals that TurtleBot has to complete. *Action* class embraces this role providing a group of attributes and methods to help you develop new sub-classes. The next image shows (not completely) the class-diagram of *Action* class.

![ActionClass](https://github.com/brizio321/Matlab2TurtleBotAPI/assets/101990157/72aa70c4-36b0-4098-a563-3815a57bc5b9)

Before writing a new Action sub-class, let's check out what each attribute represents, which are the abstract methods that must be implemented in the new sub-class and what is the role of all these methods listed in the class-diagram.

---

## Abstract methods
Generally, an Action can be interpreted as the effect of repeating a sequence of small tasks over time. <br>
Just to make a simple example, suppose your TurtleBot has to go straight for $\Delta x$ meters at a constant speed $v$. A possible approach is the periodical execution of two ordered tasks:
1. Read TurtleBot's position and check if it has covered $\Delta x$ meters;
2. If the test fails, continue sending to TurtleBot the target cruising speed $v$.

This example suggests to build the desired action up through two components:
1. A procedure to verify if TurtleBot reached the **whole** target goal; it means to prove that the action has been completely executed.
2. A control loop periodically executed; it consists of small ordered tasks guiding TurtleBot in pursuing the target goal.

**Action** abstract class relies on this structure. It exposes two abstratc methods that must be implemented by sub-classes. Those two are:
* **loop()**, a method returning a boolean value; it tells if TurtleBot needs to continue execute the control loop or not. So, method **loop()** returns *true* whenever goal-reached condition is not already achieved; otherwise, when the action is completed, it returns *false*.
* **execute()**, a method embracing control loop role. Use it to define the set of small ordered tasks that have to be executed periodically to pursue the goal. 

---

## Attributes derived from Action class
A new class, defined extending from *Action* abstract class, allows you to access to some of the attributes of the base-class.<br>
These attributes are:
* **loopRate**, an integer value; it expresses, in hertz, the target execution frequency of ***execute()*** method;
* **meanPeriod**, a double; it is the estimed execution period of ***execute()*** method; **meanPeriod** attribute is available and updated during each run of ***execute()*** method;
* **talker**, a reference to a ROSTalker object; **talker** is the most important attribute of the group, because it is your bridge toward TurtleBot hardware. Use this attribute to control movements or read sensors' data. Check *Code structure* page to see which operations are supported by ROSTalker. 

---

## Pre and Post Action
You may need to complete a task just one time. It could be necessary before the implemented Action starts or as soon as it's completed. These two situations are represented respectively through methods **preAction()** and **postAction()**. <br>
An example of **preAction()** is the necessity to store TurtleBot's pose before it starts to move. <br>
An example of **postAction()** is stopping the TurtleBot when it reaches the goal position.

---

## Different methods to execute an Action
A control loop must be periodically re-executed. Matlab2TurtleBotAPI provides two ways to do this.
1. Invoke **startWithRate()** method; this is a **blocking call**, so the Action will be executed but Matlab's command window will be disabled and no more scripts could be launched until current Action ends. **startWithRate()** method uses [*rosrate*](https://www.mathworks.com/help/ros/ref/rosrate.html) objects underneath.
2. Call **startAction()** method; this second option does not block Matlab and its command window, hence you'll be able to run more scripts at the same time. **startAction()** method uses [*timer*](https://www.mathworks.com/help/matlab/ref/timer.html) objects. Eventually, you can stop the execution calling **stopAction()** method.

---

## Define a Launch script
TODO