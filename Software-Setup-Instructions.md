## Contents
1. [Setup udev rules for USB devices](#5-setup-udev-rules-for-usb-devices)
2. [Set roscore to auto start](#6-set-roscore-to-auto-start)
3. [Setup Camera](#7-setup-camera)
4. [Setup on-board sensors](#8-setup-on-board-sensors)
5. [Install M4api](#9-install-m4api)
6. [Clock synchronization setup - chrony and gpsd](#10-clock-synchronization-setup---chrony-and-gpsd)
7. [Configure IP adress and hosts/ssh](#11-configure-ip-adress-and-hostsssh)
8. [Change Power Button Behavior](#12-change-power-button-behavior)
9. [Add Command Aliases](#13-command-aliases)
10. [GPU Configuration](#14-gpu-configuration)
11. [Velodyne Configuration](#15-velodyne-configuration)

## 1. Setup udev rules for USB devices
**TODO: Update to reflect new templates.**
### Make and install rules file
Make a file with the udev rules for your devices, following the format of ./auto_rally_sandbox/99-autoRally.rules. Copy this file to /etc/udev/rules.d/, and restart the udev service.

```
sudo cp 99-autoRally.rules /etc/udev/rules.d/
sudo service udev restart
```
### Tips for generating rules file
On some systems, it may be necessary to add the user to the dialout group to allow read/write access to the serial ports:

`sudo adduser [USERNAME] dialout`

Or modify the permissions of the ports directly:

`sudo chmod a+rw /dev/PORT`

If the devices are not detected properly in /dev (when plugged in, new or broken hardware probably), you may have to find the new serial numbers. Do this by examining the output of the following command for the desired serial number (replacing /dev/ttyACM0 as needed):

`udevadm info -a -p $(udevadm info -q path -n /dev/ttyACM0)`

Then fill in the new serial number after the appropriate ATTRS{serial} attribute.

## 2. Set roscore to auto start

Do this only if you want roscore to start automatically when your computer starts up. This is generally only needed on machines that will serve as 'master' in a distributed launch.

In gnome-terminal, select Edit->Profiles... Add a new profile called 'roscore' and set "Title and Command->When Command Exits" to `Hold Terminal Open.`

In Ubuntu, open "Startup Applications" and go to Startup Applications->Add and enter:

    Name: roscoreAutostart
    Command: gnome-terminal --tab-with-profile roscore -x /home/muri/catkin_ws/src/auto_rally/auto_rally_sandbox/roscoreAutostart.sh

## 3. Setup Camera
**TODO: Update to only include parts needed for our current USB Cameras setup.**

#### PCI Express FireWire Card Driver:
**Only required if FireWire cameras will be connected to the computer**

Add the following line to the file "/etc/modules"<br/>
`acpiphp`<br/>
Requires a computer restart. Verify that the card is now listed using `lspci`.

#### Camera Drivers:
**TODO double check this**

`sudo apt-get install libraw1394-11 ros-indigo-camera1394`

#### Install FlyCapture
Install FlyCapture's dependencies with the following command:

```
sudo apt-get install libglademm-2.4-1c2a libgtkmm-2.4-1c2a libatkmm-1.6-dev libcairomm-1.0-dev libglibmm-2.4-dev libgtkglext1-dev libgtkglextmm-x11-1.2-0 libgtkglextmm-x11-1.2-dev libgtkmm-2.4-dev libpangomm-1.4-dev libpangox-1.0-dev libsigc++-2.0-dev
```

[Download](https://www.ptgrey.com/support/downloads) FlyCapture 2.8.3 (or greater) 64-bit for Ubuntu 14.04 and install by executing the provided install script.

**IMPORTANT:**During installation select 'no' if asked about making a symlink to any version of libraw1394, 'yes' to all others.

Verify that the camera is connected using `flycap` (does not require a computer restart)

#### Install dc1394 drivers

Getting the USB3.0 cameras to work with ROS requires a few, non intuitive configuration steps

1. First, [download](http://sourceforge.net/projects/libdc1394/files/) the libdc1394 driver. Extract the folder to somewhere where you can work with the files. 
2. In the libdc1394 folder, find the control.c file in /dc1394/usb/ . In that file, find the array with the camera vendor and product information. Add the parameters for your camera in that array. These parameters can be found using the lsusb command. 
3. In /dc1394/usb/capture.c, edit the method "usb_capture_setup". Find the call to libusb_fill_bulk_transfer. Replace the fifth parameter with f->frame.image_bytes.
4. In the libdc1394 folder, run `./configure` followed by `make && sudo make install && ldconfig`

#### Expand allowable USB packet size

In order to get full-resolution, full-color, and full-framerate images from DC1394, we have to tell Linux to let larger packets through the USB interface. This can be accomplished with the following command.
```
sudo sed -i 's/GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"/GRUB_CMDLINE_LINUX_DEFAULT="quiet splash usbcore.usbfs_memory_mb=1000"/g' /etc/default/grub
```
After running this command, you will have to restart your computer before the operating system will acknowledge this change.

#### Add GUIDs to launch system

1. In our auto_rally_sandbox folder, find and run sudo ./guid.out. This will print the GUIDs of any currently connected cameras. Copy this GUID and place it in the appropriate .yaml file under camera_name: .
2. If a launch file does not exist, create a new launch file in vision/launch. This launch file should reference the .yaml file where the camera GUID is referenced.
3. Take ownership of the USB bus by running `sudo chmod -R 777 /dev/bus/usb/`. Later, we will tell the computer to run this automatically on startup.
4. The camera should be working now. To test it, you can run `coriander`.
 
Troubleshooting:

ERROR: Cannot get device config ROM. Resolution: Make sure you have changed the /dev/usb permissions. You can verify this by running lsusb. This will output information on all the USB devices, including a string similar to "BUS 00X DEVICE 00Y". Run ls -l /dev/bus/00X/00Y. If the permissions are not crwxrwxrwx, ROS cannot use the camera
detect
ERROR: Checkered/flickering/incomplete images. RESOLUTION: If your images are corrupted, check that you 
made the patch from step 3. This patch adjusts the size of the data buffer and, if not performed, can cause problems such as buffer overflow which contribute to corrupted images.

#### Setup automatic permissions
* Open the sudoers editor with `sudo visudo`. Add the following lines to the end of the file.
```
Cmnd_Alias ARCAMSET = /bin/chmod -R 777 /dev/bus/usb/
muri ALL=(root) NOPASSWD: ARCAMSET
```
* Write the file (Ctrl-O) and exit the editor (Ctrl-X).
* Open the "Startup Applications" utility.
* Select "Add".
* Enter a meaningful name (ie. Camera Permissions), and paste the following line in the "Command:" field, replacing "muri" with your username, and ensuring that the path points to your cloned repo's location.
```
/home/muri/ros_workspace/src/auto_rally/auto_rally_sandbox/setCameraPermissions.sh
```
* Click "Save" and close Startup Applications Preferences. You are done. Permissions will now be set when you log in.

#### Camera Triggering
To enable triggering, launch Coriander and set Trigger to "External" in the Services tab. The camera will keep this setting after Coriander is closed.


## 4. Setup on-board sensors

**TODO: Do we need to do this on dev computers?**

#### Install nct6775 driver
Clone or download the latest version of the nct6775 driver from groeck's GitHub account.

`git clone https://github.com/groeck/nct6775.git ~/nct6675`

Build and install this driver.

`make && sudo make install`

Add the following line to /etc/modules to tell Ubuntu to load the nct6775 driver on startup.

`nct6775`

After a system restart, the nct6775 driver should be loaded.

#### Scan for other sensors

Scan system for sensors, answer yes to all questions

`sudo sensors-detect`

#### Double check sensors setup
If you run the `sensors` command, you should see an entry for coretemp-isa-#### and an entry for nxt6791-isa-####

#### Setup iwconfig permissions
`iwconfig` only shows link quality measures to the root user. In order for our software to get this information, we must allow `sudo iwconfig` to be run without requiring the sudoers password. To do this, add the following line to /etc/sudoers through the `sudo visudo` editor.

`muri ALL=(root) NOPASSWD: /sbin/iwconfig`

## 5. Install M4api

To setup access to the M4-ATX powersupply, you'll need to install the M4API from mini-box.com

1. Clone or download and extract the archive of ktossell's m4api GitHub repository [here](https://github.com/ktossell/m4api)
2. Open a new terminal in the extracted folder.
3. Make a build directory:

        mkdir build
        cd build
4. Configure the installation directory for cmake. One way to do this is to run `ccmake ..` and change CMAKE_INSTALL_PREFIX to /usr.
5. Install the API

        make
        sudo make install
6. Add the following line to the end of the sudoers file by running `sudo visudo`

        muri ALL=(root) NOPASSWD: /usr/bin/m4ctl

**NOTE:** It is suspected, though not thoroughly confirmed, that m4api will work with our ASUS Z871-Deluxe motherboards _ONLY_ when plugged into the lowest port of the 4-port USB-3.0 tower. See highlight in the image below.

![](https://github.com/i-team/auto_rally/blob/master/auto_rally_sandbox/wiki/images/m4api-usb.JPG)

## 6. Clock synchronization setup - chrony and gpsd
**TODO: Update with new template files.**

###Only required if the computer will be part of a running system

We use chrony to synchronize the clocks on all computers within a distributed ROS system. The robot acts as an NTP server, and all external machines synchronize their clocks to the robot's. Using gpsd, the chrony server can synchronize its clock to the reported GPS time coupled with the GPSs pps signal. The GPS is a stratum 0 clock, so the chrony server onboard the robot is configured as a stratum 1 clock.

[Download](http://download.tuxfamily.org/chrony) and [install](http://chrony.tuxfamily.org/manual.html#Installation). the latest version of chrony.

Configure chrony to start using the correct .conf file on startup:
* chronyClient.conf - use to sync clock to remote server (operator control station laptop or similar)
* chronyServer.conf - use if the computer is going to be clock server (computing on robot)

Add the following lines to /etc/rc.local, depending on your setup. Make sure to update the location of the chronyServer.conf file where reuired. (gpsd assumes the GPS device is configured according to the GPS Setup)

**chronyServer on a project machine**

```
sudo chronyd -f /home/muri/catkin_ws/src/auto_rally/auto_rally_sandbox/chronyServer.conf -r
#give chrony time to start and make port available for gpsd
#sleep 2
#stty 115200 < /dev/arGPSroverPortB
#sudo gpsd /dev/arGPSroverPortB -n
```

For GPSD to automatically run on startup (taken from [here](https://www.raspberrypi.org/forums/viewtopic.php?f=45&t=53644)), `edit /etc/default/gpsd`:
```
# Default settings for gpsd.
# Please do not edit this file directly - use `dpkg-reconfigure gpsd' to
# change the options.
START_DAEMON="true"
GPSD_OPTIONS="/dev/arGPSroverPortB -n"
DEVICES=""
USBAUTO="true"
GPSD_SOCKET="/var/run/gpsd.sock"
```

**chronyClient on a project machine:**

```
sudo chronyd -f /home/muri/catkin_ws/src/auto_rally/auto_rally_sandbox/chronyClient.conf -r
```

**chronyClient on your own machine:**
* Copy the configuration file to the default location
```
sudo cp [REPOSITORY-LOCATION]/auto_rally/auto_rally_sandbox/chronyClient.conf /etc/chrony.conf
```

* Change the `keyfile` line in newly created `/etc/chrony.conf` file to:
```
keyfile [REPOSITORY-LOCATION]/auto_rally/auto_rally_sandbox/chrony.keys
```
And add the following line to /etc/rc.local
```
sudo chronyd -r
```

Restart the computer to start chrony and gpsd.

## 7. Configure IP adress and hosts/ssh

###Only required if the computer will be part of the running system

Configure and record a static IP address for your computer when connected to an auto_rally network (wired and/or wireless) following the [IP Addresses instructions](IP Addresses, Wireless-AP).  A list of AutoRally IP addresses is [here](https://github.com/i-team/auto_rally/wiki/IP-Addresses,-Wireless-AP).

Add any (likely all) of the desired devices to `/etc/hosts` on your machine.

Also add your device's information to `/etc/hosts` on any machines the computer will communicate with:

```
XXX.XXX.XXX.XXX your-hostname
```

Create an ssh key if needed:
```
ssh-keygen -t rsa -C "your_email@example.com"
```

Verify that you can ssh into any device you wish to communicate with using ROS. Once connected, transfer your client key to the laptop. Then transfer that device's key to your computer.

```
ssh-copy-id <username>@<host>
```

If you need to first generate a key, go [here](https://help.ubuntu.com/community/SSH/OpenSSH/Keys)


###IMPORTANT: Disable IPv6

Ubuntu 14.04 on the GATech network and with our hardware seems to have some problems with IPv6.  The symptoms are extremely slow package downloading and extremely slow apt-get update.  You need to add the following lines to `/etc/sysctl.conf` :

```
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

You can then do a `sudo sysctl -p` to re-load this configuration file.

## 8. Change Power Button Behavior
This is only needed for the on-board computer.
Run the following command to change the power button's behavior to shutdown the computer without a dialog prompt.

`gsettings set org.gnome.settings-daemon.plugins.power button-power shutdown`

## 9. Add Command Aliases
**TODO: Update with agnostic launch changes & mark as optional.**

All compuers should have this.  Add the following two lines to the bottom of .bashrc:
```
alias Alpha="source /home/muri/catkin_ws/src/auto_rally/auto_rally_sandbox/setupAlpha.sh"
alias Beta="source /home/muri/catkin_ws/src/auto_rally/auto_rally_sandbox/setupBeta.sh"
alias Local="source /home/muri/catkin_ws/src/auto_rally/auto_rally_sandbox/setupLocal.sh"
```

## 10. GPU Configuration
**TODO: Only needed for on-board computer**

Install the NVIDIA driver
```
sudo apt-get install nvidia-340
sudo apt-get update
```

Retrieve the CUDA repository package for Ubuntu 14.04 from the [CUDA download site] (https://developer.nvidia.com/cuda-downloads) and install it in the terminal.

```
sudo dpkg -i cuda-repo-ubuntu1404_6.5-14_amd64.deb 
sudo apt-get update
sudo apt-get install cuda
```

Add the path to the .bashrc file
```
export CUDA_HOME=/usr/local/cuda-6.5 
export LD_LIBRARY_PATH=${CUDA_HOME}/lib64 
 
PATH=${CUDA_HOME}/bin:${PATH} 
export PATH
```

Restart the computer now and make sure everything works when the hdmi is plugged into the NVIDIA GPU.

Switch the hdmi cable to i-GPU. If you get a black screen with a ‘x’ cursor, then
```
sudo apt-get install ppa-purge
sudo ppa-purge ppa:unity-team/staging

sudo apt-get update
sudo apt-get install --reinstall ubuntu-desktop
sudo apt-get install unity
```

Reboot

## 11. Velodyne Configuration

**TODO: Only needed for on-board computer.**

Instructions for installing the Velodyne VLP-16 Lidar module is as follows:
Inspired from [these HDL-32E Lidar setup instructions](http://wiki.ros.org/velodyne/Tutorials/Getting%20Started%20with%20the%20HDL-32E). Please refer to the HDL-32E instructions if confused.

Install the driver
```
sudo apt-get install ros-indigo-velodyne
```
Power the LIDAR via the included adapter
Connect the LIDAR to an Ethernet port on your computer.
Ensure that a static IP is assigned to eth0, which can be viewed via ifconfig.
If a static IP is not assigned to eth0, please refer to the [IP Addresses page in the documentation](https://github.com/i-team/auto_rally/wiki/IP-Addresses,-Wireless-AP). This will ensure that eth0 always has the same IP address

Add a static route to the LIDAR's IP address. The default IP address for the VLP-16 can be found in the manual, which can be downloaded [here](http://velodynelidar.com/vlp-16.html).
```
sudo route add 192.168.XX.YY eth0
```

Launch the provided pointcloud generation launchfile, specifying the absolute path of the calibration file that was generated in the previous step. 
```
roslaunch velodyne_pointcloud 32e_points.launch calibration:=/path/to/catkin_ws/src/auto_rally/auto_rally_sandbox/velodyne_vlp16_calibration.yaml
```

Launch rviz, with the "velodyne" frame as the fixed frame to verify the visualization works.
```
rosrun rviz rviz -f velodyne
```
In the "displays" panel, click "Add", then select "Point Cloud2", then press "OK".
In the "Topic" field of the new "Point Cloud2" tab, enter "/velodyne_points" 