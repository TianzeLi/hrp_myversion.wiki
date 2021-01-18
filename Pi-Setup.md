Currently we are using one Raspberry Pi 3B+ and one Raspberry Pi 4B (8G RAM) as the processors. We choose ROS Kinetic for its most complete supported packages and for its correspondence to the Ubuntu 16.04, which is my laptop OS. For discussion of another processor setup, see page ![A different setting](https://github.com/TianzeLi/hrp_myversion/wiki/A-different-setting).

According to the ![ROS distribution guide](http://wiki.ros.org/Distributions): 
> * Every ROS release will be supported on exactly one Ubuntu LTS.
> * LTS releases will not share a common Ubuntu release with any previous releases.
> * ROS releases will not add support for new Ubuntu distributions after their release date. 

Nodes with different ROS versions may still be able to communicate if the message definition hasn't changed. md5sum is used to verify that subscribers and publishers are using exactly the same message definitions. **Therefore, the OS chosen for each processor should be able to support the same version of ROS.** 

For the ARM processors of Pi, either the architecture armhf (32 bits) or arm64 (64 bits) can be chosen. In this project, we choose the armhf. 


### RPi3
On the RPi 3B+, we install [Lubuntu image with preloaded ROS](https://downloads.ubiquityrobotics.com/pi.html) provided by _Ubiquity Robotics_, which is also mentioned in the [ROS installation guide for Pi](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi).

In this project, we use RPi 3 for lower level processing, including communicating to the robot main board, fetching IMU data and running the localization node.


### RPi4
At the beginning of the project, we were planning to apply two RPi 3B+, however, mainly due to its 1GB RAM, RPi 3 could hardly run the visual SLAM package we desired. Therefore we replace one of them with the most powerful Pi available, type 4B with 8GB RAM. However, only later released OS are able to boot. For Ubuntu based OS, it is required that no older than 20.04, which will conflict with the selected ROS version. 

To resolve both requirements on the ROS version and the Pi 4 booting, Raspian Buster ([source image](https://www.raspberrypi.org/software/operating-systems/#raspberry-pi-os-32-bit)) is chosen, which is essentially a customized Debian Buster. Unfortunately, many dependent packages are not available as precompiled binary files for Debian system, we have to compile them from source, leading to frequent compiling errors and the difficulty of sorting out the version dependencies. That's the motivation behind [A different setting](https://github.com/TianzeLi/hrp_myversion/wiki/A-different-setting)

Note that it is possible to boot a earlier version of Ubuntu on Pi 4, by replacing the boot folder for example, but will prone to errors.

Also a touch screen is installed on Pi 4 now, you can find more detail in its [driver repository](https://github.com/pimoroni/hyperpixel4). Due to an issue, the orientation of the touch is not rotated with the color display, so you need to run the rotate command again or put it in some startup file.

### Remote access
I mainly use SSH and occasionally VNC. 
Lower level network setup is elaborated in [Pi network](https://github.com/TianzeLi/hrp_myversion/wiki/Pi-network/_edit)

### Miscellanea
#### Loading the SD card
  1. Download the OS image and load the image onto the SD card. I use [balenaEtcher](https://www.balena.io/etcher/) to save the hassle.
  2. Sort out the storage partition if desirable. (`sudo gparted`)
  3. Configure the OS in your way. Choose your favourite wall paper! 
  4. If the RAM is not sufficiently large for the task, add the SWAP size. 

#### Backing up the SD card
Check the SD card name when mounted, usually in the format `/dev/sdx`, then run: 
`dd if=/dev/sdx of=/path/to/image bs=1M`

If need to compress directly, use: 
`dd if=/dev/sdx | gzip > /path/to/image.gz`

#### Temperature
Pi 4 could overheat when running full-load in a sealed environment, however I still stick to passive cooling using heat sinks. When running indoor on the current mechanical frame, I at most hit ~72C, lower than the said cutoff temperature ~80 degree.
To check the temperature, run `vcgencmd measure_temp` 


