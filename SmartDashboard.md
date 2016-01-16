![](http://i.imgur.com/S5Agtli.png)
_By: Haowei Zheng (hw2zheng)_

##Why SmartDashboard?

![](http://s3.amazonaws.com/screensteps_live/images/Wpilib/90078/1/rendered/1F5FECD6-3295-4391-9116-04AB4EA2CB73.png?AWSAccessKeyId=AKIAJRW37ULKKSXWY73Q&Expires=1430594969&Signature=gTdWxBT8H%2BeDgk0dbyHOHlYP7YI%3D)

The SmartDashboard is a Java application made by FRC which can be used to send and receive data from the roboRIO while the robot is running, allowing users to dynamically view data from the robot. It includes many features, including a camera viewer and variable outputs. This makes for easier debugging and helps the driver better control the robot.

For example, if I wanted to test the usefulness of the Ultrasonic device of a robot, I would output the distance value that the Ultrasonic returns to the SmartDashboard, which would update in realtime and allow me to view the distance the robot is from the thing in front of the Ultrasonic.

##Sending values to SmartDashboard

Now you might be asking: How exactly do I send outputs to the SmartDashboard? It's not too hard. The SmartDashboard class in Eclipse comes with 3 different functions to output variable values to the robot.

SmartDashboard::PutNumber("Tag", value)
SmartDashboard::PutBoolean("Tag", value)
SmartDashboard::PutString("Tag", value)

Put_____ puts a widget on the SmartDashboard, which is labeled whatever value is inside "Tag", and which has a value of whatever is put inside "value". "value" can be anything, as long as the datatype of the value matches the datatype specified.

For example, code which outputs the distance from the robot, in the example above, would be written like this:

![](http://i.imgur.com/jqWAvbB.png)


This would output the range in inches, and update once every 0.05 seconds.

##Opening SmartDashboard

SmartDashboard is an application, and can be opened by searching "SmartDashboard". It can only be used on computers which are running the Driver Station, so most of the time the dashboard used will be the one on the Classmate. This can be accessed by searching "SmartDashboard" on the search function. All widgets will appear automatically when the robot is enabled.

The opened dashboard will look like this at first:

![](http://i.imgur.com/MnuEJ4v.png)

It looks a bit bland, so maybe we should switch up the layout.

##Editing Layout

You can edit the layout of the SmartDashboard to make it visually appealing. You can also add new features.

To make a background, go to **View->Add->Image** 

![](http://i.imgur.com/8nMzWUb.png)

Now right click the black image (Ensure **Editable** is checked!), and click **Properties**

![](http://i.imgur.com/FF6Cd3G.png)

Select **Image File** and **Maintain Aspect Ratio**. Now you can select image file you want as your background.

![](http://i.imgur.com/LPZjNKL.png)

Resize it until it fits

![](http://i.imgur.com/kx3OJHu.jpg)

Now you have your own personalized background!

You can also add a connection indicator, which will tell you if you are connected to the robot.

**View->Add->Connection Indicator**

It will look like this when you are not connected, and turn green if connected

![](http://i.imgur.com/YOUW2ua.jpg)

You can also add a camera, from **View->Add->USB Webcam Viewer**, which can take live feed off of a USB Camera. However, you must first adjust the IP settings in order to connect properly to the webcam.

It will look like this, and provide the drivers with live feed. It is recommended that the camera is set up in front of the robot, to give drivers extra vision.

![](http://i.imgur.com/vhN1xYo.jpg)

You can change backgrounds, add other images, and move everything around to make your own personalized SmartDashboard. It definitely looks cool, so do your best to try it out!