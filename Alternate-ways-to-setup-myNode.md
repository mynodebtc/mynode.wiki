# Using Buster lite on Raspberry (raspi)

1. Download the buster lite image from https://www.raspberrypi.org/downloads/raspbian/
2. Flash the SD card using Balena etcher
3. Either connect a monitor to your rasp, or enable SSH
4. Login to your raspi, using
    * username: pi
    * password: raspberry
5. Ensure that internet is connected. Ethernet is more reliable than WiFi.
6. Open raspi-config and do the following
    * Update 8: Get latest configuration tool
    * Network Options 2: Hostname -> myNode
    * Boot Options 3: Choose Desktop / CLI -> Console
    * Boot Options 3: Wait for Network at Boot
    * Localisation 4: I2 -> US -> Central
    * Localisation 4: I4 -> US
    * Advanced 7: Expand Filesystem 
    * Advanced 7: Memory Split -> 16
    * Exit by selecting <Finish>, and <No> as no reboot is necessary
7. Add admin user
    * `sudo useradd -p $(openssl passwd -1 bolt) -m -s /bin/bash admin` (replace bolt with your chosen password)
    * `sudo adduser admin sudo`
8. Update OS
    * `sudo apt-get update && sudo apt-get -y upgrade`

9. Install some basics
    * `sudo apt-get -y install tmux git`

10. Reboot `sudo reboot`
11. Log back in as admin


12. Delete pi user
    * `sudo deluser pi`
    * `sudo rm -rf /home/pi`


13. Install Log2Ram (Armbian has own solution)
    * `cd /tmp`
    * `wget https://github.com/azlux/log2ram/archive/v1.4.4.tar.gz -O log2ram.tar.gz` (change the URL to match the latest release on https://github.com/azlux/log2ram/releases)
    * `tar -xvf log2ram.tar.gz`
    * `mv log2ram-* log2ram`
    * `cd log2ram`
    * `chmod +x install.sh`
    * `sudo ./install.sh`
    * `cd ~`

14. Sync `sync`

15. Clone the myNode repo `git clone https://github.com/mynodebtc/mynode.git` (This may include some untested commits)

16. Setup the web-server
    * `cd mynode`
    * `make rootfs`
    * `make start_file_server`
    * `cp setup/setup_device.sh ~`
    * `cd ~`

17. `sudo ./setup_device.sh localhost`
18. Let the magic happen! Repeat the last step if something goes wrong.