# Welcome to the Programming Bots4Makers wiki!

The programming page for the _E-Learning course on Mobile Robotics for Adult Education: the fourth industrial revolution_ Erasmus + Project

## Programming Bots4Makers Autonomous Car: Creating simple geometric figures with simple sequences

The examples on this page are created in a sample project that you can find at https://github.com/E-robotics/Programming-Bots4Makers/blob/main/SampleProjects/2.Bots4Makers.Sequences.sb2 and upload to your robot.

<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/programming.png" width="768"></div>
  
  If you're familiar to computational concepts, when looking at the program in the following picture, it is possible to identify two concepts identified by "Brennan and Resnick (2012):  
  * Sequences – A set of steps or instructions that can be executed to complete a coding task, which is why it is important to define the correct order of execution of the commands since changing one of the commands could lead to completely different results;  
  * Loops - These are mechanisms that allow you to execute the same sequence several times. When solving certain problems, it is possible to identify certain patterns of repetition" [1].  
  
Thinking on a geometrical figure of a square, you can draw it as being a straight line, followed by a 90 degree turn. As we are talking about a square (4 similar sides), you can repeat that simple sequence 4 times and make your robot draw a square.  
  
In this example, looking at the RIGHT_SQUARE procedure, you can notice that you make your robot move forward, telling it for how long (in seconds) you want it to move. After those 2 seconds moving forward, you make it turn right (using the procedures we created in the previous step).
  


<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/Sequences_squares.png" width="768"></div>  
  
  
If you try to change the "wait 2 seconds" to "wait 3 seconds", what do you think will happen? Will the square be bigger or smaller than before?  
  
Why don't you try creating other geometrical figures?  
  
Try to create the following procedure to do a square with your robot.  
  * What differences are from the previous squares?  
  * Why do you repeat only 2 times if its a square (4 sides)?  
  

<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/Sequences_squares2.png" width="768"></div>  
  
-------------------------
[1] BARRADAS, R.; LENCASTRE, JOSÉ ALBERTO; SOARES, S. AND VALENTE, A. (2020). DEVELOPING COMPUTATIONAL THINKING IN EARLY AGES: A REVIEW OF THE CODE.ORG PLATFORM.IN PROCEEDINGS OF THE 12TH INTERNATIONAL CONFERENCE ON COMPUTER SUPPORTED EDUCATION - VOLUME 2: CSEDU, ISBN 978-989-758-417-6, PAGES 157-168. DOI: 10.5220/0009576801570168)