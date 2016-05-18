[note]: note_icon.png "Note"

![alt text][note]  This document is a work-in-progress. While most sections are complete and accurate, some may change, move, or be deleted as our work continues.

## Introduction

When preparing an AutoRally platform, there is some configuration that must be done on the compute box and operator laptop. The following instructions will guide you through this process. Unless otherwise noted, each step should be completed on both the compute box and operator laptop.

![alt text][note]  Before beginning these instructions, you should complete the software setup instructions found in `autorally/README.md`.

## Contents
1. [Install Tools](#1-install-tools)
2. [Set roscore to auto start](#2-set-roscore-to-auto-start)
3. [Clock synchronization setup (chrony)](#3-clock-synchronization-setup-chrony)
4. [Configure IP adress and hosts/ssh](#4-configure-ip-adress-and-hostsssh)
5. [Setup on-board sensors](#5-setup-on-board-sensors)
6. [Install M4api](#6-install-m4api)
7. [Change Power Button Behavior](#7-change-power-button-behavior)
8. [GPU Configuration](#8-gpu-configuration)
9. [Setup Camera](#9-setup-camera)
10. [Configure XBees](#10-configure-xbees) *
11. [Configure GPS](#11-configure-gps) *
12. [Setup RunStop Arduino](#12-setup-runstop-arduino) *
13. [Setup Compute Box Arduino](#13-setup-compute-box-arduino) *
14. [Setup udev rules for USB devices](#14-setup-udev-rules-for-usb-devices)
15. [Setup Platform Launch System](#15-setup-platform-launch-system)
16. [Add Command Aliases](#16-add-command-aliases)
17. [Setup Compute Box Data Drive](#17-setup-compute-box-data-drive)


## 1. Install Tools
Run this command to install tools needed to setup the platform.

```sudo apt-get install arduino cutecom coriander```

## 2. Set roscore to auto start
![alt text][note]  This step is only needed for AutoRally compute boxes.

In our distributed launch setup, the compute box on the vehicle acts as the 'master' for the ROS distributed launch. This requires that `roscore` starts automatically, when the machine starts.

In gnome-terminal, select Edit->Profiles... Add a new profile called "roscore" and set `Title and Command->When Command Exits` to `Hold Terminal Open.`

In Ubuntu, open "Startup Applications" and go to `Startup Applications->Add` and enter:
```
Name: roscoreAutostart
Command: gnome-terminal --tab-with-profile roscore -x (path to catkin workspace)/src/autorally/autorally_util/roscoreAutostart.sh
```

## 3. Clock synchronization setup (chrony)
We use chrony to synchronize the clocks on all computers within a distributed ROS system. The robot acts as an NTP server, and all external machines synchronize their clocks to the robot's. Using gpsd, the chrony server can synchronize its clock to the reported GPS time coupled with the GPSs pps signal. The GPS is a stratum 0 clock, so the chrony server onboard the robot is configured as a stratum 1 clock.

### Install Chrony
Install [chrony](http://chrony.tuxfamily.org) using the following command.

```sudo apt-get install chrony```

### Complete Configuration Templates

In `autorally/autorally_util/`, you will find three chrony configuration templates. The following list shows the lines you will need to complete to make these files valid.

1. chrony.keys
   * PASSWORD (_line 14_)
      * This is the admin password for your chrony server. You can leave it as the default or change it as you like.
2. chronyClient.conf
   * AUTORALLY_COMPUTE_BOX_HOSTNAME (_line 46_)
      * Add one of these lines, with the correct hostname, for each AutoRally compute box.
   * ABSOLUTE_PATH/chrony.keys (_line 112_)
      * Replace `ABSOLUTE_PATH` with the absolute path to the folder containing the chrony.keys file. (ie. <path to catkin workspace>/src/autorally/autorally_util/).
   * AUTORALLY_COMPUTE_BOX_HOSTNAME (_line 157_)
      * Add one of these lines, with the correct hostname, for each AutoRally compute box.
   * cmdallow (_line 258_)
      * Make sure the partial IP address shown on this line matches the IP addresses on your local network.
3. chronyServer.conf
   * peer OTHER_COMPUTE_BOX_HOSTNAME (_line 71_)
      * Add an entry, with the correct hostname, for each AutoRally compute box.
   * ABSOLUTE_PATH/chrony.keys (_line 108_)
      * Replace `ABSOLUTE_PATH` with the absolute path to the folder containing the chrony.keys file. (ie. <path to catkin workspace>/src/autorally/autorally_util/).
   * allow (_line 182_)
      * Make sure the partial IP address shown on this line matches the IP addresses on your local network.
   * cmdallow (_line 254_)
      * Make sure the partial IP address shown on this line matches the IP addresses on your local network.

### Configure chrony to start using the correct .conf file on startup

#### Compute Box (chrony server)
Add the following lines to /etc/rc.local. Make sure to update the location of the chronyServer.conf file where required.
```
sudo chronyd -f <path to catkin workspace>/src/autorally/autorally_util/chronyServer.conf -r
```

#### Operator Laptop (chrony client)
Add the following lines to /etc/rc.local. Make sure to update the location of the chronyServer.conf file where required.
```
sudo chronyd -f <path to catkin workspace>/src/autorally/autorally_util/chronyClient.conf -r
```

![alt text][note]  You will need to restart the computer to start chrony.

## 4. Configure IP adress and hosts/ssh
For the ROS distributed launch system to work, your compute boxes and operator laptops will need to have static IP addresses assigned and be on the same network. We suggest assigning in the 192.168.XXX.XXX range, but this is not a requirement.

Once you have static IP addresses assigned, follow these steps to enable ROS to SSH between your devices without requiring login credentials.

1. Add all other devices (compute boxes and operator laptops) to `/etc/hosts`. Each entry should look like this:

   ```192.168.<XXX>.<XXX> <hostname>```
2. Create an SSH key for your computer, if you don't already have one.

   ```ssh-keygen -t rsa -C "<your_email@example.com>"```
3. If you are setting up an AutoRally compute box, do the following for each operator laptop
   1. SSH into the operator laptop
      
      ```ssh <remote username>@<remote hostname>```
   2. Copy your key to that operator laptop
   
      ```ssh-copy-id <your username>@<your hostname>```
   3. SSH back into your compute box (from the operator laptop, via the SSH connection you already have open)
   
      ```ssh <your username>@<your hostname>```
   4. Copy the operator laptop's key to your compute box
   
      ```ssh-copy-id <remote username>@<remote hostname>```

## 5. Setup on-board sensors

![alt text][note]  This step is only needed for AutoRally compute boxes.

### Install nct6775 driver
Clone or download the latest version of the nct6775 driver from groeck's GitHub account.

`git clone https://github.com/groeck/nct6775.git ~/nct6675`

Build and install this driver.

`make && sudo make install`

Add the following line to /etc/modules to tell Ubuntu to load the nct6775 driver on startup.

`nct6775`

After a system restart, the nct6775 driver should be loaded.

### Scan for other sensors

Scan system for sensors, answer yes to all questions

`sudo sensors-detect`

### Double check sensors setup
If you run the `sensors` command, you should see an entry for coretemp-isa-#### and an entry for nxt6791-isa-####

### Setup iwconfig permissions
`iwconfig` only shows link quality measures to the root user. In order for our software to get this information, we must allow `sudo iwconfig` to be run without requiring the sudoers password. To do this, add the following line to /etc/sudoers through the `sudo visudo` editor.

`<username> ALL=(root) NOPASSWD: /sbin/iwconfig`

## 6. Install M4api

![alt text][note]  This step is only needed for AutoRally compute boxes.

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

![alt text][note]  It is suspected, though not thoroughly confirmed, that m4api will work with the ASUS Z87I-Deluxe motherboards _ONLY_ when plugged into the lowest port of the 4-port USB-3.0 tower. See highlight in the image below.

![](m4api-usb.JPG)

## 7. Change Power Button Behavior
![alt text][note]  This step is only needed for AutoRally compute boxes.

Run the following command to change the power button's behavior to shutdown the computer without a dialog prompt.

`gsettings set org.gnome.settings-daemon.plugins.power button-power shutdown`

## 8. GPU Configuration
![alt text][note]  This step is only needed for AutoRally compute boxes.

Install the NVIDIA driver
```
sudo apt-get install nvidia-340
```

Retrieve the CUDA repository package for Ubuntu 14.04 from the [CUDA download site] (https://developer.nvidia.com/cuda-downloads) and install it in the terminal.

```
sudo dpkg -i cuda-repo-ubuntu1404_6.5-14_amd64.deb 
sudo apt-get update
sudo apt-get install cuda
```

Add the path to the `~/.bashrc` file
```
export CUDA_HOME=/usr/local/cuda-6.5 
export LD_LIBRARY_PATH=${CUDA_HOME}/lib64 
 
PATH=${CUDA_HOME}/bin:${PATH} 
export PATH
```

Restart the computer now and make sure everything works when the hdmi cable is plugged into the NVIDIA GPU.

Switch the hdmi cable to i-GPU. If you get a black screen with a ‘x’ cursor, then run these commands:
```
sudo apt-get install ppa-purge
sudo ppa-purge ppa:unity-team/staging

sudo apt-get update
sudo apt-get install --reinstall ubuntu-desktop
sudo apt-get install unity
```

Finally, reboot the compute box.

## 9. Setup Camera

#### Install FlyCapture
Install FlyCapture's dependencies with the following command:

```
sudo apt-get install libglademm-2.4-1c2a libgtkmm-2.4-1c2a libatkmm-1.6-dev libcairomm-1.0-dev libglibmm-2.4-dev libgtkglext1-dev libgtkglextmm-x11-1.2-0 libgtkglextmm-x11-1.2-dev libgtkmm-2.4-dev libpangomm-1.4-dev libpangox-1.0-dev libsigc++-2.0-dev
```

[Download](https://www.ptgrey.com/support/downloads) the latest version of FlyCapture, 64-bit for Ubuntu 14.04, and install by executing the provided install script.

**IMPORTANT:** During installation select 'no' if asked about making a symlink to any version of libraw1394, 'yes' to all others.

You should now be able to connect a PointGrey camera into the machine and view it by running `flycap`.

#### Build and install dc1394 drivers
While libdc1394 was automatically installed by ROS, the available binaries do not work with the USB3 Flea3 cameras. Thus, we need to reinstall from source.

1. First, [download](http://sourceforge.net/projects/libdc1394/files/) the latest libdc1394 driver (2.2.4 as of this writing). Extract the folder to somewhere where you can work with the files. 
2. In `/dc1394/usb/capture.c`, edit the method `usb_capture_setup`. Find the call to `libusb_fill_bulk_transfer`. Replace the fifth parameter with `f->frame.image_bytes`.
3. In the libdc1394 folder, run `./configure` followed by `make && sudo make install && sudo ldconfig`

#### Expand allowable USB packet size
_From PointGrey's Technical Application Note, [Using Linux with USB 3.0](https://www.ptgrey.com/tan/10685)_

By default, Linux limits image capture to 2 MB. To capture images over 2 MB, extend the USBFS limit
on how many buffers can be locked into the driver. This is done by updating the boot params in grub.
You can set the memory limit until the next reboot, or set it permanently.

To set the maximum usbfs memory limit permanently:

1. Open the /etc/default/grub file in any text editor. Find and replace:

   ```GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"```
   
   with this:
   
   ```GRUB_CMDLINE_LINUX_DEFAULT="quiet splash usbcore.usbfs_memory_mb=1000"```
2. Update grub with these settings:
   
   ```sudo update-grub```
3. Reboot and test a USB 3.0 camera.

#### Add GUIDs to launch system

**TODO**

Coriander will show us the GUID, no need for guid.out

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
<username> ALL=(root) NOPASSWD: ARCAMSET
```
* Write the file (Ctrl-O) and exit the editor (Ctrl-X).
* Open the "Startup Applications" utility.
* Select "Add".
* Enter a meaningful name (ie. Camera Permissions), and paste the following line in the "Command:" field, replacing "muri" with your username, and ensuring that the path points to your cloned repo's location.
```
<path to catkin workspace>/src/autorally/autorally_util/setCameraPermissions.sh
```
* Click "Save" and close Startup Applications Preferences. You are done. Permissions will now be set when you log in.

## 10. Configure XBees
1. Download and install [XCTU](http://www.digi.com/products/wireless-wired-embedded-solutions/zigbee-rf-modules/xctu) (This is a Windows tool.)

2. Connect each XBee to the computer and open the XBee's settings in XCTU.

3. Configure the XBee's settings as follows.

   **Xbee Coordinator settings** (sits on same machine as run stop box)
   * NI (Node Identifier) - XBEECOORDINATOR1
   * NO (Node Discovery Options) - 5
   * DD (Device Type Identifier) - 70000
   * BD (Baud Rate) - 230400 \[8\]
   * AP (Api Enable) - API Without Escapes \[1\]

   **Xbee Node** (on robot)
   * NI (Node Identifier) - XBEEPLATFORM1
   * DD (Device Type Identifier) - 70000
   * BD (Baud Rate) - 230400 \[8\]
   * AP (Api Enable) - API Without Escapes \[1\]

   ![alt text][note]  Each XBee needs to have a unique Node Identifier (NI) (ie. XBEECOORDINATOR1, XBEECOORDINATOR2, XBEEPLATFORM1, XBEEPLATFORM2, etc...)

## 11. Configure GPS
Configuration instructions for the hemisphere Hemisphere R320 base station and Eclipse P303 rover.

### RTK Base Station
Base station Power is provided by a 12V AC/DC converter connected to the base station power plug. Data comes from the Port A and B USB/serial connections on the device.

The base station outputs data on 2 USB ports, arGPSBasePortA, arGPSRoverPortB, connected to ports A and B, respectively, of the GPS, with appropriate definitions in the udev rules file. Port A is used to get position information from the base station in NMEA0183 messages, and port B is used to receive RTK corrections for broadcast to rovers in RTCM3 format. This assumes L1/L2, RTK, GLONASS activations on all devices and 20Hz on the rovers.

To configure the base station, connect via your program of choice to ports on the GPS device (cutecom is easy to use), and enter the following commands, with `cr,lf` line endings:

Port A: arGPSBasePortA
```
$JBAUD,115200
$JMODE,GPSONLY,NO
$JMODE,GLOFIX,YES
$JASC,GLGSV,1
$JASC,GPGSV,1
$JASC,GNGSA,1
$JASC,GPGST,1
$JASC,GPGNS,1
$JSAVE
```
To confirm the desired messages are being output, verify the response to `$JSHOW,GP` is:
```
$>JSHOW,GP,GNS,1.0,GSV,1.0,GST,1.0,GNGSA,1.0,GLGSV,1.0
```

Port B: arGPSBasePortB
```
$JBAUD,115200
$JMODE,base,yes
$JASC,RTCM3,1
$JRTK,5,1
$JSAVE
```

### Rover
Power is supplied to the rover by a 3.3V supply, and antenna power is provided by a separate 5V power supply. All power and data into and out of the rover goes through the 20pin interface cable.

The rover outputs data on 2 USB ports, arGPSRoverPortA, arGPSRoverPortB, and has one port dedicated to RTK input, arGPSRoverPortD, connected to ports A, B, and D, respectively, of the GPS, with appropriate definitions in the udev rules file. Port A is used to get position information from the base station as NMEA0183 messages, port B is used by gpsd, and port D is used to relay RTK corrections received from the base station to the rover. For gpsd to have the highest accuracy, the pps output form the rover is connected to the DCD pine of the port b serial to USB interface board, along with a 10kohm resistor from pps line to ground. This configuration was taken from [here](http://atoomnet.net/time-server-using-1pps-gps-receiver/).

To configure the rover, connect via your program of choice to ports on the GPS device (cutecom is easy to use), and enter the following commands, with cr,lf line endings (configuration of port D on the rover is fixed):

![alt text][note]  The default baud rate for ports A, B, and C is 19200. Once you send `$JBAUD,115200`, the device will immediately switch to baud rate 115200. You will need to close your connection and reopen with baud rate 115200 to send the rest of the configuration commands.

Port A: arGPSRoverPortA
```
$JBAUD,115200
$JDIFF,BEACON
$JASC,PSAT,RTKPROG,1
$JASC,PSAT,RTKSTAT,1
$JMODE,GPSONLY,NO
$JMODE,GLOFIX,YES
$JASC,GLGSV,1
$JASC,GPGSV,1
$JASC,GNGSA,1
$JASC,GPGST,1
$JASC,GPGNS,20
$JSAVE
```

To confirm the desired messages are being output, verify the response to `$JSHOW,GP` is:
```
$>JSHOW,GP,GNS,20.0,GSV,1.0,GST,1.0,GNGSA,1.0,GLGSV,1.0
```

Port B: arGPSRoverPortB
```
$JBAUD,115200
$JASC,GPGGA,1
$JASC,GPGLL,1
$JASC,GPGSA,1
$JASC,GPGST,1  
$JASC,GPVTG,1 
$JASC,GPZDA,1 
$JSAVE
```

## 12. Setup RunStop Arduino
**Coming Soon**

## 13. Setup Compute Box Arduino
**Coming Soon**

## 14. Setup udev rules for USB devices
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

## 15. Setup Platform Launch System
**TODO: Setup Platform Launch System**

## 16. Add Command Aliases
**TODO: Update with agnostic launch changes & mark as optional.**

All compuers should have this.  Add the following two lines to the bottom of .bashrc:
```
alias Alpha="source /home/muri/catkin_ws/src/autorally/autorally_sandbox/setupAlpha.sh"
alias Beta="source /home/muri/catkin_ws/src/autorally/autorally_sandbox/setupBeta.sh"
alias Local="source /home/muri/catkin_ws/src/autorally/autorally_sandbox/setupLocal.sh"
```
## 17. Setup Compute Box Data Drive
1. Use gparted to create a new MSDOS partition table on the drive with a single, primary ext4 partition.
2. Add an entry to `/etc/fstab` to tell the OS to mount the data drive to `/media/data` when the machine starts, by running this command:

   ```sudo echo "[partition path]    /media/data   ext4    defaults     0        2" >> /etc/fstab```
   
3. Give your user access to the data drive by running this command:

   ```sudo chown -R <username>:<username> /media/data```


