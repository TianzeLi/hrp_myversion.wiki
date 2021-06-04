### Brief background
>An IMU, or Inertial Measurement Unit, is a device which combines one or more (typically 3-axis) gyroscope(s) with one or more (typically 3-axis) accelerometer(s) and sometimes a magnetometer. The IMU can report raw sensor data or use an on-board micro-controller to fuse the data from the various sensors, and provide a pretty good idea of angular acceleration, linear acceleration and sometimes compass heading, which is typically used to extrapolate the heading of a robot relative to a known starting location.

>A MEMS (micro-electrical-mechanical system) gyroscope is a device that is used for measuring orientation. Accelerometers can perform a similar function when they are stationary by measuring the components on each axis of Earth's gravitational field. However, if the accelerometer is experiencing acceleration other than gravity it will not be able to distinguish and consequently will not be able to determine orientation. This is where gyroscopes become useful. 

A review of common IMU filters can be find [here](https://ahrs.readthedocs.io/en/latest/filters.html).

### Our setup
We have chosen Phidgets IMU due to its balance in performance and cost. We have ordered two to lower the variance in measurements as well as a backup in case one work faulty. 

In general we launch the IMU from `sensors.launch` in `am_sensor`, which first launch CPT filter that calls the IMU API as well as estimates the orientation. The data will by default published in `imu/data` topic and accessed and processed by our own node `imu_process` in `am_sensor` to publish the correct frame name and covariance. In order to add a low-pass filter for the accelerometer and the compass, we have modified the origin `imu_tool` package. 

The complementary filter bases the estimation on the gyroscope and correct the prediction with the output from acclerometer and compass, the larger the gain, the more weight goes to the latter two. 

For the low-pass filter, we adopt the form: Acc_out[t+1] = (1 - alpha)\*Acc_in[t] + alpha\*Acc_out[t]. Thus a larger alpha refers to the lower cut-off frequency. 


### Parameter options
We list the parameters stored in `sensors.launch`, `imu_<left/right>_cpt.launch` in the following tables separately.

#### Parameters for the complementary filter
In the `imu_<left/right>_cpt.launch` :

Parameter | Value
----------|-------
do_bias_estimation | If true, update the bias in angular velocity when the sensor is in a steady-state condition. Since the steady-state is a requirement but cannot be realized in practice, we have observed that this feature may lead to an estimation that carries a constant rotation, which contradicts with the truth.
do_adaptive_gain   | If true, only correct by accelerometer when the acceleration is smaller than threshold. 
use_mag            | If true, fuse with the compass.
gain_acc           | Gain in the correction by accelerometer.
gain_mag           | Gain in the correction by compass.
fixed_frame        | Name of the fixed frame, use `map` here.
publish_tf         | If true, publish the tf from `fixed_frame` to the IMU frame.
orientation_stddev | Set the default variance in r,p,y.
do_acc_lowpass     | If true, apply the low-pass filter on accelerometer.
do_mag_lowpass     | If true, apply the low-pass filter on compass.
alpha_acc          | Alpha value in low-pass filter for accelerometer.
alpha_mag          | Alpha value in low-pass filter for compass.

Note that the parameters in the Nodelet manager, IMU driver are dealing with the raw Phidgets IMU API. Calibrate the compass outdoor if needed. For the `do_bias_estimation` and `do_adaptive_gain`, see detail in the paper and the code, could also expose the related parameters for tuning. 

#### Parameters for `imu_process` node
In the `sensors.launch` :

Parameter | Value
----------|-------
topic_name                 | The name of the topic that contains the output from CPT filter.
frame_name                 | The name of the frame that contains the IMU. 
pub_test_tf                | If true, publish the pose of `base_link` relative to the IMU.
publish_enu_tf             | If ture, publish the tf from `map` to the imu to visualize its pose. 
xyz                        | Relative location of the IMU to `base_link`.
rpy                        | Relative orientation of the IMU to `base_link`.
publish_rpy                | If true, publish the rpy converted from quaternion.
do_pub_control             | If true, only publish the IMU output when the velocity is below the threshold.
trans_velocity_threshold   | Transactional velocity threshold. 
angular_velocity_threshold | Angular velocity threshold.
do_covariance_adaption     | If ture, increase the covariance when the velocity is higher.
orientation_stddev_<r/p/y> | Literal meaning.

Note that `frame_name` is essential for the `robot_localization` node, which will transform the estimation from this frame to `base_link`.



