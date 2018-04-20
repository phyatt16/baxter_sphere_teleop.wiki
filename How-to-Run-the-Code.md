# Code Overview
The code needed to run the sphere teleoperation demo consists of 2 files:

* robot2ik.py

* SphereTracker.py

**robot2ik.py**

This file has a ROS subscribers for each hand position. Once the subscriber receives a hand position, a local inverse kinematics algorithm is used to move the robot's hand towards the goal position. Currently, this has been implemented to move very slowly in order to avoid damage to the robot or surrounding equipment, but could be made to move much faster.

**SphereTracker.py**

This file uses the theory outlined on the "How it Works" page in order to calculate 3D hand positions given a feed from a camera. After these 3D hand positions are obtained, they are published via ROS to be used by the inverse kinematics node.

# Procedure for Running the Demo
Obviously, in order to run the demo you will need a Baxter robot, a camera, and 2 spheres. If the colors of the spheres are different, you will have to change the HSV values used in SphereTracker.py to match the colors of the new spheres.

1. Startup Baxter

Power on Baxter and run the baxter.sh shell script to set up environmental variables. Untuck Baxter's arms and move them to a neutral position.

2. Start the robot2ik node

After running the baxter.sh shell script again if in a new terminal, run the robot2ik node by simply typing "python robot2ik.py" in the directory where you have the file. This will start the inverse kinematics node. Now it is just waiting to receive 3D hand positions.

3. Start the SphereTracker node

After running the baxter.sh shell script again in in a new terminal, run the SphereTracker node by simply typing "python SphereTracker.py" in the directory where you have the file. You will have 5 seconds to position yourself in front of the camera before it will begin capturing. After getting in front of the camera, place your arms directly to your sides (making yourself into a "t"). Remain in this position until you see the image of you and the bounding boxes around the spheres. The robot should now be attempting to mimic your position.

** **NOTE** **
You should have the emergency stop ready at all times while running this demo. It is possible for the SphereTracker to lose the track of the sphere. It may command the robot hands to any point, which may damage the robot or nearby equipment. If you ever lose control of the robot - HIT THE EMERGENCY STOP BUTTON.

