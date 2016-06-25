## Dowload and build:

1. Download and unzip the package from https://github.com/enriquecoronadozu/wearami_sockets
2. The unzipped folder will have the name of *wearami_sockets_master*, change this name to *wearami_sockets* and put this folder into the source folder of the catkin workspace. 
3. Then in the terminal write catkin_make to build the package (The path of the terminal must be in the catkin workspace).

Example:

Go to main workspace directory: 

 `cd ~/catkin_ws   `
then build the packages: 

 `catkin_make  `

## Run

The package is divided in 4 progrmas:

**client.py:** Simulation of a client
**normal_server.py:** Server without using ROS

**GUI_server.py:** To obtain plot the data from a smartwatch and to save gestures.
**ros_server.py:** ROS node to obtain the data from a smartwatch and publish the information in a ROS topic

client.py and normal_server.py are to prove the socket connection. To run it use a python IDE or in the terminal go to the path where are saved and write:

`python <program_name.py>`

The same apply to run GUI_server.py

To run ros_server.py writes `rosrun wearami_sockets ros_server.py` (after executing rosrun). 

### Possible solution to problems:

When building:
- Comment the line `catkin_python_setup()` in CMakeLists.txt

When running:

Sometimes (in some computers, it seems that depends of the ROS instalation) ROS dosen't find the python program, to solve this, go in the terminal to the path of the program to execute and use:
`chmod +x <name_program.py>`

Then you can use rosrun to execute the python program.







