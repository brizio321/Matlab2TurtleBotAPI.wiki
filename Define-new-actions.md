Using Matlab2TurtleBotAPI you can define new activities executable by your TurtleBot. The development of new acitivities is achieved extendig the **Action** abstract class. <br>
So, **Action** is the base-class for a hierarchy of possible actions/activities/goals that TurtleBot has to complete. *Action* class embraces this role providing a group of attributes and methods to help you develop new sub-classes. The next image shows a (not complete, but sufficient for our purpose) *Action*'s class-diagram.

![ActionClass](https://github.com/brizio321/Matlab2TurtleBotAPI/assets/101990157/72aa70c4-36b0-4098-a563-3815a57bc5b9)

Before to write a new Action sub-class, let's check out what each attribute represents, which are the abstract methods that must be implemented in the new sub-class and what is the role of all these methods listed in the class-diagram.

---

## Abstract methods

---

## Attributes derived from Action class
A new class, which extends *Action* abstract class, allows you to access to some of the attributes of the base-class.<br>
These attributes are:
1. **loopRate**, an integer value; it expresses, in hertz, the target execution frequency of ***execute()*** method;
2. **meanPeriod**, a double; it is the estimed execution period of ***execute()*** method; **meanPeriod** attribute is available and updated during each run of ***execute()*** method;
3. **talker**, a reference to a ROSTalker object; **talker** is the most important attribute of the group, because it is your bridge toward TurtleBot hardware. Use this attribute to control movements or read sensors' data. Check *Code structure* page to see which operations are supported by ROSTalker. 

---

## Pre and Post Action

---

## Different methods to execute an Action
