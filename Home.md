# Elektron robot packages

Elektron robot is [Robot Programming and Pattern Recognition Group](http://robotyka.ia.pw.edu.pl/) mobile base. This repository encloses core Elektron robot packages:
* [elektron_base](##elektron_base) -- basic robot ROS nodes,
* elektron_bringup -- ROS .launch files,
* elektron_msgs -- .msg and .srv files,
* elektron_description -- robot and its sensors meshes, urdf, example occupancy maps 
* elektron_simulation/elektron_gazebo -- gazebo .launch file, real effectors for gazebo
* elektron_tower -- temporary pkg containing Tower real effector,
* elektron_navigation -- navigation stack config files,
* elektron_control -- ros_controllers config files for robot and gazebo,
* rapp_api_elektron -- Elektron API interfacing, ROS services to RappRobots library, 
* elektron_apps/elektron_Rapps -- Exemplary Rapps for Elektron robot 

and an metapackage elektron_pkgs.

##elektron_base

Contains core robot nodes grouped in subfolders: control_subsystem,
virtual_effectors, virtual_receptors, real_receptors, real_effectors. The division is based on Embodied Agent approach []. There are separate real receptors and effectors for simulation and real robot. Appropriate nodes are being launched either supporting real robot environment:
`roslaunch elektron_bringup elektron_robot`
, or supporting gazebo simulation:
`roslaunch elektron_gazebo elektron_world`
  