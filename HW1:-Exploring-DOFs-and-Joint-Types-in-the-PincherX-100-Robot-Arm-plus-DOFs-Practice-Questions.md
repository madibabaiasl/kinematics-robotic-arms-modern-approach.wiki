## Learning Objectives
- Identify and classify the joint types in the PincherX 100 robot arm.
- Apply Grübler’s formula to compute the robot’s total degrees of freedom (DOFs).
- Experimentally verify the calculated DOFs through Python-ROS control in both simulation and the physical robot.
- Extend the analysis to complex systems such as Boston Dynamics’ Spot and its robotic arm.

## Learning Outcomes 
After completing this homework, you will be able to:
- Describe how different joint types constrain a robot’s motion.
- Demonstrate an understanding of how theoretical DOF calculations translate into real robot movement.

## Why This Matters
This assignment puts the degrees of freedom (DOF) theory from Lesson 2 into motion. By identifying the PincherX 100’s joints and applying Grübler’s formula, you will connect mathematics to real robotic behavior, seeing how each joint adds or limits motion. Extending the same logic to Spot’s legs and arm shows how the same DOF principles govern both manipulators and walking robots. 

## PincherX 100 Robot Arm DOFs and Joint Types

**Equipment:**

- PincherX 100 Robot Arm
- Computer with PincherX control software installed

**Step 1.** Identify the joint types in the PincherX 100 robot arm and discuss how they constrain the movement of the links (**15 points**).

**Step 2.** Using Grübler’s formula that we learned in lesson 2, calculate the total DOFs of the PincherX 100 Robot Arm (do not take into account the opening and closing of the end-effector). Note that a joint connects two links and traditionally ground is considered a link (because the first joint connects the ground to the first link of the robot) (**15 points**). 

**Step 3.** Using the joint control code we had in one of the class activities, experimentally show that the robot actually has that number of DOFs. Write the code and first show it in simulation and then try it on the robot arm. Submit a video for this part (**15 points**).  

## Practice Exercises

Spot is an agile mobile robot designed by Boston Dynamics to help automate tasks that are either dangerous or tedious for humans to do. It is mostly intended to be used in construction sites, contaminated environments, power plants, and other areas. It consists of a main body with four legs, and can also have a robot arm to increase its versatility. The robot arm enables Spot to navigate harsh environments and interact with the world in various ways, such as opening doors, flipping breakers, and carrying small loads. Spot, together with its arm, can be seen in the following figures:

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

The same can be applied to other legs. Use Grubler's formula to find the degrees of freedom of the Spot robot (**20 points**). 

A diagram of the Spot's arm (Courtesy of Boston Dynamics) is shown in the photo below. Find the degrees of freedom of the arm using Grubler's formula (**20 points**):

<figure>
<p align="center">
<img width="775" height="279" alt="spot_arm" src="https://github.com/user-attachments/assets/7c465fe0-bd50-42b9-a5d3-8a874879db44" />
<figcaption> <p align="center">Spot's arm (Courtesy of Boston Dynamics). </figcaption></p>
</p>
</figure>


## Report Requirements for Homework 1

- Submit reports individually. 
- Title, Name (**5 points**)
- Meeting the requirements of each part or question above that has points in front of it. 
- Reflection: A short reflection on any interesting observations, surprises, difficulties, new directions that can be taken and any other feedback you may have (**5 points**).
- References: Note that utilizing (or not utilizing) AI should be disclosed here. You can use AI according to the allowed instances in the Syllabus. Also, 100% AI-generated content will get 0 (**5 points**).
- The codes can be submitted through a GitHub repo (with link provided) or alternatively be uploaded to/included in the submission.  

Note: This activity is eligible for "best report" and "best video" points in our reward system (**see the reward system sheet for the criteria**).