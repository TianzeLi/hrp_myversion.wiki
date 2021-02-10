#### Robot model
The provided robotic mower can be consider as a differential-drive robot. 

In order to describe the robot model, we have measured the distance between the center of two wheels, which is (0.47 +- 0.01)m and the diameter of each wheel, which is (0.25 +- 0.01)m. Please measure again before further calculation in case I made a mistake here. (I somehow remember 0.54 as the wheel separation distance^^ I will check more careful later.)

The encoder publisher is in the `am_driver_safe/src/automower_safe.cpp`([link](https://github.com/TianzeLi/hrp_myversion/blob/master/am_driver_safe/src/automower_safe.cpp))

#### RPi 3 connection
Although multiple methods are presented in the original documentation, we actually appoint the Pi3 to communicate with the mower mainboard via the USB port exposed at the rear bottom of the robot body. For details, see the [comments on the original documentation](https://github.com/TianzeLi/hrp_myversion/blob/master/doc/Startup%20Guide%20HRP.pdf).

#### Existing robot modes
Note that a set of mode is defined in the `am_driver/msg/Mode.msg`, we can directly manipulate with them by 
```
rostopic pub -1 cmd_mode std_msgs/UInt16 "data: MODE_NUMBER"
```
However it is a better practice not to change them via this most straightforward approach because some other interfaces may publish to the same topic `cmd_mode`, for example the `hrp_telehop` node.