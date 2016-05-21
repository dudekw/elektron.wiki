# Elektron robot packages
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

## Compilation and installation
**If you are going to use this repository in RAPP Project applications developement, I suggest to download and run following installation script:**<br/>
`wget -O install-elektron.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/install-elektron.sh`<br/>
`chmod +x install-elektron.sh`<br/>
`./install-elektron.sh`<br/>
It installs Elektron, rapp-api and rapp-robots-api repositories. This script needs sudo permissions, so you may want to check the scripts instructions.
> To update rapp workspaces run:<br/>
> `wget -O update-elektron.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/update-elektron.sh`<br/>
> `chmod +x update-elektron.sh`<br/>
> `./update-elektron.sh`<br/>

Otherwise follow these instructions:<br/>

1. Clone this repository<br/>
`mkdir -p ~/rapp/robots/src`<br/>
`cd ~/rapp/robots/src`<br/>
`git clone https://github.com/dudekw/elektron.git`<br/>
`cd elektron`<br/>
`git submodule update --init -- gazebo_ros_pkgs elektron_base/real_effectors/src/nf elektron_base/real_effectors/src/serialcomm`<br/>
**Attention!** <br/>
> **If you need _rapp-api-elektron_ pkg, you need to call additionally:**<br/>
> `git submodule update --init --  rapp-api-elektron`
> **If you need _netusb_camera_driver_ pkg, you need to call additionally:**<br/>
> `git submodule update --init -- netusb_camera_driver`

2. Install catkin tools:<br/>
`sudo apt-get install python-catkin-tools`

3. Source ros distribution pkgs<br/>
`source /opt/ros/<your_distro>/setup.bash`<br/>

4. If repo contains _rapp-api-elektron_ submodule, source RAPP-API:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>
> following Rapp Project convention should be:<br/>
> `source ~/rapp/rapp-api/install/setup.bash`

5. Build and install packages <br/>
`cd ../..`<br/>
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
1. Source RAPP-API workspace **(IF repo contains _rapp-api-elektron_ submodule)**:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>
> following Rapp Project convention should be: <br/>
> `source ~/rapp/rapp-api/install/setup.bash`

2. Source elektron workspace:<br/>
`source ~/rapp/robots/install/setup.bash`<br/>

3. Launch gazebo simulation:<br/>
`roslaunch elektron_gazebo elektron_world.launch`<br/>
 
### Real robot
1. Source RAPP-API workspace **(IF repo contains _rapp-api-elektron_ submodule)**:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>
> following Rapp Project convention should be: <br/>
> `source ~/rapp/rapp-api/install/setup.bash`

2. Source elektron workspace:<br/>
`source ~/rapp/robots/install/setup.bash`<br/>
> If compiled by [catkin_make](#catkin_make): <br/>
> `source ~/rapp/robots/install_isolated/setup.bash`

3. Launch gazebo simulation:<br/>
`roslaunch elektron_bringup elektron_robot.launch`<br/>

## ROS interfaces
1. [Topics](https://github.com/dudekw/elektron/wiki/#topics)<br/>
2. [Services](https://github.com/dudekw/elektron/wiki/#services)<br/>

Enabled ROS Interfaces for default launch configuration of Elektron robot **SIMULATOR**:

### Topics:<br/>
   **Laser:**

   /laser_scan<br/>

   **Head camera:**

   /head_camera_rgb/camera_info<br/>
   /head_camera_rgb/image_raw<br/>
   /head_camera_rgb/parameter_descriptions<br/>
   /head_camera_rgb/parameter_updates<br/>

   **Bottom Kinect:**

   /bottom_kinect/depth/camera_info<br/>
   /bottom_kinect/depth/image_raw<br/>
   /bottom_kinect/depth/points<br/>
   /bottom_kinect/parameter_descriptions<br/>
   /bottom_kinect/parameter_updates<br/>
   /bottom_kinect/rgb/camera_info<br/>
   /bottom_kinect/rgb/image_raw<br/>

   **Top kinect:**

   /tower_top_kinect/depth/camera_info<br/>
   /tower_top_kinect/depth/image_raw<br/>
   /tower_top_kinect/depth/points<br/>
   /tower_top_kinect/parameter_descriptions<br/>
   /tower_top_kinect/parameter_updates<br/>
   /tower_top_kinect/rgb/camera_info<br/>
   /tower_top_kinect/rgb/image_raw<br/>

   **Robot control:**

   /elektron/joint_states<br/>
   /elektron/mobile_base_controller/cmd_vel<br/>
   /elektron/mobile_base_controller/odom<br/>
   /tower/head_pitch_position_controller/command<br/>
   /tower/head_pitch_position_controller/pid/parameter_descriptions<br/>
   /tower/head_pitch_position_controller/pid/parameter_updates<br/>
   /tower/head_pitch_position_controller/state<br/>
   /tower/head_yaw_position_controller/command<br/>
   /tower/head_yaw_position_controller/pid/parameter_descriptions<br/>
   /tower/head_yaw_position_controller/pid/parameter_updates<br/>
   /tower/head_yaw_position_controller/state<br/>
   /initialpose<br/>

   **Gazebo:**

   /gazebo/link_states<br/>
   /gazebo/model_states<br/>
   /gazebo/parameter_descriptions<br/>
   /gazebo/parameter_updates<br/>
   /gazebo/set_link_state<br/>
   /gazebo/set_model_state<br/>

   **TF:**

   /tf<br/>
   /tf_static<br/>

### Services:<br/>

   **Elektron agent:**

   /moveStop<br/>
   /moveTowerJoint<br/>
   /moveVel<br/>
   /rapp_capture_image<br/>
   /rapp_getRobotPose<br/>
   /rapp_getTransform<br/>
   /rapp_lookAtPoint<br/>
   /rapp_moveAlongPath<br/>
   /rapp_moveJoint<br/>
   /rapp_moveStop<br/>
   /rapp_moveTo<br/>
   /rapp_moveVel<br/>
   /rapp_setGlobalPose<br/>
   /rapp_takePredefinedPosture<br/>
   /re_moveTowerJoint<br/>

   **Bottom Kinect:**

   /bottom_kinect/set_camera_info<br/>
   /bottom_kinect/set_parameters<br/>

   **Top Kinect:**

   /tower_top_kinect/set_camera_info<br/>
   /tower_top_kinect/set_parameters<br/>

   **Head camera:**

   /head_camera_rgb/set_camera_info<br/>
   /head_camera_rgb/set_parameters<br/>

   **ROS nodes:**

   /control_subsystem_estimator/get_loggers<br/>
   /control_subsystem_estimator/set_logger_level<br/>
   /control_subsystem_estimator/tf_frames<br/>
   /control_subsystem_move_server/get_loggers<br/>
   /control_subsystem_move_server/set_logger_level<br/>
   /control_subsystem_move_server/tf_frames<br/>
   /elektron/base_controller_spawner/get_loggers<br/>
   /elektron/base_controller_spawner/set_logger_level<br/>
   /real_effector_tower_gazebo/get_loggers<br/>
   /real_effector_tower_gazebo/set_logger_level<br/>
   /robot_state_publisher/get_loggers<br/>
   /robot_state_publisher/set_logger_level<br/>
   /rosout/get_loggers<br/>
   /rosout/set_logger_level<br/>
   /virtual_effector_base_controller/get_loggers<br/>
   /virtual_effector_base_controller/set_logger_level<br/>
   /virtual_effector_tower_controller/get_loggers<br/>
   /virtual_effector_tower_controller/set_logger_level<br/>
   /virtual_receptor_cameras/get_loggers<br/>
   /virtual_receptor_cameras/set_logger_level<br/>
   /tower/tower_controller_spawner/get_loggers<br/>
   /tower/tower_controller_spawner/set_logger_level<br/>

   **Elektron controllers:**

   /elektron/controller_manager/list_controller_types<br/>
   /elektron/controller_manager/list_controllers<br/>
   /elektron/controller_manager/load_controller<br/>
   /elektron/controller_manager/reload_controller_libraries<br/>
   /elektron/controller_manager/switch_controller<br/>
   /elektron/controller_manager/unload_controller<br/>
   /tower/controller_manager/list_controller_types<br/>
   /tower/controller_manager/list_controllers<br/>
   /tower/controller_manager/load_controller<br/>
   /tower/controller_manager/reload_controller_libraries<br/>
   /tower/controller_manager/switch_controller<br/>
   /tower/controller_manager/unload_controller<br/>
   /tower/head_pitch_position_controller/pid/set_parameters<br/>
   /tower/head_yaw_position_controller/pid/set_parameters<br/>

   **Gazebo:**

   /gazebo/apply_body_wrench<br/>
   /gazebo/apply_joint_effort<br/>
   /gazebo/clear_body_wrenches<br/>
   /gazebo/clear_joint_forces<br/>
   /gazebo/delete_model<br/>
   /gazebo/get_joint_properties<br/>
   /gazebo/get_link_properties<br/>
   /gazebo/get_link_state<br/>
   /gazebo/get_loggers<br/>
   /gazebo/get_model_properties<br/>
   /gazebo/get_model_state<br/>
   /gazebo/get_physics_properties<br/>
   /gazebo/get_world_properties<br/>
   /gazebo/pause_physics<br/>
   /gazebo/reset_simulation<br/>
   /gazebo/reset_world<br/>
   /gazebo/set_joint_properties<br/>
   /gazebo/set_link_properties<br/>
   /gazebo/set_link_state<br/>
   /gazebo/set_logger_level<br/>
   /gazebo/set_model_configuration<br/>
   /gazebo/set_model_state<br/>
   /gazebo/set_parameters<br/>
   /gazebo/set_physics_properties<br/>
   /gazebo/spawn_gazebo_model<br/>
   /gazebo/spawn_sdf_model<br/>
   /gazebo/spawn_urdf_model<br/>
   /gazebo/unpause_physics<br/>