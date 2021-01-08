The project is mainly conducted and tested in practice, yet you may get a feeling through the simulation. Additional IMU, GNSS and a monocular camera respect to the physical one are also available in the simulation.  

Necessary packages for the sensors in Gazebo: 
`ros-kinetic-hector-gazebo-pluginss` and `ros-kinetic-geographic-msgs`

To remote control the robot through keyboard in simulation:
```
roslaunch am_gazebo am_gazebo_hrp.launch gui:=true
rosrun am_driver hrp_teleop.py
```