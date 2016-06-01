<img src="http://robotyka.ia.pw.edu.pl/images/robots/elektron/thumb.jpg" alt="elektron_robot incon" align="right"  width="350" />

## List of contents
1. [Repository contents](#repository-contents)
2. [Brief packages description](#brief-packages-description)
3. [Compilation and installation](#compilation-and-installation)
4. [Elektron launching scenarios](#elektron-launching-scenarios)
5. <a href="http://robotyka.ia.pw.edu.pl/robots/elektron/" target="_blank">Elektron movies</a>
6. [ROS interfaces](https://github.com/dudekw/elektron/wiki/#ros-interfaces)

## Repository contents
Elektron robot is [Robot Programming and Pattern Recognition Group](http://robotyka.ia.pw.edu.pl/) mobile base. This repository encloses core Elektron robot packages:
* [elektron_base](#elektron_base) - basic robot ROS nodes,
* [elektron_bringup](#elektron_bringup) - ROS .launch files,
* [elektron_msgs](#elektron_msgs) - .msg and .srv files,
* [elektron_description](#elektron_description) - robot and its sensors meshes, urdf, example occupancy maps 
* [elektron_gazebo](#elektron_gazebo) - gazebo .launch file, real effectors for gazebo
* [elektron_tower](#elektron_tower) - Elektron tower real effector controller,
* [elektron_navigation](#elektron_navigation) - navigation stack config files,
* [elektron_control](#elektron_control) - ros_controllers config files for robot and gazebo,
* [rapp_api_elektron](#rapp_api_elektron) - Elektron API interfacing, ROS services to RappRobots library, 
* [elektron_rapps](#elektron_rapps) - Exemplary Rapps for Elektron robot 

and an metapackage elektron_pkgs.

## Brief packages description

### elektron_base

Contains core robot nodes grouped in subfolders: control_subsystem,
virtual_effectors, virtual_receptors, real_receptors, real_effectors. The division is based on Embodied Agent approach []. There are separate real receptors and effectors for simulation and real robot. Appropriate nodes are being launched either supporting real robot environment:<br/>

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

### elektron_gazebo
Enables simulation of Elektron robot in gazebo simulator. Contains launch files, scripts and exemplary worlds.  **Supported Gazebo version > 5**.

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
_To do_
### elektron_control
_To do_
### rapp_api_elektron
_To do_
### elektron_rapps
_To do_