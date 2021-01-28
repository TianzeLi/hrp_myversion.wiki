**_(TODO: need to provide demonstrations)_**

For sensor fusion, naturally we go after Kalman filters. For the theory, I humbly refer to the famous book of [Probabilistic Robotics](http://www.probabilistic-robotics.org/).

In ROS, we choose the `robot_localization` package ([link](http://wiki.ros.org/robot_localization)) for its made-easy interface for synchronizing and controlling multiple sensor outputs. The disadvantage is that it uses an omnidirectional motion model. However you can always fix the velocity on Y direction as zero to emulate the differential-drive model Both Extended Kalman Filter (EKF) and Unscented Kalman Filter (UKF) are available in the package. A node called `navsat` is also available for continuously publishing the transform between world frame and local frame to integrate the GNSS measurements. 

An [official tutorial](http://docs.ros.org/en/kinetic/api/robot_localization/html/index.html) is available for this package. 

To launch the EKF node for example, with the original setup, run:
```
roslaunch robot_localization ekf_template.launch
```

In this project, we customized the parameter settings, which are stored in the `am_driver_safe/params` folder. In order to run with the customized parameters: 
```
roslaunch am_driver_safe ekf_template.launch
```
We do not use the `navsat` node in the original `robot_localization` package, and instead draw estimation directly in the global East-North-Up (ENU) frame according to [REP-105](https://www.ros.org/reps/rep-0105.html).

The customized YAML files for this project is in the `am_driver_safe/params/` folder.

Note that according to the `robot_localization` guide,
> The IMU may also be oriented on the robot in a position other than its “neutral” position. For example, the user may mount the IMU on its side, or rotate it so that it faces a direction other than the front of the robot. This offset is typically specified by a static transform from the base_link_frame parameter to the IMU message’s frame_id. The state estimation nodes in robot_localization will automatically correct for the orientation of the sensor so that its data aligns with the frame specified by the base_link_frame parameter.


In order to deal with the changing covariance of the GNSS, we introduce adaptive filtering. Our selected GNSS do not provide the covariance estimation and even if some other GNSS can estimate the covariance, they are calculated via a different principle. In general, we followed the methods in this paper ([link](https://arxiv.org/abs/1702.00884)).  The modified code will be available at [my version of the robot_localization package](https://github.com/TianzeLi/robot_localization/tree/kinetic-devel) (Not implemented yet because I think there is an error in the theory presented in a former paper which the above paper based on^^). 