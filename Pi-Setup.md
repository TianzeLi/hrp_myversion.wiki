Currently we are using one Raspberry Pi 3B+ and one Raspberry Pi 4B (8G RAM) as the processors. We choose ROS Kinetic for its most complete supported packages and for its correspondence to the Ubuntu 16.04, which is my laptop OS. For discussion of another setup, see page ![A different setting](https://github.com/TianzeLi/hrp_myversion/wiki/A-different-setting)

Nodes with different ROS versions may still be able to communicate if the message definition hasn't changed. md5sum is used to verify that subscribers and publishers are using exactly the same message definitions.


### RPi3
We use RPi 3 for lower level processing, including 
Lubuntu 

### RPi4
Raspian Buster

### Remote access
I mainly use VNC and SSH. 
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


