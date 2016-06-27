[note]: note_icon.png "Note"

### Introduction

This tutorial describes how the operation of the state estimator for the AutoRally platform.  The state estimator takes as input GPS location and IMU measurements (linear acceleration and angular velocity).  It fuses these sources of information together to produce an estimate of the position and velocity of the vehicle.  This estimate is then published, in real time, to the /pose_estimate topic for use by other processes and controllers on the vehicle.

Conceptually, this integration is similar the job performed by a Kalman filter in an INS.  The IMU provides very high rate information about the change in velocity and orientation.  However, this information must be integrated over time.  Because the sensors are effected by noise and a time-varying bias component, the estimate will drift from reality quickly by itself.  GPS can provide long-term drift-free information about position, but is slow to update and provides no orientation information.  By combining the information from both, a highly accurate, fast update position estimate can be obtained.

### Operation

In simulation, you simply need to run the stateEstimator.launch file in autorally_core.  This file is configured to read simulated GPS and IMU messages and publish a state estimate.  A position and velocity estimate is published to /pose_estimate as nav_msgs/Odometry message.  This estimate includes x, y, z position, orientation, body frame rotation rates and global frame velocity.

The state estimator creates a local cartesian coordinate system centered at the GPS location of the car when the estimator is first started.  This coordinate system (East North Up convention [Wikipedia](https://en.wikipedia.org/wiki/Axes_conventions)) has its origin at the gps point first recorded by the state estimator.

In order for the estimator to converge, acceleration is required.  Accelerating forward and braking, as well as cornering, give the estimator information about global orientation that cannot be obtained while sitting still or driving at a constant speed.  For this reason, if the vehicle is stationary for a long period of time, the heading is likely to drift.