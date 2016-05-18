## Introduction

Because this project supports and maintains multiple AutoRally platforms and some configuration files are hardware-specific, it is useful to automate the process of determining which compute box and chassis the system is running on. For this purpose, we have created a "platform-agnostic launch system" which detects uniquely-identifying properties of peripherals attached to the platform and sets environment variables which our system uses to load the correct configuration files for each individual platform.

## Configuration Instructions

### 1. Udev Rules

`autorally/autorally_util/99-autoRally.rules` is a template for the [udev](https://en.wikipedia.org/wiki/Udev) rules used by the AutoRally project. You will need to follow the instructions in this file to fill in the necessary values for each device. If you are maintaining multiple platforms or spare components, you will need to duplicate some of the entries so that each device has its own entry.

Udev rules key off of properties associated with USB devices. To lookup the values of these properties for your devices, use the `udevadm` command.

For example, if I plug an Arduino Due into my computer, the computer might automatically assign that device to the path `/dev/ttyACM0`. If I then run this command:

```udevadm info --query=property /dev/ttyACM0```

I see the following output:

```
DEVLINKS=/dev/serial/by-id/usb-Arduino__www.arduino.org__Arduino_Due_Prog._Port_75439313737351F052A0-if00 /dev/serial/by-path/pci-0000:00:14.0-usb-0:4:1.0
DEVNAME=/dev/ttyACM0
DEVPATH=/devices/pci0000:00/0000:00:14.0/usb3/3-4/3-4:1.0/tty/ttyACM0
ID_BUS=usb
ID_MM_CANDIDATE=1
ID_MODEL=Arduino_Due_Prog._Port
ID_MODEL_ENC=Arduino\x20Due\x20Prog.\x20Port
ID_MODEL_ID=003d
ID_PATH=pci-0000:00:14.0-usb-0:4:1.0
ID_PATH_TAG=pci-0000_00_14_0-usb-0_4_1_0
ID_REVISION=0001
ID_SERIAL=Arduino__www.arduino.org__Arduino_Due_Prog._Port_75439313737351F052A0
ID_SERIAL_SHORT=75439313737351F052A0
ID_TYPE=generic
ID_USB_CLASS_FROM_DATABASE=Communications
ID_USB_DRIVER=cdc_acm
ID_USB_INTERFACES=:020201:0a0000:
ID_USB_INTERFACE_NUM=00
ID_VENDOR=Arduino__www.arduino.org_
ID_VENDOR_ENC=Arduino\x20\x28www.arduino.org\x29
ID_VENDOR_ID=2a03
MAJOR=166
MINOR=0
SUBSYSTEM=tty
USEC_INITIALIZED=4904433
```

Here I can see device information such as vendor, product, and serial number. Most devices in the udev rules template only need you to fill in the serial number, listed in these results as `ID_SERIAL_SHORT`.

**Cameras**

The PointGrey Flea3 USB3 Cameras have an additional identifier called the _GUID_. The camera's serial number is actually a combination of this GUID and other information. While udev will only key off of the camera's serial number, most of ROS and the AutoRally system use the GUID to uniquely identify cameras. For this reason, you will need to enter the GUIDs of your cameras in a few places during this configuration process, including this udev rules template.

The easiest way to find the GUID of your camera is to use `coriander`. Running `sudo coriander` while a camera is connected to your computer should launch a GUI application for controlling the cameras. In this window, you will see information about the camera, including its GUID. For this project, you will only need the 14 characters starting with a lower-case 'b', without any non-alphanumeric characters. For example, in the highlighted screenshot below, the shown GUID is `0x00b09d-0100d70a0a`, which for this project should be recorded as `b09d0100d70a0a`.

![alt text](coriander.png "Coriander screenshot")

### 2. Environment Variables

When launching the platform, you will source a setup script which will setup the necessary environment variables used by AutoRally. These setup scripts all rely on the `setupEnvVariables.sh` script found in `autorally/autorally_util`.

The primary purpose of this script is to identify which chassis the compute box is mounted to (if you have built more than one), and which cameras are connected (if you keep more than one left/right pair). There are a few things you will need to edit in this file.

* Chassis Identifiers
   Each chassis has an Arduino Due mounted inside of the electronics box. Each Arduino Due has a unique serial number, so we can use this number to identify which chassis the compute box is mounted to.
   
   In line _29_, replace `ARDUINO_DUE_SERIAL_NUMBER` with the serial number of your Arduino Due. (Refer to [1. Udev Rules](#1-udev-rules) for instructions on how to find this serial number.)
   
   In line _31_, replace `CHASSIS_NAME` with a unique string identifier. (For example, we use "alpha" and "beta" to distinguish our two chassis.)
   
   If you have a second chassis, uncomment lines _32_ through _34_ and insert the serial number and identifier for the second chassis.
   
   If you have more than two chassis, simply duplicate lines _32_ through _34_ for each additional chassis.
   
* Camera Identifiers
   In [1. Udev Rules](#1-udev-rules), you used udev rules to match a camera serial number to its GUID. In this step, we need to tell the system which cameras are mounted on the left side of the platform, and which cameras are on the right side.
   
   In line _44_, replace `GUID` in `arCamera_GUID` with the GUID of the right camera.
   
   In line _46_, replace `GUID` with the GUID of the right camera.
   
   If you have multiple compute boxes, or spare right cameras, uncomment lines _47_ through _49_ and fill in the GUID for the other camera. Similar to the chassis identifiers, duplicate and complete lines _47_ through _49_ for each additional camera.
   
   In line _56_, replace `GUID` in `arCamera_GUID` with the GUID of the left camera.
   
   In line _58_, replace `GUID` with the GUID of the left camera.
   
   Again, if you have multiple compute boxes or spare left cameras, uncomment and duplicate lines _59_ through _61_ for each additional camera.

### 3. Setup Scripts

ROS distributed launches establish one machine as the "master" machine, where rosmaster will run and coordinate ROS communication. Environment variables are used to tell ROS which host on the network should be used as master. We have condensed the necessary environment variable settings into a single setup script for each compute box, as well as one for running all nodes on your local host.

The template for these setup scripts is `autorally/autorally_util/setupEnvRemote.sh`. You should duplicate this file and replace "Remote" with the a unique string identifier for each compute box.

In each of these files, replace `COMPUTE_BOX_HOSTNAME` with the hostname (or static IP address) of the compute box. This value will need to be replaced on lines _4_ and _5_.

**Setup Aliases**

You may find it useful to make system-wide aliases for `source`-ing these setup scripts. To do so, add lines like the following to your `~/.bashrc` file.

```
alias Local="source <path to catkin workspace>/src/autorally/autorally_util/setupEnvLocal.sh"
alias COMPUTE_BOX_NAME="source <path to catkin workspace>/src/autorally/autorally_util/setupEnvCOMPUTE_BOX_NAME.sh"
```
