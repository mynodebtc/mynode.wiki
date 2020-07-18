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


***


# Setting up myNode on a standard PC/Laptop/Desktop (amd64) as a Dedicated Machine
(as discussed here: https://github.com/mynodebtc/mynode/issues/355 this is being added by @maltokyo )

1. Setup Base OS - Install Debian 10.4 Net-install via CD/USB stick etc:

   URL: [https://www.debian.org/CD/netinst/](https://www.debian.org/CD/netinst/)
(or, if you have special drivers for wifi etc required, you may need the version with drivers pre-installed, from here: http://cdimage.debian.org/cdimage/unofficial/non-free/firmware/ I needed this version that included the Wifi driver, otherwise, the installer was endlessly asking me for another CD-ROM)

   Follow these steps/instructions/choices once you are booted into the Debian install CD/USB on your computer:

    * Graphical Install
    * English, US, American English
    * Hostname: myNode
    * Domain Name: <LEAVE_EMPTY>
    * Root Password: bolt
    * Full Name: myNode
    * Username: mynode
    * Password: bolt
    * Timezone: Central
    * Partition: Guided Use Entire Disk, Continue with defaults and Yes for write changes to disk
    * CDs and Packages: No, Next, Next (if you get this step to choose these, for me it had an error and I skipped it, which I think is caused by the fact that it doesn't detect the install USB as a CD-ROM, but it doesn't matter as we don't want any of these anyway)
    * Software Selection: No GUI, No Print Server, Add SSH Server
    * Install Grub: Yes, /dev/sda (it won't ask if that is your only OS on this machine, it will just do it automatically)
    * Install Complete: Continue

2. Login as root / bolt to the newly installed debian machine and


    * Turn on the network by editing the interfaces file (you need to find out the name of your network card first, it changes from one hardware to another): `nano /etc/network/interfaces`.  You may need a wired network or something different, so refer to this: https://wiki.debian.org/NetworkConfiguration and make sure you have internet connection before proceeding to step3.  In the end, my file looks like this, but yours will probably differ, so use mine as reference only:

`# This file describes the network interfaces available on your system`
`# and how to activate them. For more information, see interfaces(5).`

`# The loopback network interface`
`auto lo`
`iface lo inet loopback`

`# add below part for mynode`
`auto wl0 #replace with your interface name, in the case below it is a wifi card`
`iface wl0 inet dhcp`
`wpa-psk 12345678 #your password for wifi`
`wpa-ssid stayout #your wifi network name`

    * Change ssh config to allow Root Login if you need to log in from another machine, ignore this step if you do all from the same machine. To enable SSH login for a root user run `nano /etc/ssh/sshd_config` and change the following line:
FROM:
`PermitRootLogin without-password`
TO:
`PermitRootLogin yes`

and then `service ssh reload`

You should now be able to login with root from another machine on your network if you need.


3. Install basic Software needed as pre-requisite for myNode installation:

   ```sh
   apt-get -y install sudo tmux make rsync curl gpg git
   useradd -p $(openssl passwd -1 bolt) -m -s /bin/bash admin
   adduser admin sudo
   ```

4. Delete the mynode user

   ```sh
   deluser mynode
   rm -rf /home/mynode
   exit
   ```

5. Login to machine as admin / bolt

6. Delete root password

   ```sh
   sudo passwd -d root
   ```

7. Update debian packages

   ```sh
   sudo apt-get -y update
   sudo apt-get -y upgrade
   ```

8. Run Sync to write all changes to disk

   ```sh
   sync
   ```

9. Make image of this disk now, if you later want to come back to this step and reinstall myNode for some reason later.  This is optional of course.

10. Reboot

11. Follow this ONLY down to the step called "Run make start_file_server" and stop after that:
https://github.com/mynodebtc/mynode#upgrading-your-mynode

then go to this one:
https://github.com/mynodebtc/mynode#convert-new-device-to-run-mynode
with command:
```sh
sudo make setup_new_debian
```
(I am not sure if I needed to do this line ABOVE here, and not sure what it did, I think it just downloads virtualbox image)

12. comment out these lines in setup/setup_device.sh as they make device unkown when we already know it is amd64 (I think this is a bug as amd64 is not detected correctly without commenting out this):

`#if [ $IS_UNKNOWN = 1 ]; then`
`#    echo "UNKNOWN DEVICE TYPE"`
`#    exit 1`
`#fi`

Also:
lndbits .env file path is wrong (it thinks you have the image, but it is wherever you cloned your GIT to), so first fix this part to a path that exists
```sh
   # Copy over config file
    cp /usr/share/mynode/lnbits.env /opt/mynode/lnbits/.env
```

13.
Run this from wherever mynode git base is (cd into it first) and replace IP address with IP of your own machine:
```sh
sudo ./setup/setup_device.sh 192.168.X.X
```


14. After reboot
Did this "upgrade" again just for good measure, but I don't think I needed it:
https://github.com/mynodebtc/mynode#upgrading-your-mynode

