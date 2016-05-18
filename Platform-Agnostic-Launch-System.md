## Contents
1. System Description
2. Configuration Instructions
   1. Udev Rules
   2. Environment Variables
   3. Setup Scripts
   
## System Description

## Configuration Instructions

### 1. Udev Rules

`autorally/autorally_util/99-autoRally.rules` is a template for the udev rules used by the AutoRally project. You will need to follow the instructions in this file to fill in the necessary values for each device. If you are maintaining multiple platforms or spare components, you will need to duplicate some of the entries so that each device has its own entry.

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

![](coriander.png)

### 2. Environment Variables

Complete the setupEnvVariables.sh template.

### 3. Setup Scripts

Complete and duplicate the setupEnvRemote.sh template for each chassis.
