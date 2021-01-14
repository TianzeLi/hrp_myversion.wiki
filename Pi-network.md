The current network setup on Pi 3 and Pi 4 are to fulfill:
1. During operation, two Pi form a standalone network and Pi4 is concurrently a WiFi hotspot that enables access to this local network. 
2. During development, Pi4 can access the Internet through WiFi while enables Internet access to Pi-I.

In both modes, two Pi communicate through an Ethernet, which is set to smaller metric. Between the wife network and Ethernet, a bridge is built in Pi4. For convenience in ROS, we allocate static IP address for pi4-network, which has the SSID for wifi "raspKitkat".
* Pi4: 192.168.7.4
* Pi-II: 192.168.7.2
* laptop (my Thinkpad X1^^): 192.168.7.7

To enable the above setup, we use the frame systemd-networkd. To start/enable it: 
`start/enable systemd-networkd.service`. 

Note that you must ensure that no other service that wants to configure the network is running; in fact, multiple networking services will conflict. You can find a list of the currently running services with `systemctl --type=service` and then stop them.

* If all conditions in the [Match] section are matched, the profile will be activated
* an empty [Match] section means the profile will apply in any case (can be compared to the * wildcard)
* all configuration files are collectively sorted and processed in lexical order, regardless of the directory in which they live 
* files with identical name replace each other
    
After making changes to a configuration file, restart systemd-networkd.service. 

Instead of editing udev rules, a .link file can be used to rename an interface. A useful example is to set a predictable interface name for a USB-to-Ethernet adapter based on its MAC address, as those adapters are usually given different names depending on which USB port they are plugged into. 

Configuration files are located in /usr/lib/systemd/network/, the volatile runtime network directory /run/systemd/network/ and the local administration network directory /etc/systemd/network/. Files in /etc/systemd/network/ have the highest priority. 

    .network files. They will apply a network configuration for a matching device
    .netdev files. They will create a virtual network device for a matching environment
    .link files. When a network device appears, udev will look for the first matching .link file
    

wpa_supplicant@interface.service - accepts the interface name as an argument and starts the wpa_supplicant daemon for this interface. It reads a /etc/wpa_supplicant/wpa_supplicant-interface.conf configuration file. Useful when using systemd-networkd.


The communication of ROS nodes on different devices is wrapped in the ROS infrastructure. Please refer to the [ROS Network page](https://wiki.ros.org/ROS/NetworkSetup) for details. In general, we only need to configure the `.bashrc`
file on each device. however, be careful with the firewall settings.

An example when Pi 4 serves as the hotspot:
* In `.bashrc` of Pi 4
```
    # Serves as the host under raspKitkat
    export ROS_MASTER_URI=http://192.168.7.4:11311
    export ROS_IP=192.168.7.4
```

* In `.bashrc` of Pi 3
```
    # Serves as a non-host under raspKitkat
    export ROS_MASTER_URI=http://192.168.7.4:11311
    export ROS_IP=192.168.7.2
```

* In `.bashrc` of my laptop
```
    # Serves as a non-host under raspKitkat
    export ROS_MASTER_URI=http://192.168.7.4:11311
    export ROS_IP=192.168.7.7
```


 


However, for the current pi 3 B+, the config is not working due to customized setting of the image provider, Ubiqitis.

To search for the available connection, run `sudo nmap -sn 192.168.1.0/24`