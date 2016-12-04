Install ROS Kinetic:

1.- Setup your sources.list:

`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu trusty main" > /etc/apt/sources.list.d/ros-latest.list'`

2.- Setup your keys:

`wget http://packages.ros.org/ros.key -O - | sudo apt-key add -`

3.- Verify Latest Debians

`sudo apt-get update`

4.- Install ROS Kinetic Desktop Full

`sudo apt-get install ros-kinetic-desktop-full`

5.- Initialize rosdep

`sudo rosdep init`

`rosdep update`

6.- Install rosinstall

`sudo apt-get install python-rosinstall`

7.- Create ROS Workspace:

`cd`

`mkdir ros_ws`

`mkdir -p ~/ros_ws/src`

8.- Source ROS Setup:

`source /opt/ros/kinetic/setup.bash`

9.- Build and Install:

`cd ~/ros_ws`

`catkin_make`

`catkin_make install`
