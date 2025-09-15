## Objectives of HW1

- Understanding the concept of DOFs and different joint types using the PincherX 100 Robot Arm
- Being able to calculate the DOFs for different types of robots and mechanisms

Here are some implementations by students in the previous semesters in case you are interested:

https://youtu.be/RYROSBkbkp8

## PincherX 100 Robot Arm DOFs and Joint Types

**Equipment:**

- PincherX 100 Robot Arm
- Computer with PincherX control software installed

**Step 1.** Identify the joint types in the PincherX 100 robot arm and discuss how they constrain the movement of the links (20 points).

**Step 2.** Using Grübler’s formula that we learned in lesson 2, calculate the total DOFs of the PincherX 100 Robot Arm (do not take into account the opening and closing of the end-effector). Note that a joint connects two links and traditionally ground is considered a link (because the first joint connects the ground to the first link of the robot) (20 points). 

**Step 3.** Using the joint control code we had in one of the class activities, experimentally show that the robot actually has that number of DOFs. Write the code and first show it in simulation and then try it on the robot arm. Submit a video for this part (20 points).  

## Practice Exercises

1. Spot is an agile mobile robot designed by Boston Dynamics to help automate tasks that are either dangerous or tedious for humans to do. It is mostly intended to be used in construction sites, contaminated environments, power plants, and other areas. It consists of a main body with four legs, and can also have a robot arm to increase its versatility. The robot arm enables Spot to navigate harsh environments and interact with the world in various ways, such as opening doors, flipping breakers, and carrying small loads. Spot, together with its arm, can be seen in the following figures:

<figure>
<p align="center">
<img width="584" height="192" alt="spot_boston_dyn" src="https://github.com/user-attachments/assets/df8260cb-45e3-412f-a9bd-5ef1cc0aa514" />
<figcaption> <p align="center">Spot quadruped robot with arm from Boston Dynamics. </figcaption></p>
</p>
</figure>

For your attention, I have shown joints and links in one leg as follows:

<figure>
<p align="center">
<img width="423" height="441" alt="spot_robot" src="https://github.com/user-attachments/assets/e7369d54-872f-4c4a-bc9a-8666cc166acb" />
<figcaption> <p align="center">Joints and links of one leg of spot. </figcaption></p>
</p>
</figure>

The same can be applied to other legs:
- Use Grubler's formula to find the degrees of freedom of the Spot robot (points). 
- Diagram of the Spot's arm (Courtesy of Boston Dynamics) is shown in the photo below. Find the degrees of freedom of the arm using Grubler's formula (points):


<figure>
<p align="center">
<img width="775" height="279" alt="spot_arm" src="https://github.com/user-attachments/assets/7c465fe0-bd50-42b9-a5d3-8a874879db44" />
<figcaption> <p align="center">Spot's arm (Courtesy of Boston Dynamics). </figcaption></p>
</p>
</figure>


1. Three identical SRS open-chain arms are grasping a common object, as shown in the figure below:

<figure>
<p align="center">
<img width="465" alt="SRS arms grasping a common object" src="https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/7462e269-1945-4462-bf23-85136c41bb0c">
<figcaption> <p align="center">Three cooperating SRS arms grasping a common object. Exercise is from the Modern Robotics book by Frank Park and Kevin Lynch. </figcaption></p>
</p>
</figure>


Find the number of degrees of freedom of this system using Grubler's formula. Verify that (just for yourself) it actually has that many DOFs (20 points). 

2. Write a Python program that gets the number of degrees of freedom of a single body (m), number of bodies (N), number of joints (J), and number of joints with 1, 2, and 3 DOFs as inputs from the user and prints out the number of degrees of freedom of that mechanism. Numerically, verify that your program works using the above examples. **Useful hint:** If you needed to change a string to an integer, do so using the int() function (20 points). 

## Guidelines for Lab 4 report

- Submit one report per person (disclose all your collaborators including the AI ones) through Canvas. The report will be graded based on clarity, correctness of calculations, completeness of the experimental results (including the code, simulation, and video demonstration), and the overall presentation of the report. Please see above for points for each part. 
- The codes can be submitted through a GitHub repo (with link provided) or alternatively be uploaded to the submission.  
- Reports are due **one week after the class** that they completed. You can submit the report one week later than the due date for half credit.

Pat yourself on the back for completing Lab 4! You've done a fantastic job.