![](http://i.imgur.com/S5Agtli.png)
_By: Haowei Zheng (Hiceratops)_
##Loading Sample Code

For basic testing, sample code classes are given out for beginning programmers to learn basic programming. These are useful because they all come fully functional, and can be sent to the robot and used with a few basic adjustments.

##Loading sample code is very simple. First, open Eclipse, and go to File->New->Project

![](http://i.imgur.com/2zexNhQ.png)

##Then go to the folder on the bottom, which is named "WPILIB Robot Development"

![](http://i.imgur.com/ntud3XA.png)

##Expand this and double click "Example Robot C++ Project"

![](http://i.imgur.com/ZWG25El.png)

##From this list, you may choose any sample code to load. The best example code for beginners is "Arcade Drive", at the top of the list. Click finish once you have selected it

![](http://i.imgur.com/VjSdc5Q.png)

##Click this button to expand it into programmer mode

![](http://i.imgur.com/H8MJd8x.png)

##Right-click "ArcadeDrive" on the left. Rename it into anything you wish, such as "Your_Name_Drive"

![](http://i.imgur.com/dSNNB4a.png)

##After renaming, you can now open the source file. It is under "src", and named "Robot.cpp"

![](http://i.imgur.com/gBJPEDJ.png)

##If there are any build errors, right-click the Project and go to Index-Rebuild

![](http://i.imgur.com/8bG9H1i.png)

##The Four Functions

There are four different functions in this file, each of which corresponds to a different Driver Station mode. When the robot is being used, there will be four modes to choose from. It is up to the programmers to put the appropriate code in the appropriate functions.

**void OperatorControl()** is a function, which is activated when **Teleoperated** mode is enabled by the driver. It is used for the driving portion of the competition.

![](http://i.imgur.com/VPs856A.png)

**void Autonomous()** is another function, activated when Autonomous is enabled by the driver. It is used at the beginning of the competition.
**void Test()** is used for testing practice code
**void Practice()** is another practice function


##Custom Classes

##Using Simplerobot/ArcadeDrive as a base for your robot

##Joystick

##Victors, Talons and other Motor Controllers

