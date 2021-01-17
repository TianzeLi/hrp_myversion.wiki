(**_TODO: Need to provide more details in this page._**)

We have chosen the Phidgets GPS mainly because the GPS within the same price range have very similar specialization, and as we have selected Phidgets IMU, we don't have to deal with more API or similar.

We can launch the GNSS in the `sensors.launch` as well as in the separate `gnss.launch`. Currently we launch separately because we connect the IMU to Pi3 and GNSS to Pi4.

To launch the GNSS, run `roslaunch am_sensors gnss.launch`