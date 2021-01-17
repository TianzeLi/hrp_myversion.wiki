(**_TODO: Need to provide more details in this page._**)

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

