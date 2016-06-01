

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