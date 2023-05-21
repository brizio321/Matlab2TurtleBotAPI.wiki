# Go straight

In this first example we'll see how to make a TurtleBot move in forward direction for a certain time and with a constant speed. <br>
Since currently I don't have a real TurtleBot available, I'm going to test the example in a simulated world in *Gazebo*.

## Divide the task in an Action-like structure 
*If you had not already checked out what's the scheme of Action abstract class, please read how to [define new actions](https://github.com/brizio321/Matlab2TurtleBotAPI/wiki/Define-new-actions).*<br>
First of all, we must describe accurately what the TurtleBot has to do; after that, hoping we gained a clear idea of the whole task, we'll be able to split it up in the four different methods characterizing our new Action sub-class: the couple of mandatory methods *execute* and *loop*; the couple of optional ones, *preAction* and *postAction*.

**Describing the goal** we set in this example if simple: we want the TurtleBot to **move forward with a constant speed $v$**; the movement has to last **for a finite timespan $\Delta t$**. <br>
**How can we define this task using the four derived method?**
1. We need to measure the operative time in order to decide whether to keep moving or not; *preAction* and *loop* are the methods useful for this scenario. Using the *preAction* method a new timer can be fired right before *execute* method start to be periodically invoked. Using the same timer, through the *loop* method we will be able to read elapsed time and verify the goal-achieved condition (in this case, how much time has passed since the start).
2. We have to keep sending TurtleBot the control signal to move forward with the target speed $v$. *execute* method, since it embraces the "control-loop" role, is the right one to implement this simple control strategy. The command can be sent using the attribute *talker* and its methods.

TODO