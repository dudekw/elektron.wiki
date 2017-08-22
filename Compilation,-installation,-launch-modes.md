## List of contents
1. [Compilation and installation](#compilation-and-installation)
2. [Elektron launch modes](#elektron-launch-modes)

## Compilation and installation
If you are going to **use this repository in RAPP Project applications developement**, go to: [RAPP Compilation and installation](#rapp-compilation-and-installation)

To compile and install Elektron repository with its submodules run:
 * For simulation mode:<br/>
   * `wget -O install-elektron-simulator.sh https://raw.githubusercontent.com/dudekw/elektron/kinetic/env-conf/install-elektron-simulator.sh`<br/>
   * `chmod +x install-elektron-simulator.sh`<br/>
   * `./install-elektron-simulator.sh`<br/>

 * For physical robot:<br/>
   * `wget -O install-elektron-physical.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/install-elektron-physical.sh`<br/>
   * `chmod +x install-elektron-physical.sh`<br/>
   * `./install-elektron-physical.sh`<br/>

> To update this repository run:<br/>
> **for simulation mode**:<br/>
> `wget -O update-elektron.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/update-elektron-simulator.sh`<br/>
> **for physical robot**:<br/>
> `wget -O update-elektron.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/update-elektron-physical.sh`<br/>
> **and then:** <br/>
> `chmod +x update-elektron.sh`<br/>
> `./update-elektron.sh`<br/>

## RAPP compilation and installation
 * For simulation mode:<br/>
   * `wget -O install-rapp-elektron-simulator.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/install-rapp-elektron-simulator.sh`<br/>
   * `chmod +x install-rapp-elektron-simulator.sh`<br/>
   * `./install-rapp-elektron-simulator.sh`<br/>

 * For physical robot:<br/>
   * `wget -O install-rapp-elektron-physical.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/install-rapp-elektron-physical.sh`<br/>
   * `chmod +x install-rapp-elektron-physical.sh`<br/>
   * `./install-rapp-elektron-physical.sh`<br/>

The scripts install following repositories:
 * [elektron](https://github.com/dudekw/elektron/wiki) (with its submodules),
 * [rapp-api](https://github.com/rapp-project/rapp-api/tree/wut),
 * [rapp-robots-api](https://github.com/rapp-project/rapp-robots-api/tree/cpp),
 * [rapp-cloud-api](https://github.com/maciek-slon/rapp-cloud-api),
 * [rapp_sample](https://github.com/maciek-slon/rapp_sample).

These scripts need sudo permissions, so you may want to check their instructions.
> To update rapp workspaces run:<br/>
> **for simulation mode**:<br/>
> `wget -O update-rapp-elektron.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/update-rapp-elektron-simulator.sh`<br/>
> **for physical robot**:<br/>
> `wget -O update-rapp-elektron.sh https://raw.githubusercontent.com/dudekw/elektron/master/env-conf/update-rapp-elektron-physical.sh`<br/>
> and then: <br/>
> `chmod +x update-rapp-elektron.sh`<br/>
> `./update-rapp-elektron.sh`<br/>



## Elektron launch modes
1. [Simulation](#simulation)
2. [Physical robot](#physical-robot)

### Simulation
1. Source RAPP-API workspace **(IF repo contains _rapp-api-elektron_ submodule)**:<br/>
`source <path_to_RAPP-API_install_dir>/setup.bash`<br/>
> following Rapp Project convention should be: <br/>
> `source ~/rapp/rapp-api/install/setup.bash`

2. Source elektron workspace:<br/>
`source ~/rapp/robots/install/setup.bash`<br/>

3. Launch gazebo simulation:<br/>
`roslaunch elektron_gazebo elektron_world.launch`<br/>
 
### Physical robot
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