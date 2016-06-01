## List of contents
1. [Compilation and installation](#compilation-and-installation)
2. [Elektron launch modes](#elektron-launch-modes)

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

## Elektron launch modes
1. [Simulation](#simulation)
2. [Phisical robot](#phisical-robot)

### Simulation
1. Source RAPP-API workspace **(IF repo contains _rapp-api-elektron_ submodule)**:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>
> following Rapp Project convention should be: <br/>
> `source ~/rapp/rapp-api/install/setup.bash`

2. Source elektron workspace:<br/>
`source ~/rapp/robots/install/setup.bash`<br/>

3. Launch gazebo simulation:<br/>
`roslaunch elektron_gazebo elektron_world.launch`<br/>
 
### Phisical robot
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