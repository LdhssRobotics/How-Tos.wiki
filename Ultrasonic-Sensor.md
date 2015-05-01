By: Bravween Perumalz

# Intro

Sound is a natural phenomenon which allows us to recognize our surroundings without physical contact over a wide distance. This phenomenon is produced by simply causing the air to vibrate creating waves. Ultrasonic sensors produce over 20 000 Hz which humans are unable to hear. They're very commonly used to measure distances because they are inexpensive and very easy to handle. These sensors emit a sound wave which bounces off of objects creating an echo which the sensor picks up. By measuring time intervals, between sending the sound wave and receiving echos, the sensor can determine the distance of the target. They are used for avoiding obstacles, navigating, and positioning the robot.  
![](https://www.bananarobotics.com/shop/image/cache/data/sku/BR/0/1/0/0/2/BR010020-HC-SR04-Ultrasonic-Distance-Sensor-Module/HC-SR04-Ultrasonic-Distance-Sensor-Module-600x600.png)

# Wiring

The sensor uses a 4 pin wire which connects to the roboRIO. As seen in the picture above, the sensor contains 4 pins each pin has a different function. VCC means 5 volts of power, TRIG sends out a pulse of sound, Echo receives the pulse, and GRND is the ground pin. All 4 of these pins gets connected to the digital input/output port (DIO) of the roboRIO.

![](http://www.fightingpi.org/Resources/Controls/Alpha/2015_Pictures/roboRIO%20Top.png)

The sensor takes up 2 DIO ports. Three of the pins from the sensor take up 1 port of the DIO while the last pin takes up another port of its own.

# Programming
For basic programming go to [https://github.com/LdhssRobotics/How-Tos/wiki/Basic-Programming](https://github.com/LdhssRobotics/How-Tos/wiki/Basic-Programming)

##Declare the ultrasonic class and give it a name. Once that is done, declare which ports the sensor is connected to on the roboRIO
![](http://imgur.com/0f6tkMB.png)