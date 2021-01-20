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

For discussion or comparison of some available mainstream depth cameras with drivers in ROS, see [page](https://www.leorover.tech/post/affordable-3d-cameras-for-ros-developers). 

>Global shutter cameras expose every pixel at the same time. Rolling shutter cameras capture each pixel line at different points in time.

>Stereo vision
>Stereo vision is the most intuitive concept to understand. It mimics the natural vision perception of human and many other species. Stereo vision camera is essentially a camera that consists of two sensors (two lenses) located at a certain distance one from another. It relies on a difference between the left and right camera images which will be slightly shifted depending on the distance to the object it is looking at. Although the measurement relies on a high-demanding calculation of the images differences, the stereo-vision cameras tend to be the least sensitive to the object material, background or different light conditions and are great to be used for outdoor localisation and mapping.

>Structured light
>As typically the object you’re looking at is unknown, the biggest issue with stereo vision cameras is you need to rely on image processing of the object contours and distinctive points to take into the depth calculation. It takes a lot of computational power - exactly as in nature. On the other hand, the structured light approach relies on projecting a mesh (most commonly infrared light) to the object and looking for a difference between how it should look like and how it looks like in reality. The bigger the mesh cells the closer the object is and as the mesh curves on the object surface we can as well tell what shape it is. Knowing what to look for, we can calculate with less computing power. On the other hand though, as we rely on projected light reflection, we can’t always be sure how the object’s surface and background light affected the reading.


>Time-of-flight
>These kind of cameras are widely used in photography and phone cameras. Time-of-flight cameras and sensors rely on a time delay between artificial light release and capture of the light being reflected by an object. As light needs a certain time to travel, the time-of-flight system can calculate distance between camera and the object relying on constant light speed and the delay parameter. The procedure is similar to LiDAR readings, but as the hardware and application is closer to cameras than laser sensors, time-of-flight cameras belong to the list here.

>LiDAR
>LiDAR (Light Detection and Ranging) traditionally uses a series of laser pulses in a scanning pattern to generate a “point cloud” of a robot’s environment.

