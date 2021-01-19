### Current setup
The current network setup on Pi 3 and Pi 4 are to fulfill:
1. During operation, two Pi form a standalone network and Pi4 concurrently offers a WiFi hotspot that enables access to this local network. 
2. During development, Pi 4 can access the Internet through WiFi while enables Internet access to Pi 3.

Under the current setting, when Pi 4 is boot, the local network (the one with hotspot on Pi 4) is activated by default. We can switch to the client mode (both Pi linked to the Internet) by the below commands:  
`sudo systemctl start wpa_supplicant@client.service` 

And switch back with:  
`sudo systemctl start wpa_supplicant@wlan0.service`

In both modes, two Pi communicate through an Ethernet cable, which has the smaller metric. Between the WiFi interface and the Ethernet, a bridge is built in Pi4. For convenience in ROS, we allocate static IP address for pi4-network, which has the SSID for WiFi "raspKitkat".
* Pi4: 192.168.7.4
* Pi-II: 192.168.7.2
* laptop (my Thinkpad^^): 192.168.7.7

Note that:
1. When both Pi are to be used, under the current settings, we need to boot Pi 3 first, then Pi 4.  
2. Because of the heavily customized settings of the original Lubuntu image for the current Pi 3, the configuration in the current Pi 3 is not entirely clear, but the network setup here works fine.  


### ROS network
The communication of ROS nodes on different devices is wrapped in the ROS infrastructure. Please refer to the [ROS Network page](https://wiki.ros.org/ROS/NetworkSetup) for details. In general, we only need to configure the `.bashrc`
file on each device. however, be careful with the firewall settings.

An example when Pi 4 serves the hotspot:
* In `.bashrc` of Pi 4
```
    # Serves as the ROS host under raspKitkat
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

### Notes for debugging
To enable the above setup, we use the frame systemd-networkd. To start/enable it: 
`start/enable systemd-networkd.service`. 

Now the `systemd-networkd` is already enabled on Pi 4. 

Note that you must ensure that no other service that wants to configure the network is running; in fact, multiple networking services will conflict. You can find a list of the currently running services with `systemctl --type=service` and then stop them.

We use `wpa_supplicant` for client connection. The configuration files are located in /etc/wpa_supplicant/ and saved as a backup in the [network folder](https://github.com/TianzeLi/hrp_myversion/tree/devel/rpi_network) of the repository.

>A specific `wpa_supplicant@interface.service` accepts the interface name as an argument and starts the wpa_supplicant daemon for this interface. It reads a /etc/wpa_supplicant/wpa_supplicant-interface.conf configuration file. 

The static interfaces are created and saved in `/etc/systemd/network` on Pi 4. Also they are backuped in the [network folder](https://github.com/TianzeLi/hrp_myversion/tree/devel/rpi_network/rpi_host_network) of the repositpry.
For the interfaces, rules are below: 
>* If all conditions in the [Match] section are matched, the profile will be activated
>* An empty [Match] section means the profile will apply in any case (can be compared to the * wildcard)
>* All configuration files are collectively sorted and processed in lexical order, regardless of the directory in which they live 
>* Files with identical name replace each other
    
After making changes to a configuration file, restart `systemd-networkd.service`. 

To search for the available connection, run `sudo nmap -sn 192.168.1.0/24`