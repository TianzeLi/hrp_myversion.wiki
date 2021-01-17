(**_TODO: Need to provide more details in this page._**)

In order to visualize the point-cloud in Rviz:
```
roslaunch realsense2_camera rs_camera.launch filters:=pointcloud enable_infra1:=false enable_infra2:=false
```
As input to the visual SLAM package RTAB-Map:
```
roslaunch realsense2_camera rs_camera.launch align_depth:=true
```
or follow the setup in this project:  
```
roslaunch am_sensors rs_camera.launch
```
To change the camera parameters:
```
rosrun rqt_reconfigure rqt_reconfigure
```

