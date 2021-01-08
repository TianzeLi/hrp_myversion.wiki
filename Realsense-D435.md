For Rviz:
```
roslaunch realsense2_camera rs_camera.launch filters:=pointcloud enable_infra1:=false enable_infra2:=false
```
For RTAB-Map:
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