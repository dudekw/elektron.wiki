# Elektron robot packages
<img src="http://robotyka.ia.pw.edu.pl/images/robots/elektron/thumb.jpg" alt="elektron_robot incon" align="right"  width="350" />

## List of contents
1. [Repository contents](#repository-contents)
2. [Brief packages description](#brief-packages-description)
3. [Compilation and installation](#compilation-and-installation)
4. [Elektron launching scenarios](#elektron-launching-scenarios)
5. <a href="http://robotyka.ia.pw.edu.pl/robots/elektron/" target="_blank">Elektron movies</a>

## Repository contents
Elektron robot is [Robot Programming and Pattern Recognition Group](http://robotyka.ia.pw.edu.pl/) mobile base. This repository encloses core Elektron robot packages:
* [elektron_base](#elektron_base) - basic robot ROS nodes,
* [elektron_bringup](#elektron_bringup) - ROS .launch files,
* [elektron_msgs](#elektron_msgs) - .msg and .srv files,
* [elektron_description](#elektron_description) - robot and its sensors meshes, urdf, example occupancy maps 
* [elektron_gazebo](#elektron_gazebo) - gazebo .launch file, real effectors for gazebo
* [elektron_tower](#elektron_tower) - temporary pkg containing Tower real effector,
* [elektron_navigation](#elektron_navigation) - navigation stack config files,
* [elektron_control](#elektron_control) - ros_controllers config files for robot and gazebo,
* [rapp_api_elektron](#rapp_api_elektron) - Elektron API interfacing, ROS services to RappRobots library, 
* [elektron_rapps](#elektron_rapps) - Exemplary Rapps for Elektron robot 

and an metapackage elektron_pkgs.

## Brief packages description
1. [elektron_base](#elektron_base) - basic robot ROS nodes,
2. [elektron_bringup](#elektron_bringup) - ROS .launch files,
3. [elektron_msgs](#elektron_msgs) - .msg and .srv files,
4. [elektron_description](#elektron_description) - robot and its sensors meshes, urdf, example occupancy maps 
5. [elektron_gazebo](#elektron_gazebo) - gazebo .launch file, real effectors for gazebo
6. [elektron_tower](#elektron_tower) - temporary pkg containing Tower real effector,
7. [elektron_navigation](#elektron_navigation) - navigation stack config files,
8. [elektron_control](#elektron_control) - ros_controllers config files for robot and gazebo,
9. [rapp_api_elektron](#rapp_api_elektron) - Elektron API interfacing, ROS services to RappRobots library, 
10. [elektron_rapps](#elektron_rapps) - Exemplary Rapps for Elektron robot 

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

## Compilation and installation
1. Clone this repository<br/>
`mkdir -p ~/rapp/robots/src`<br/>
`cd ~/rapp/robots/src`<br/>
`git clone https://github.com/dudekw/elektron.git`<br/>
`cd elektron`<br/>
`git submodule update --init`<br/>
**Attention!** <br/>
> **If you don't need _rapp-api-elektron_ pkg instead of:**<br/>
> `git submodule update --init`<br/>
> **, call:**<br/>
> `git submodule update --init -- gazebo_ros_pkgs elektron_base/real_effectors/src/nf elektron_base/real_effectors/src/serialcomm`

2. Install catkin tools:<br/>
`sudo apt-get install python-catkin-tools`

3. Source ros distribution pkgs<br/>
`source /opt/ros/<your_distro>/setup.bash`<br/>

4. If repo contains _rapp-api-elektron_ submodule, source RAPP-API:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>
> following Rapp Project convention should be:
> `source ~/rapp/rapp-api/install/setup.bash`

5. Build and install packages <br/>
`cd ..`<br/>
`catkin init`<br/>
`catkin config --install`<br/>
`catkin build`<br/>
> You can build and install packages using _catkin_make_isolated_ also: <br/>
> `cd ~/rapp/robots` <br/>
> `catkin_make_isolated --install`<br/>

## Elektron launching scenarios
1. [Simulation](#simulation)
2. [Real robot](#real-robot)

### Simulation
1. Source elektron workspace:<br/>
`source ~/rapp/robots/install/setup.bash`<br/>

2. Source RAPP-API workspace **(IF repo contains _rapp-api-elektron_ submodule)**:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>

3. Launch gazebo simulation:<br/>
`roslaunch elektron_gazebo elektron_world.launch`<br/>
 
### Real robot
1. Source elektron workspace:<br/>
`source ~/rapp/robots/install/setup.bash`<br/>
> If compiled by [catkin_make](#catkin_make): 
> `source ~/rapp/robots/install_isolated/setup.bash`

2. Source RAPP-API workspace **(IF repo contains _rapp-api-elektron_ submodule)**:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>

3. Launch gazebo simulation:<br/>
`roslaunch elektron_bringup elektron_robot.launch`<br/>