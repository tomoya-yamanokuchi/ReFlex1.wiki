# Environment
Ubuntu 16.04 LTS

# Download the ROS package
```
<font color="If you don't have git installed "></font>
$ sudo apt install git git-core

% 

$ cd ~/catkin_ws/src/
$ git clone https://github.com/RightHandRobotics/reflex-ros-pkg.git -b reflex-1-api
$ git clone https://github.com/RightHandRobotics/dynamixel_motor
$ cd ~/catkin_ws/ catkin_make

rospack find reflex_driver
rospack find reflex_msgs
rospack find reflex

​

```