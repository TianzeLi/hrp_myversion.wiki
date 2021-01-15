Here we list the dependencies and related installation steps. 

In Ubuntu 16.04, all the packages listed are available in binary form, so that can be installed via `sudo apt install <package_name>`.

However in Debian on the current Pi 4, many packages are missing, then we need to compile from source. Refer to [Debian package search](https://www.debian.org/distrib/packages) for specific results.

### Original Husqvarna dependency
```
ros-kinetic-gazebo-ros-control 
ros-kinetic-joint-state-controller
ros-kinetic-hector-gazebo-plugins
ros-kinetic-hector-gazebo
python-pygame
```
To include the model path: `export GAZEBO_MODEL_PATH=[the_source_folder]/hrp/am_gazebo/models:$GAZEBO_MODEL_PATH`

### Additional packages for the sensor simulation in Gazebo 
```
ros-kinetic-hector-gazebo-pluginss
ros-kinetic-geographic-msgs
```

### IMU and GNSS 
Upon the Phigets sensors we choose, we can follow the [official installation guide](https://www.phidgets.com/docs/OS_-_Linux#Debian%20Install%20(Root)) to install the drivers. I recommend the Debian installation so that we can save the compiling procedure in the generic installation steps. 

If the API is preferred in Python (actually the current repository fetches the GNSS data via Python API), we should also install it via `pip3 install Phidget22`.

During this project, we have modified the IMU orientation estimation package `imu_tools` in order that (see details in the [IMU page](https://github.com/TianzeLi/hrp_myversion/wiki/IMU)):
* Disable the random yaw angle initialization in `imu_filter_madgwick`.
* Enable a low-pass filter for the accelerometer and magnetometer in `imu_complementary_filter`.
  
Therefore if you need the added features, you should clone [my version of the imu_tools repository](https://github.com/TianzeLi/imu_tools/tree/kinetic). Make sure that you are running the one you desire, as `imu_tools` is also installed during the Phigets driver installation.

### Intel Realsense D435
The D435 driver is divided into two parts, the standalone software development kit (SDK)`librealsense`([github link](https://github.com/IntelRealSense/librealsense)) and its ROS interface `realsense-ros`([github link](https://github.com/IntelRealSense/realsense-ros)).

Binary files are available on Ubuntu, however not on Debian Buster, in which case we need to compile from source. To simplify the procedure, to install the SDK, we can run the [working script](https://github.com/frank26080115/HandHeld3DScanner/blob/master/handheld3dscanner/build_librealsense.sh) from Frank Zhao. Please choose the correct version of the SDK by modifying the `gittag` variable in this file.

Note that a known issue regarding the Linux kernel (v4.16 and beyond) is leading to wrong timestamp of the data, and sometimes could lead to a negative time difference between two data. Fortunately on Dec 27th, 2020, it is announced in the [release notes of v2.41.0](https://github.com/IntelRealSense/librealsense/wiki/Release-Notes#release-2410) that this issue is fixed. However due to the late release, we haven't tested if it works fine with our current Pi 4 settings. (Update 20210115: tested now, timestamp is fixed in Ubuntu but not in Debian Buster.)

Another issue we encountered on Pi 4 is the frame per second (FPS) drop in ROS for both RGB image and the depth image. When both set to 30Hz, which is essential for the visual odometry, the actual frequencies drop to ~15Hz for RGB image and ~6Hz. However in the standalone package, the FPS can reach the set frequency. This issue is probably related to the above kernel issue. 


### rtabmap
Similar to Realsense, the visual-SLAM package consists a standalone package `rtabmap`([github link](https://github.com/introlab/rtabmap)) and its ROS interface `rtabmap_ros`([github link](https://github.com/introlab/rtabmap_ros)).

The binary files are available in Ubuntu systems, however, again not in Debian Buster so we need to compile from source, in which case we need to sort out the version of the dependency: `PCL`, `VTK`, `Qt`, `Eigen`, etc. **In light of the dependency complex, we suggest Ubuntu as the OS.**  

So far on Pi 4, the processor assigned for visual processing, we have successfully compiled ROS, `librealsense`, and `rtabmap`, along with problematic `realsense-ros` and `rtabmap_ros`. Nevertheless, with the installed three, we can still run rtabmap with D435 outside of ROS. Even in this setting, we still experience frame drop. 



