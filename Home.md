
## List of contents
1. [General information](https://github.com/dudekw/elektron/wiki/#general-information)
2. [Elektron description](https://github.com/dudekw/elektron/wiki/#elektron-description)
 * [Base](https://github.com/dudekw/elektron/wiki/#base)
 * [Tower](https://github.com/dudekw/elektron/wiki/#tower)
3. [Elektron applications](https://github.com/dudekw/elektron/wiki/#elektron-applications)
 * <a href="http://robotyka.ia.pw.edu.pl/robots/elektron/" target="_blank">Elektron videos</a>

## General information

Elektron is a differential driven robot platform, that was developed by Robot Programming and Pattern Recognition Group ([www](http://robotyka.ia.pw.edu.pl)). 
<img src="http://robotyka.ia.pw.edu.pl/images/robots/elektron/thumb.jpg" alt="elektron_robot incon" align="right"  width="350" />
Basic configuration of the platform can be equipped with some add-ons and additional sensors, that are described in [hardware](https://github.com/dudekw/elektron/wiki/#hardware) section.

The robot software is based on the Robot Operating System ([ROS](http://www.ros.org/)). Detiled software description is presented in [software](https://github.com/dudekw/elektron/wiki/#hardware) section. 

This repository consists of several packages that enclose Elektron robot functionality and enables the robot simulation. Depending on the compilation and installation configuration ([compile&install](https://github.com/dudekw/elektron/wiki/Compilation,-installation,-launch-modes#compilation-and-installation)), there are two launch modes. First is desired for the physical Elektron robot hardware only ([link](https://github.com/dudekw/elektron/wiki/Compilation,-installation,-launch-modes#physical-robot)) and the second for an external machine as a simulation ([link](https://github.com/dudekw/elektron/wiki/Compilation,-installation,-launch-modes#simulation)).

 
## Elektron description


### Base

### Tower

It ia a add-on to the Elektron base. It consists of one Kinect sensor on its top and a head with two degrees of freedom in the middle. The head can be equipped with any vision sensor (Elektron simulation supports Kinect and RGB camera only!). The head is being driven by two servomotors in yaw and pitch orientation. The elektron_tower package consists of the head real effector. It sets desired absolute position of the head joints to the head controlling device. 

Additionally the tower is equipped with two speakers at the bottom and microphone on its top. These devices are controlled by [textToSpeach and speachRecognition package](https://github.com/mfigat/rapp_fake_robot).



### <a href="http://robotyka.ia.pw.edu.pl/robots/elektron/" target="_blank">Elektron videos</a>