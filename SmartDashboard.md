![](http://i.imgur.com/S5Agtli.png)
_By: Haowei Zheng (Hiceratops)_

##Why SmartDashboard?

The SmartDashboard is a Java application made by FRC which can be used to send and receive data from the roboRIO while the robot is running, allowing users to dynamically view data from the robot. It includes many features, including a camera viewer and variable outputs. This makes for easier debugging and helps the driver better control the robot.

For example, if I wanted to test the usefulness of the Ultrasonic device of a robot, I would output the distance value that the Ultrasonic returns to the SmartDashboard, which would update in realtime and allow me to view the distance the robot is from the thing in front of the Ultrasonic.

##Sending values to SmartDashboard

Now you might be asking: How exactly do I send outputs to the SmartDashboard? It's not too hard. The SmartDashboard class in Eclipse comes with 3 different functions to output variable values to the robot.

SmartDashboard::PutNumber("Tag", value)
SmartDashboard::PutBoolean("Tag", value)
SmartDashboard::PutString("Tag", value)

Put_____ puts a widget on the SmartDashboard, which is labeled whatever value is inside "Tag", and which has a value of whatever is put inside "value". "value" can be anything, as long as the datatype of the value matches the datatype specified.

For example, code which outputs the distance from the robot, in the example above, would be written like this:

After sending the code to the robot, the SmartDashboard will look like this:

##Opening SmartDashboard

Must be opened in the driver station

##Editing Layout

You can edit the layout of the SmartDashboard to make it visually appealing, as well as adding more features.

Add Image, send to back.

Add Connection Indicator, red or green.

Add camera.