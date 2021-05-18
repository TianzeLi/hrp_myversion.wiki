(**_TODO: Need to provide more details in this page._**)

We have chosen the Phidgets GPS mainly because the GPS within the same price range have very similar specialization, and as we have selected Phidgets IMU, we don't have to deal with more API.

We can launch the GNSS in the `sensors.launch` or with the same content in the separate launch file, `gnss.launch`. Currently we launch separately because we connect the IMU to Pi3 and GNSS to Pi4. 

To launch the GNSS, run `roslaunch am_sensors gnss.launch`. In our program, the GNSS node will directly publish the xy coordinates in the ENU frame and with regard to the estimated origin. First we estimate the initial global pose to set as the origin of the GNSS measurement. A time window is applied to contain certain number of measurements, when the standard derivation of which is smaller than the threshold, we will accept the estimated origin and publish the following measurements with regard to it. 

### Parameter options
We list the GNSS related parameters in `sensors.launch` in the following table.

Parameter | Value
----------|-------
warming_time  | The time length of the window during initial location estimation.
pub_frequency | The publish frequency of the GNSS node.
control_stdev | The stdev threshold to accept the estimation.

Note that the frequency in practice cannot meet our specified value, so that the number of initial measurements is actually the product of `warming_time`*`pub_frequency`.

>GPS signals are in the microwave band and, as such,they can pass through plastic and glass, but are absorbed by water (wood, heavy foliage) and are reflected by many materials.

>Ground planes are an essential part of all antennas.


### Potential replacement
In order for future consideration, we list the common types of GNSS. 

Type | Precision | Note
-----|-----------|-----
Nominal GPS (PPS etc.)    | 7 - 15    | Using channel L1 and L2 
Augmented GPS (WAAS etc.) | 1 - 2     | Aided with mobile base station 
Differential GPS (DGPS)   | 0.03 - 1  | Nearby base station needed  
Real-time kinematic (RTK) | 0.03      | Base station needed, pricey

>A GPS receiver capable of Real Time Kinematics(RTK) takes in the normal signals from the Global Navigation Satellite Systems along with a correction stream to achieve 1cm positional accuracy