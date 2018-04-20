This outlines the theory behind how the code works and what OpenCV functions are used. It is most intuitive to split up the algorithm into 2 sections:

* Operator Hand Position Estimation
* Commanding Robot Hand Positions

# Operator Hand Position Estimation

## Sphere Tracking
The approach used for ball tracking entails thresholding the HSV image to create a black and white image that is black everywhere except where the bright colored sphere is. I assume beforehand that I know which color will be in which hand (blue in left, red in right).

### HSV Thresholding
Since I know beforehand which colors I am looking for, I create 2 separate images: one that is looking for the blue ball and one that is looking for the red ball. A very simple tutorial on HSV image thresholding can be found [here](http://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_imgproc/py_colorspaces/py_colorspaces.html).

Once we have thresholded the image to find only the desired ball, the image looks something like this:

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQCGBU_H39lncbgIn3ujyNmV8nv63m4WICo5AU8wy71Hk8T8zpYnw)

With a black and white image of only our ball, we are now ready to do Camshift.

### Camshift
Camshift is a tracking algorithm that simply seeks to find a window which contains the greatest density of points. In our case, Camshift will be used to find the window which contains the greatest density of white points in our black and white image. Camshift was used because it allowed this window to grow and shrink with the ball as the ball changed depth. Meanshift does not allow the window size to change.

The best tutorial on the use of Camshift can be found [here](https://docs.opencv.org/3.4.1/db/df8/tutorial_py_meanshift.html).

Because we are tracking 2 separate spheres, we create 2 camshift trackers (one for the left and one for the right). To initialize the trackers, we take the very first image captured by the camera and assign the window for the left sphere to contain the entire left half of the image. Likewise, the right sphere tracker contains the entire right half of the image. We then run several hundred iterations of camshift tracking on that same image in order to shrink the tracking window down to the size of the ball. The result is visualized below.

![](https://github.com/phyatt16/baxter_sphere_teleop/blob/master/images/robotic_vision_project.png)


## Y and Z Position Estimation (side to side, up and down)
We assume that the operator starts with their hands out at their sides. This is necessary so we can calculate the "wingspan" of the operator and also establish where their coordinate frame is. Since we are going to scale the operator's wingspan to the robot's, we don't need to know the operator's wingspan in meters. We simply find the scale factor that converts from the operator's wingspan in pixels to the robot's wingspan in meters:

`wingspan_pixels = right_tracked_point[0] - left_tracked_point[0]`

`xy_scale_factor = 2.0 / wingspan_pixels`

Given the pixel positions of the 2 spheres, we can establish the pixel position of the center of the person like this:

`height_pixels = 0.5*(right_tracked_point[1] + left_tracked_point[1])`

`midpoint = [left_tracked_point[0] + self.wingspan_pixels / 2.0, self.height_pixels]`

We establish the coordinate frame of the person to be the same as the robot's (Y to their left, Z up, X out the belly). The midpoint has been visualized as a white box, and the coordinate frame has been visualized in the image below:

![](https://github.com/phyatt16/baxter_sphere_teleop/blob/master/images/robotic_vision_project_with_frame.png)



Using this xy_scale_factor and midpoint information we can convert u,v pixel positions to Y,Z positions using the following relationship:

`Y = xy_scale_factor * (right_tracked_point[0] - midpoint[0])`

`Z = -xy_scale_factor * (right_tracked_point[1] - midpoint[1])`


 

## X Position Estimation (depth)
To estimate the change in depth, we use the change in pixel area. The theoretical underpinning for this comes from similar pyramids, as well as the pinhole camera model. Below is a derivation of the law of similar pyramids which relates areas of different cross sections of pyramids.

![](https://github.com/phyatt16/baxter_sphere_teleop/blob/master/images/similar_pyramids.png)

Below is a derivation for finding a change in depth given a change in areas:

![](https://github.com/phyatt16/baxter_sphere_teleop/blob/master/images/depth_from_area.png)

So, given initial areas from the first frame, we can find the depth (X) in meters using the equation:

`x = K*(1.0/sqrt(initial_area) - 1.0/sqrt(area))`

Where K is a gain that I found empirically, but theoretically should be:

`K = f*sqrt(A)`

Where f is the focal length in meters and A is the actual profile area of the sphere in meters.

This math assumes that the optical axis is going straight through the object whose area we are measuring, which is not always the case, but it gives reasonable results anyways.

# Commanding Robot Hand Positions

## Local Inverse Kinematics
Once desired XYZ positions for the robot hands are specified, it is necessary to find appropriate joint level commands to get the robot's hands to those positions. For safety, I chose to send joint position goals to the robot (instead of velocities or torques). Rather than use an inverse kinematics solver to find joint positions, I chose to use a local inverse kinematics algorithm. The local inverse kinematics algorithms can essentially be thought of as virtually servoing towards the goal for a fixed time, then using the virtual joint angles at the end of the fixed time as the solution to the inverse kinematics algorithm.

One nice quality of this local inverse kinematics approach is that joint angle solutions are likely to be close to initial joint angles. This is important when trying to mimic a human. Also, joint angle solutions can be essentially be weighted toward a specific configuration or away from undesirable configurations. This can be used to force the robot towards more natural looking poses.