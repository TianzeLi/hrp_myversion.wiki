(**_TODO: Need to provide more details in this page._**)

>An IMU, or Inertial Measurement Unit, is a device which combines one or more (typically 3-axis) gyroscope(s) with one or more (typically 3-axis) accelerometer(s) and sometimes a magnetometer. The IMU can report raw sensor data or use an on-board micro-controller to fuse the data from the various sensors, and provide a pretty good idea of angular acceleration, linear acceleration and sometimes compass heading, which is typically used to extrapolate the heading of a robot relative to a known starting location.

>A MEMS (micro-electrical-mechanical system) gyroscope is a device that is used for measuring orientation. Accelerometers can perform a similar function when they are stationary by measuring the components on each axis of Earth's gravitational field. However, if the accelerometer is experiencing acceleration other than gravity it will not be able to distinguish and consequently will not be able to determine orientation. This is where gyroscopes become useful. 

We have chosen Phidgets IMU due to its balance in performance and cost. We have ordered two to lower the variance in measurements as well as a backup in case one work faulty. 

To start reading the IMU, we run the launch file below, which include a further launch file of CPT filter. 
``` 
roslaunch am_sensors sensors.launch
```
Parameter | Value
----------|-------
... 		| ...
...      	| ...

As mentioned in the [installation page](https://github.com/TianzeLi/hrp_myversion/wiki/Installation), we have modified the dependent `imu_tools` package. 

