Welcome!

This project is designed for Huqvarna automower 450x as a trial to replace the underlaid wire boundary.

The [original Husqvarna documentation](https://github.com/HusqvarnaResearch/hrp/blob/master/Startup%20Guide%20HRP.pdf) aims at Automower 430x and was not updated since August 2017, therefore lagged behind its own repository and cannot include the added components in this project. A relatively recent type [Automower 450x](https://www.husqvarna.com/se/produkter/robotgrasklippare/automower-450x/967853021/) is the platform for this project.
 
The localization function is considered an active approach to limit the robot within its operation area. It applies Kalman filters to fuse the sensor outputs and can integrate the estimated pose from the visual SLAM node. Visual boundary detector to the contrary is considered to be a more passive method to bound the area. It is based on image segmentation via explicit image processing pipelines, that is, no deep learning method is applied, for computational efficiency and save the training data. 

The software is designed under Ubuntu 16.04 and ROS Kinetic. 

The hardware setup in this project can be abstracted in the diagram below:

![](https://github.com/TianzeLi/hrp_myversion/blob/devel/doc/media/HardwareSetup.svg)

The software is developed with ROS Kinetic under Linux. 

For a list of equipped hardware, see [Resource list](https://github.com/TianzeLi/hrp_myversion/wiki/Resource-list).

## Contents
### [Home page](https://github.com/TianzeLi/hrp_myversion/wiki)

### Environment  
  * [Pi setup](https://github.com/TianzeLi/hrp_myversion/wiki/Pi-Setup) 
  * [Installation](https://github.com/TianzeLi/hrp_myversion/wiki/Installation)
  * [Network setup](https://github.com/TianzeLi/hrp_myversion/wiki/Pi-network)
  * [A different setting](https://github.com/TianzeLi/hrp_myversion/wiki/A-different-setting)

### Software  
  * [Kalman filter (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Kalman-filters) 
  * [Image Segmentation (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Image-segmentation)
  * [Visual SLAM (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Visual-SLAM)
  * [Path-follower (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Path-follower)
  * [Proposed state machine (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Proposed-state-machine)
  * [Comments on the original repository (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Comments--on-the-original-repository)

### Hardware and usage
  * [Original hardware](https://github.com/TianzeLi/hrp_myversion/wiki/Original-hardware)
  * [IMU](https://github.com/TianzeLi/hrp_myversion/wiki/IMU)
  * [GNSS](https://github.com/TianzeLi/hrp_myversion/wiki/GNSS)
  * [RGB-D camera (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Realsense-D435)

### Robot startup  
  * [Simulation in Gazebo](https://github.com/TianzeLi/hrp_myversion/wiki/Simulation-in-Gazebo)
  * [In reality (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Run-in-reality)
  * [rosbags (Revision pending)](https://github.com/TianzeLi/hrp_myversion/wiki/Bag-files)
