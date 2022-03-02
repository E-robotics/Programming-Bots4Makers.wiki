# Welcome to the Programming Bots4Makers wiki!

The programming page for the _E-Learning course on Mobile Robotics for Adult Education: the fourth industrial revolution_ Erasmus + Project

## Tunning the motors
  
If your Checkup was correct, you have noticed that your robot goes forward but not necessarilly in a straight line.  
This has to do with the power of your battery and with the energy distribution that is done by the L298 motor controller module.
  
Moving forward, backwords and turning left and right will be your next goals.  
Starting this task, your next step is to tweak your motors so that the robot goes forward and backwards in the most correct possible way.
  
Lets start with moving forward...  
Pick 2 motorFRONT blocks from the Data & Blocks group (see next picture) and place them inside the Forever block.  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/data_n_blocks.png" width="300"></div>
  
  
When you do so, you should get something like the code in the next picture...  
  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/motorFront130.png" width="500"></div>
  
Now, upload the project to your robot.  
Instead of doing all the things that it did in the Checkup and simply will only be moving forward. It does so, because you are telling the robot to "forever turn motor 1 and motor 2 forward". So.. that's what it does.   
  
Now its time to fine tune the speeds so that your robot will move forward as straight as possible.  
To do so, you have to remember three simple things:  
* In the motorFRONT blocks, the first number represents the motor number and the second, represents the speed;  
* Motor number 1 is the one in the right side and motor number 2 is the one on the left side.  
* Speed values can be between 0 and 255. This fact has to do with the fact that arduino nano uses an 8 bit system in Pulse Width Modulation, or PWM, a technique for getting analog results with digital means.
  
  
But... how do I do it? - you're asking... easy...  Check the following table and try different values until you correct the trajectory.  
  
| What your robot is doing | What you should do |
| ----------- | ----------- |
| Moving forward but doing curves to the right side | Reduce the value of motor number 2 speed |
| Moving forward but doing curves to the left side | Reduce the value of motor number 2 speed |
<P>

Now, take your motorFRONT blocks out of the Forever block and place them aside.  
Next step is to pick 2 motorREVERSE blocks from the Data & Blocks group and place them inside the Forever block.  
  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/motorreverse130.png" width="500"></div>
  
Once you upload the new program to your robot, it will start to move backwards. But... like you found out in the moving forward exercise, also in the moving backwards, your robot will not describe a straight line.  
Check the following table and try different values until you correct the trajectory.  
  
| What your robot is doing | What you should do |
| ----------- | ----------- |
| Moving forward but doing curves to the right side | Reduce the value of motor number 1 speed |
| Moving forward but doing curves to the left side | Reduce the value of motor number 2 speed |
<P>
As you can see, the process is the same but, as your robot is moving backwards, the number of the motor you have to change is reversed also.  
  
  
Now that you have fine tunned your engines, you will have to program it to turn left and right.  
To do so, build the following code in your mBlock project and test it.  

<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/Rotation.png" width="500"></div>
  
To with side does your robot turn? Left? Yes.. It should turn to the left side...  
But.. it doesnt turn exactly 90 degrees left...  
Check the following table and try different values until you manage to put the robot to make an almost perfect 90º turn.  
  
| What your robot is doing | What you should do |
| ----------- | ----------- |
| Turning to the left side, more than 90º | Reduce the value of the first wait block |
| Turning to the left side, less than 90º | Increase the value of the first wait block |
<P>
NOTE: Depending on your battery, the values usually range from 0.25 s to 0.35 s.  
  
Now, you need to create new blocks to make the robot turn right.  
Don't forget that you should not delete the older blocks. Just move them aside.    
  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/Rotation2.png" width="500"></div>
  
Don't forget to fine-tune the right turn also.  
  
To give the sets of blocks you created a name (aka creating new procedures), you should go to Data & Blocks and click the Make a Block button.  
  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/makeablock.png" width="500"></div>
  
  
At the end of this stage, you should have created these 4 new blocks that you can use in the next steps.  
  
<div style="text-align:center"><img src="https://github.com/E-robotics/Programming-Bots4Makers/blob/main/Wiki/Images/basicMovements.png" width="768"></div>
