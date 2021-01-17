(**_TODO: Need to provide more details in this page._**)

We use the open source visual-SLAM package `rtabmap`, as it has integrated with many mainstream packages and has a good memory management for long operation time.

For an launch at ease, we can follow the recommendation in the [official rtabmap page](http://wiki.ros.org/rtabmap_ros/Tutorials/HandHeldMapping), 

To run the rtabmap node
``` 
roslaunch rtabmap_ros rtabmap.launch \
    rtabmap_args:="--delete_db_on_start" \
    depth_topic:=/camera/aligned_depth_to_color/image_raw \
    rgb_topic:=/camera/color/image_raw \
    camera_info_topic:=/camera/color/camera_info \
    approx_sync:=false
```

To launch the D435:
```
roslaunch realsense2_camera rs_camera.launch align_depth:=true
```

To view the map:
```
rtabmap-databaseViewer ~/.ros/rtabmap.db
```