(**_TODO: Need to provide more details in this page._**)
### Brief background
>An IMU, or Inertial Measurement Unit, is a device which combines one or more (typically 3-axis) gyroscope(s) with one or more (typically 3-axis) accelerometer(s) and sometimes a magnetometer. The IMU can report raw sensor data or use an on-board micro-controller to fuse the data from the various sensors, and provide a pretty good idea of angular acceleration, linear acceleration and sometimes compass heading, which is typically used to extrapolate the heading of a robot relative to a known starting location.

>A MEMS (micro-electrical-mechanical system) gyroscope is a device that is used for measuring orientation. Accelerometers can perform a similar function when they are stationary by measuring the components on each axis of Earth's gravitational field. However, if the accelerometer is experiencing acceleration other than gravity it will not be able to distinguish and consequently will not be able to determine orientation. This is where gyroscopes become useful. 

### Our setup
We have chosen Phidgets IMU due to its balance in performance and cost. We have ordered two to lower the variance in measurements as well as a backup in case one work faulty. 

In general we launch the IMU from `sensors.launch` in `am_sensor`, which first launch CPT filter that calls the IMU API as well as estimates the orientation. The data will by default published in `imu/data` topic and accessed and processed by our own node `imu_process` in `am_sensor` to publish the correct frame name and covariance. 

### Parameter options
We list the parameters stored in `sensors.launch`, `imu_<left/right>_cpt.launch` in the following tables separately.

In the `imu_<left/right>_cpt.launch`

Parameter | Value
----------|-------
... 		| ...
...      	| ...

Note that the parameters in the Nodelet manager, IMU driver are dealing with the raw Phidgets IMU API. Calibrate the compass outdoor if needed. 


As mentioned in the [installation page](https://github.com/TianzeLi/hrp_myversion/wiki/Installation), we have modified the dependent `imu_tools` package. 

