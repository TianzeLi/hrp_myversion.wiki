### ROS Kinetic or ROS Noetic? 
Due to the lacking boot files, only Ubuntu no earlier than 20.04 can be boot on Raspberry Pi 4. If we stay in ROS Kinetic, we can choose Debian Buster on Pi 4, however, then we need to compile many packages from sources and solve the dependency issues. 

If we move to ROS Noetic, which is linked to Ubuntu 20.04, we could install Ubuntu Mate 20.04 or alike on Pi 4, thus able to get access to the compiled binary files. In this way, all the devices need to communicate in ROS have to install the same version of ROS, that is Noetic, therefore I expect the laptop to host Ubuntu 20.04 and the other Pi, Pi 3 to host Ubuntu Mate 20.04 or equivalent. 


### Raspberry Pi 4 or NVIDIA Jetson Nano?
[NVIDIA Jetson Nano](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-nano/), can host Ubuntu 16.04 or above, thus able to run both ROS Kinetic and Noetic. If we replace the Pi 4 with Jetson Nano, we can stay in ROS Kinetic and Ubuntu 16.04. However, from many reviews, I have a general feeling that you need to treat yourself more like a developer when using Jetson Nano, but vague as those comments are, you don't have to worry too much.  