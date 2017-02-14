This page contains troubleshooting tips and techniques for when something on a fully configured AutoRally platform is now working. This is a working document that we continue to fill in as we debug and troubleshoot our own platforms.

## 1. Chrony
If Chrony on a OCS computer or compute box is not looking for the correct sources, make sure Chrony is being launched on startup with the correct configuration file and the appropriate information is entered into each file according to the Platform Configuration Instructions.

Software updates can re-enable Chrony autostart that will use an incorrect configuration file, so you may have to disable autostart according to Platform Configuration Instructions.

## 2. GPSD

If GPS has position fix, but Chrony does not see information from any PPS sources within a minute after starting GPSD, try:
    sudo killall gpsd
and then re-run gpsd according to Operating Procedures.

Software updates can re-enable GPSD autostart that will use an incorrect configuration file, so you may have to disable autostart according to Platform Configuration Instructions.

## 3. GPS

* Periodically going from  solid fix to 0 satellites, then back to a solid fix. This is likely the GPS board resetting because of inadequate input voltage or a short/broken wire somewhere in the GPS wiring harness between the GPS board and the serial to USB adapters plugged into the motherboard.

* Not dropping into any RTK fix mode. Verify that RTCM3 correction messages are being received by the XbeeNode at about 2.1Hz using the XbeeNode diagnostic topic. If not, restart the base station. If corrections are coming through, restart autorally core (autorally.launch) to restart gpsRover.

## 4. IMU

* You see `IMU rejected baud rate` on the command line, and no IMU diagnostic information appears in the OCS. You have to power cycle the IMU by powering down the compute box and disconnecting all power.

* One IMU diagnostic topic (imu_filter) will always be red, but two of the three IMU diagnostic topics are red and complain about timestamps indicates an problem. First, verify the system clock is synchronized to GPS time (diagnostic topic for chrony on the compute box is green), then restart autorally.launch. You may have to restart a couple times to for the IMU to be happy. This has something to do with the GPS PPS and timestamp timing being fed into the IMU, but we haven't figured out what exactly.