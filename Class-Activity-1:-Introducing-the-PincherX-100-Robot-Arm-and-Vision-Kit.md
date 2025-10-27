## Overarching Objective
We will get hands-on with the PincherX 100 robot arm and vision kit, learning how to assemble, connect, and identify the robot’s mechanical and electronic components so that we can prepare it for ROS2-based control.

## Learning Outcome
By the end, you will be able to set up and safely operate the PincherX 100 robot arm and vision kit, identify its links, joints, actuators, and sensors, and explain how its hardware communicates and integrates within a ROS2 environment.

## Video version
https://youtu.be/8Q3oiBn_P7U

## Objectives
- Become familiar with the PincherX 100 robot arm and the vision kit
- Identify the robot's links, joints, actuators, and sensors

## PincherX 100 robot arm and the vision kit

For most of the projects in this class, we will use the serial robot arm, the PincherX 100, from Trossen Robotics with the vision kit for vision-based control. This robot arm is controlled by Robot Operating System (ROS), and we will use <a href="https://docs.ros.org/en/humble/index.html">ROS2 Humble</a>, which is the eighth release of ROS, and it is a long-term support (LTS) release, meaning that it will be updated and the bugs will be fixed until May 2027. We will use <a href="http://wiki.ros.org/rviz">RViz</a> as the visualization tool to visualize the state of the robot, including its position, orientation, and sensor data. Python is the preferred language, and we will use the Python-ROS API, which sits above ROS, so that even if you are not proficient with ROS, you can still control and program the robot arm. 

The robot should be fastened to an 18"x24" wooden board for stability during operation. Here are the steps to do:
- Unbox the robot arm and the vision kit
- The robot arm comes pre-installed, and all you have to do is attach the gripper (note that you can always 3D print your own gripper for the specific needs of a task). Follow the instructions in the following video to do so:

https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/0fd6e599-4834-45d3-a5b6-835b8622dd8f
<figcaption> <p align="center">How to install the gipper. Video credit: Trossen Robotics</figcaption> </p>

- Make sure to take into account the joint limits when turning the robot arm, because if you turn it beyond the joint limits, you will damage it (take this into account when programming the robot as well). The joint limits for the PincherX 100 robot arm to ensure a safe range of operation are:

<img width="645" alt="pincherx 100 joint limits" src="https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/e07001cf-6402-498b-8b78-36964f546b1c">

- Now assemble the vision kit according to the box instructions, which are straightforward. The only place that you may need help is installing the AprilTag, which is a visual fiducial (artificial feature) system. Targets can be created from an ordinary printer, while the AprilTag detection software calculates accurate 3D position, orientation, and identity of the tags in relation to the camera. Learn more about the AprilTag at the link below:

https://april.eecs.umich.edu/software/apriltag

Follow the video below to install the AprilTag (make sure that the orientation of the tag is like the video):

https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/54ee78ce-64d5-41ec-b33c-3ad464f5ea22

- The template for the hole layout is shown below:

[pincherx100-mounting template.pdf](https://github.com/madibabaiasl/modern-robotics-I-course/files/12423329/pincherx100-mounting.template.pdf)

Then use a set of M4 PEM nuts and thumb screws or 3/4” #8 Rounded Pan Head Wood Screws to fasten the robot arm to the wooden board. 

<img width="745" alt="mounting instructions" src="https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/7ffaa9ea-b089-45ee-98a6-d40c09c6e1ed">

- Now it's time to power on the robot and connect it to the computer. 

**Warning:** While the robot is powered on, exercise caution to avoid touching any cables, connectors, boards, or other electrical components onboard, as this could lead to the risk of electrical shock injury.

<img width="826" alt="connect the robot arm" src="https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/646a44a2-bba3-4bc9-96a2-124760041f3d">

Our arm is now ready for ROS installation in the next class activity. 

## PincherX 100's links, joints, actuators, and sensors

**Question 1:** Based on what we have learned in lesson 1, in terms of the kinematics design, what kind of robot is the PincherX 100? Explain.  

**Question 2:** Identify the robot's links and joints. Annotate the robot’s links/joints on the real robot (include the picture). 

The links of the PincherX 100 robot arm are actuated using the Dynamixel X-Series smart servos by ROBOTIS, where each smart servo has a motor, a control board, a gearbox, and an encoder that can fine-tune smooth joint motions. Learn more about smart servos at the link below:

https://youtu.be/U0v_0ZyX-SI

<img width="217" alt="smart servo" src="https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/d008a8d0-25e1-45aa-89a0-59b289c3124e">

These servos come with a small-sized USB communication converter (it converts USB that the computer understands to serial communication TTL/RS-485 that servos understand) that enables controlling and operating the DYNAMIXEL with the computer. It has both 3-pin connectors for TTL communication and 4-pin connectors for RS-485 communication (two different methods used for data transmission in electronic systems). 

**Question 3:** What is the communication used in the PincherX 100 and why (note that the type of communication is dependent on the servo model used, but you can see that from the connected pins)? 

![u2d2_separate_ttl_485](https://github.com/madibabaiasl/modern-robotics-I-course/assets/118206851/384fba32-35bd-4ead-a94b-f47a76dbaa58)
<figcaption> <p align="center">Photo credit: ROBOTIS</figcaption> </p>

If you need more information about the U2D2 controller, refer to the website below:

https://emanual.robotis.com/docs/en/parts/interface/u2d2/

Now let's talk about the sensors. As mentioned earlier, the smart servos have embedded encoders that provide feedback on the position, velocity, and torque of the motor. This feedback is used to control the motor and to ensure that it operates within its safe operating limits. 

**Question 4:** According to lesson 1, what kind of sensor is this encoder? 

The other sensor that we will use in this course is the camera and the vision kit that comes with it. This sensor will allow us to add a computer vision component to our robot setup to perform different tasks that need that extra eye. The camera that we will use is the Intel D415 RealSense Depth Camera, which features 1920x1080 resolution at 30fps with a 65° × 40° field of view and an ideal range of 0.5m to 3m.

**Question 5:** According to lesson 1, what kind of sensor is this camera? 

**Question 6:** According to lesson 1, what is the main limitation of a single camera and how do you think this camera solves it? Show with a simple diagram. 

## Report Requirements for Class Activity 1
After completing this activity, **each** student should write and submit a short report in PDF format to this activity via Canvas. You can use the text editor of your choice to write the report (Word, Google Docs, LateX), but all reports should have the following titles and sections:
- **Title, Name** (5 points)
- **Introduction**: Briefly explain the purpose of the activity (15 points).
- **Materials and Setup**: Make sure to include photos of your setup (20 points).  
- **Answers to Embedded Questions**: Make sure to include photos/diagrams when needed. There are **6** embedded questions that need to be answered (5 points each/30 points total). 
- **Reflection**: A short reflection on any interesting observations, surprises, or difficulties (20 points).  
- **References**: Note that utilizing (or not utilizing) AI should be disclosed here. You can use AI tools according to the allowed instances in the Syllabus. Also, 100% AI-generated content will get 0 (10 points).

**Note: This activity is eligible for "best report" points in our reward system.**