# Environment
Ubuntu 16.04 LTS

# Preparation
If you don't have git installed then install it  
```
sudo apt install git git-core
```
If your 

# Download the ROS package
```
# 
$ 

# add your user to the dialout group
$ sudo adduser <your_username> dialout

# Clone the RightHand Robotics code
$ cd ~/catkin_ws/src/
$ git clone https://github.com/RightHandRobotics/reflex-ros-pkg.git -b reflex-1-api
$ git clone https://github.com/RightHandRobotics/dynamixel_motor
$ cd ~/catkin_ws/ catkin_make

rospack find reflex_driver
rospack find reflex_msgs
rospack find reflex

​

```