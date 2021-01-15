For sensor fusion, naturally we go after Kalman filters. In ROS, we choose the `robot_localization` package for its made-easy interface for synchronizing and controlling multiple sensor outputs. The disadvantage is that it uses an omnidirectional motion model thus makes the model complex than the simpler differential-drive model.

In order to deal with the changing covariance of the GNSS, we introduce adaptive filtering. Some GNSS can give the covariance estimation, but derived from a different principle. 

For ekf localization using `robot_localization` package. While the yaml file the node refers to is within `am_description` folder.
```
roslaunch robot_localization ekf_template.launch
```