## Programming Bots4Makers Autonomous Car: Check Up
  
  At this point, you will have to make a change in the Wiring: THE WIRE THAT IS CONNECTED TO A6 MUST BE CHANGED TO D4 
  
To make sure every wire connection is correct, you can upload the https://github.com/E-robotics/Programming-Bots4Makers/blob/main/SampleProjects/0.Bots4Makers.Check.sb2 project to the robot.  
This project allows you to test all the cable connections in your robot, by testing every component.  
  
By observing the robot and comparing it to the expected programmed behaviour, its possible to know wich jumper cables are not well connected.  
    
When you open the project on mBlock, you should get a code like the one depicted below:  
  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/mblock.Check.png" width="768"></div>  
  
  
If you decide to go with the Arduino IDE, when you open the Check-up project (https://github.com/E-robotics/Programming-Bots4Makers/blob/main/SampleProjects/0.Bots4Makers.Check.sb2) you will get the following code:
  
  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/ArduinoIDECheckup.png" width="768"></div> 


SUGGESTED TO-DO:
ADD SCREEN CAPTURE OF UPLOAD TO ARDUINO  

The expected behaviour of your Robot, after uploading the Check-Up program and, if every wire connection is made correctly would be the following:
  
  * Both the red Led on the Arduino and the Motor Controller will light red;
  * The Arduino L led will start blinking, waiting for you to pass your hand in front of the Ultrasonic Sensor;
    
  After passing your hand in front of the Ultrasonic Sensor, the following will occur:
  * The robot will start moving forward with the RGB Led turning RED;
  * The robot will start moving backwards with the RGB Led turning GREEN;
  * The robot will start moving forward with the RGB Led turning BLUE;
  
  And then it will stop moving.
  




ADD KNOWLEDGE BASE OF POSSIBLE ERRORS

  