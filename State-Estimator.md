[note]: note_icon.png "Note"

### Introduction

This tutorial describes how the operation of the state estimator for the AutoRally platform.  The state estimator takes as input GPS location and IMU measurements (linear acceleration and angular velocity).  It fuses these sources of information together to produce an estimate of the position and velocity of the vehicle.  This estimate is then published, in real time, to the /pose_estimate topic for use by other processes and controllers on the vehicle.

Conceptually, this integration is similar the job performed by a Kalman filter in an INS.  The IMU provides very high rate information about the change in velocity and orientation.  However, this information must be integrated over time.  Because the sensors are effected by noise and a time-varying bias component, the estimate will drift from reality quickly by itself.  GPS can provide long-term drift-free information about position, but is slow to update and provides no orientation information.  By combining the information from both, a highly accurate, fast update position estimate can be obtained.

### Operation

In simulation, you simply need to run the `stateEstimator.launch` file in autorally_core.  This file is configured to read simulated GPS and IMU messages and publish a state estimate.  A position and velocity estimate is published to `/pose_estimate` as `nav_msgs/Odometry` message.  This estimate includes x, y, z position, orientation, body frame rotation rates and global frame velocity.

The state estimator creates a local cartesian coordinate system centered at the GPS location of the car when the estimator is first started.  This coordinate system (East North Up convention [Wikipedia](https://en.wikipedia.org/wiki/Axes_conventions)) has its origin at the gps point first recorded by the state estimator.

In order for the estimator to converge, acceleration is required.  Accelerating forward and braking, as well as cornering, give the estimator information about global orientation that cannot be obtained while sitting still or driving at a constant speed.  For this reason, if the vehicle is stationary for a long period of time, the heading is likely to drift.

### Debugging
The first debugging step is to open RViz and view the Odometry information being produced.  `/pose_estimate` publishes an Odometry message that can be directly displayed by RViz.  The global reference frame for RViz needs to be changed to `odom` (currently the frame published in the odometry message).  During normal operation, you should see small arrows graphed, following the track you are driving with the vehicle, and point in the direction your vehicle is facing.  Sometimes the estimator finds an incorrect local minimum, or diverges for some other reason.  In this case, the estimator should be restarted.

When running on the AutoRally hardware, the state estimator requires the GPS and IMU messages to be correctly timestamped with respect to the system clock.  This is accomplished through a combination of gpsd and chrony for the system clock and hardware pps input into the IMU.  The OCS shows a diagnostic message related to time synchronization, and this message should stay green if the synchronization is working correctly.  If this is not working correctly, refer to the operating instructions for further information.