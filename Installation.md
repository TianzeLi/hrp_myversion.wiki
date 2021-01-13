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
* Enable a low-pass filter for the accelerometer in `imu_complementary_filter`.
  
Therefore if you need the added features, you should clone [my version of the imu_tools repository](https://github.com/TianzeLi/imu_tools/tree/kinetic). Make sure that you are running the one you desire, as `imu_tools` is also installed during the Phigets driver installation.

### Intel Realsense D435


### rtabmap

