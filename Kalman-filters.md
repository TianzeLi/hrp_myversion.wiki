**_(TODO: need to provide demonstrations)_**
### Background
For sensor fusion, naturally we go after Kalman filters. For the theory, I humbly refer to the famous book of [Probabilistic Robotics](http://www.probabilistic-robotics.org/).

In ROS, we choose the `robot_localization` package ([link](http://wiki.ros.org/robot_localization)) for its made-easy interface for synchronizing and controlling multiple sensor outputs. The disadvantage is that it uses an omnidirectional motion model. However you can always fix the velocity on Y direction as zero to emulate the differential-drive model Both Extended Kalman Filter (EKF) and Unscented Kalman Filter (UKF) are available in the package. A node called `navsat` is also available for continuously publishing the transform between world frame and local frame to integrate the GNSS measurements. 

An [official tutorial](http://docs.ros.org/en/kinetic/api/robot_localization/html/index.html) is available for the `robot_localization` package. 

### Launch and parameters
To launch the EKF node for example, with the original setup, run:
```
roslaunch robot_localization ekf_template.launch
```
In this project, we customized the parameter settings, which are saved in the `am_driver_safe/params` folder. In order to run with the customized parameters: 
```
roslaunch am_driver_safe ekf_template.launch
```

We list the essential parameters that we might need to tune frequently in the table below (mainly quoted from the official `robot_localization` package webpage linked above):
Parameter | Usage | Recommended value
----------|-------|------------------
frequency | The real-valued frequency, in Hz, at which the filter produces a state estimate. | ???
snesor_timeout | The real-valued period, in seconds, after which we consider any sensor to have timed out. In this event, we carry out a predict cycle on the EKF without correcting it. | ???
two_d_mode   | If true, 0 values will be fused for all 3D variables (Z, roll, pitch, and their respective velocities and accelerations). | ???
[sensor]_queue_size |  The ROS listener callback queue sizes for each sensor | ???
[sensor]_config | Choose which measured state to fuse. Note that the configuration vector is given in the `frame_id` of the input message. | ???
[sensor]_differential | If true, take the difference in time to fuse. As an example of the yaw angle, compute the difference and fuse as yaw angle rate. | ???
[sensor]_relative | If true, measurements from this sensor will be fused relative to the first measurement received from that sensor. | ???
smooth_lagged_data | If true, revert to the last state prior to the lagged measurement, then process all measurements with a older timestamp  until the current time. | ???
history_length | If `smooth_lagged_data` is set to true, this parameter specifies the number of seconds for which the filter will retain its state and measurement history. | ???
[sensor]_threshold | expressed as Mahalanobis distances, to control how far away from the current vehicle state a sensor measurement is permitted to be. | ???
process_noise_covariance | The Q matrix in the prediction step. | ??
[sensor]_rejection_threshold | Computed as `distance = sqrt( (x_measured - x_state)^2 / x_variance )`

#### Note
The estimated state is published in the `odometry/filtered` topic.
An extra ROS service `set_pose` enables users can manually set the state of the filter.
We do not use the `navsat` node in the original `robot_localization` package, and instead draw estimation directly in the global East-North-Up (ENU) frame according to [REP-105](https://www.ros.org/reps/rep-0105.html). 


Note that according to the `robot_localization` guide,
> The IMU may also be oriented on the robot in a position other than its “neutral” position. For example, the user may mount the IMU on its side, or rotate it so that it faces a direction other than the front of the robot. This offset is typically specified by a static transform from the base_link_frame parameter to the IMU message’s frame_id. The state estimation nodes in robot_localization will automatically correct for the orientation of the sensor so that its data aligns with the frame specified by the base_link_frame parameter.


In order to deal with the changing covariance of the GNSS, we introduce adaptive filtering. Our selected GNSS do not provide the covariance estimation and even if some other GNSS can estimate the covariance, they are calculated via a different principle. In general, we followed the methods in this paper ([link](https://arxiv.org/abs/1702.00884)).  The modified code will be available at [my version of the robot_localization package](https://github.com/TianzeLi/robot_localization/tree/kinetic-devel) (Not implemented yet because I think there is an error in the theory presented in a former paper which the above paper based on^^). 