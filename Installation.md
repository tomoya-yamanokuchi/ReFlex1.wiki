# Environment
Ubuntu 16.04 LTS

# Download the ROS package
```
# If you don't have git installed
$ sudo apt install git git-core

# add your user to the dialout group
$ sudo adduser <your_username> dialout

<font color="Blue"># Clone the RightHand Robotics code</font>
$ cd ~/catkin_ws/src/
$ git clone https://github.com/RightHandRobotics/reflex-ros-pkg.git -b reflex-1-api
$ git clone https://github.com/RightHandRobotics/dynamixel_motor
$ cd ~/catkin_ws/ catkin_make

rospack find reflex_driver
rospack find reflex_msgs
rospack find reflex

​

```