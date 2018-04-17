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

### Camshift


## Y and Z Position Estimation (side to side, up and down)

![](https://github.com/phyatt16/baxter_sphere_teleop/blob/master/images/robotic_vision_project.png)

## X Position Estimation (depth)

# Commanding Robot Hand Positions

## Local Inverse Kinematics
