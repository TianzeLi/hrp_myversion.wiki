### Collected rosbags
Here we list the recorded bags that might be in need for localization and/or visual SLAM analysis.
* Lawn test 2020-11-20  
  1. __lawn_three_laps_20201122.bag__ (1376s, 19.5GB)  
     Three laps around the lawn course, with RGB stream ~10Hz, depth stream ~6Hz.  
     The bad lighting condition when navigating facing the south will cause lost visual odometry.
  2.  __lawn_one_lap_20201122.bag__ (???s, 2.6GB)  
     One laps around the lawn course, with RGB stream ~???Hz, depth stream ~???Hz.
  3. __lawn_back_and_forth_20201122.bag__ (???s, 6.3GB)  
     Back and forth from the starting point. Three terms, with with RGB stream ~???Hz, depth stream ~???Hz.

* RGB-D camera test 2020-11-20
  1. __D435_lawn_20201120.bag__ (s, 4.7GB)  
     Only visual streams. One laps around the lawn course, with RGB stream ~???Hz, depth stream ~???Hz.

* Parking lot localization test 2020-08-15  
  1. __test_simple_with_vision_20200815.bag__ (???s, 0.28GB)  
     One lap around the parking lot in simple shape, with RGB stream ~???Hz, depth stream ~???Hz.
  2. __test_simple_20200815.bag__ (???s, 1.5GB)  
     One lap around the parking lot in simple shape, without vision.
  3. __test_complex_with_vision_20200815.bag__ (???s, 3.1GB)
     One lap around the parking lot in more complex teeth shape, with RGB stream ~???Hz, depth stream ~???Hz.

### Note
1. As we collected the data over multiple devices, usually from two Pi, yet not aware that the time are not synchronized, therefore timestamps may need to be unified. For synchronizing, refer to `chrony` ([link])(https://answers.ros.org/question/11570/ros-time-across-machines/#17154). As a remedy, we can run the python script `rewrite_bag_stamp.py` in the `test` folder.