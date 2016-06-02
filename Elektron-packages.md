## List of contents
1. [Repository contents](#repository-contents)
2. [Brief packages description](#brief-packages-description)

## Repository contents
Elektron robot is [Robot Programming and Pattern Recognition Group](http://robotyka.ia.pw.edu.pl/) mobile base. This repository encloses core Elektron robot packages:
* [elektron_base](#elektron_base) - basic ROS nodes of the robot (with submodule [elektron-real-effectors](https://github.com/dudekw/elektron-real-effectors/wiki)),
* [elektron_bringup](#elektron_bringup) - ROS .launch files,
* [elektron_msgs](#elektron_msgs) - .msg and .srv files,
* [elektron_description](#elektron_description) - robot and its sensors meshes, urdf, example occupancy maps 
* [elektron-simulation](#elektron-simulation) - it's a submodule that consists of gazebo launch and world files, it also provides real effectors for gazebo,
* [elektron_tower](#elektron_tower) - Elektron tower real effector controller,
* [elektron_navigation](#elektron_navigation) - navigation stack config files,
* [elektron_control](#elektron_control) - ros_controllers config files for robot and gazebo,
* [rapp_api_elektron](https://github.com/dudekw/rapp-api-elektron/wiki) - Elektron API interface to RappRobots library, 
* [elektron_rapps](#elektron_rapps) - Exemplary Rapps for Elektron robot 

and an metapackage elektron_pkgs.

## Brief packages description

### elektron_base

Contains core robot nodes grouped in subfolders: control_subsystem,
virtual_effectors, virtual_receptors, real_receptors, [elektron-real-effectors](https://github.com/dudekw/elektron-real-effectors/wiki). The division is based on Embodied Agent approach []. There are separate real receptors and effectors for simulation and real robot. Appropriate nodes are being launched either supporting real robot environment:<br/>

`roslaunch elektron_bringup elektron_robot.launch`<br/>

, or supporting gazebo simulation:<br/>

`roslaunch elektron_gazebo elektron_world.launch`<br/>

### elektron_bringup
Contains Elektron robot launch files. There are two core launching files: 
* elektron_robot.launch - starts complex real elektron robot system,


* elektron_minimal.launch - starts only Elektron base ROS nodes and sensor nodes,

In launch/include directory, there are core launch files.

### elektron_msgs
Defines Elektron robot communication interfaces. It contains .msg and .srv files.  

### elektron_description
Specifies Elektron robot compartments and their phisical parameters. This package contains:
* `meshes` - 3D models of Elektron sensors and Elektron base,
* `robots` - Possible elektron base configuration descriptions,
* `urdf` - Sensors and other compartments of Elektron base macros,

### elektron-simulation
Enables simulation of Elektron robot in gazebo simulator. Contains launch files, scripts and exemplary worlds.  **Supported Gazebo version > 5**. Detailed description of Elektron simulation package can be found in elektron-simulation [wiki](https://github.com/dudekw/elektron-simulation/wiki). 

### elektron_tower
Elektron tower core driver. Publishes ROS service of _moveTower_ type to control Elektron tower device. The device address is specified in param/elektron_tower.yaml file.  

Exemplary console call:<br/>
```
rosservice call /re_moveTowerJoint "yaw: 1.0
pitch: 2.0
moveJoints:
- 'yaw'" 
```
**This call will set only yaw orientation of tower**. One needs to specify joints names in _moveJoints_ element. Controller will set joints that were specified in _moveJoints_ field only.
 
### elektron_navigation

This package consists of several configuration files for ROS navigation stack packages.

### elektron_control

Elektron is controlled by several efford controllers, position controllers and base controller. This package consists of ros_control configuration files, controllers urdf files and launch files.


### elektron_rapps

This package encloses exemplary applications for Elektron robot. Applications use RAPP system and its libraries to make Elektron robot fulfill desired goals.