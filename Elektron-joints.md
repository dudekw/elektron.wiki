#Elektron joints

Current implementation allows only position control of whole Elektron base and position control of head joints: "head_yaw_revolute_joint_${tower_id}" and "head_pitch_revolute_joint_${tower_id}". Therefore, available /rapp_moveJoint service input joints are: "head_yaw" and "head_pitch" accordingly. 

![elektron_joint_chain](https://raw.githubusercontent.com/dudekw/elektron/master/wiki/pics/ELEKTRON_frames.png)

![elektron_rviz](https://raw.githubusercontent.com/dudekw/elektron/master/wiki/pics/ELEKTRON_rviz.png)