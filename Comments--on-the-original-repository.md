(**_TODO: Need to provide more details in this page._**)

We summarize the aim of each package in the [original Husqvarna repository](https://github.com/HusqvarnaResearch/hrp) in the table below:

Launch files   | Functions
-------------- | -------
`am_bno055_gyro`	        | Driver for the original embedded IMU Bosch bno055, a classic type
`am_control`          	        | Havn't touched during the project, seems contains the configuration for another interface to publish the joints.
`am_description `            	| Describe the robot model. We have added the IMU and GNSS models here.
`am_driver`                     | Contains the teleportation node. We put our path-follower here.
`am_driver_legacy`              | Contains the node to publish the encoder data. 
`am_driver_safe`                | Core driver for the automower. 
`am_gazebo*`			| For simulation. We relocate them to the `simulation` folder.
`am_vive_pos`                   | Driver for a positioning sensor, however we don't use it so I have removed it.
`hq_*`                          | Original state machine for robot behavior.