The basic remote access setup and configuration can be referred to [raspberrypi official document](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)
We have already stored several hotspot in the `wpa_config.conf`

However, for the current pi 3 B+, the config is not working due to customized setting of the image provider, Ubiqitis.

To search for the available connection, run `sudo nmap -sn 192.168.1.0/24`