# Introduction
The WheelOdometry node receives the servo status and wheel speeds to estimate the vehicle's linear velocities and yaw rate. This node provides significant information for the state estimator because it adds constraints to the vehicle's pose so that it can continue to run even when the IMU or GPS fluctuate. This node also outputs covariances for the linear velocities and yaw rate so that the state estimator can determine when the wheel odometry information is reliable. While the position and heading are published by this node, these values will drift over time because there is no correcting mechanism for these values.

# How the WheelOdometry node works

The node estimates the vehicle's steering angle based on the servo status using the following linear equation that was found using MATLAB, where STEERING_ALPHA is approximately -21 and STEERING_BETA is the offset when the servo value is 0 (STEERING_BETA should be 0 if vehicle's steering is calibrated):

```c++
steering_angle_ = STEERING_ALPHA * servo_val_ + STEERING_BETA;
```
The steering angle is important for later calculations. Servo values are negative when steering left. The steering angle will be positive when steering left to simplify calculations.

The following equations are used to calculate the vehicle's pose, X and Y velocities in a local reference frame, and yaw rate. Roll pitch, and Z position are assumed to be zero.

### Variables  
_R_: turn radius  
_V_: velocity  
_φ_: angular distance  
_α_: steering angle  
_ℓ_: wheelbase  
_x_: x position  
_y_: y position  
_θ_: heading  
_dt_: timestep  
_dx_: x displacement in local reference frame  
_dy_: y displacement in local reference frame  
_dθ_: change in heading  
_vx_: x velocity in local reference frame  
_vy_: y velocity in local reference frame  
_vθ_: yaw rate  

### Equations  
_R_ = _ℓ / sin(α)_ (when steering angle is not 0)  
_φ_ = _V * dt / R_  
_dx_ = _R * sin(φ)_    
_dy_ = _(R - R * cos(φ))_ (for left turn)  
_dy_ = _-(R - R * cos(φ))_ (for right turn)  
_dθ_ = _V / ℓ * sin(α) * dt_  
_x_ = _x + dx * cos(θ) - dy * sin(θ)_  
_y_ = _y + dx * sin(θ) + dy * cos(θ)_  
_θ_ = _θ + dθ_  
_vx_ = _dx / dt_  
_vy_ = _dy / dt_  
_vθ_ = _dθ / dt_

![Wheel Odometry](http://i67.tinypic.com/t7zc4i.jpg)

Because this node does not account for slip (e.g. the vehicle drifts), it does not accurately model the vehicle's motion when it makes aggressive maneuvers. The essential outputs are the X and Y velocities, and the yaw rate. However, this node does not provide an accurate Y velocity because it is unable to capture lateral motion, so we create error functions for the X velocity and yaw rate to be used in the covariance matrices.

### X velocity  
Error in X velocity occurs when the speeds of the front wheels differ from the speeds of the back wheels, so the function used to capture the error in X velocity is  
_error = |FL - BL| + |FR - BR|_  
where FL is the speed of the front left wheel, BL is the speed of the back left wheel, FR is the speed of the front right wheel, and BR is the speed of the back right wheel, all in meters per second.  

### Yaw rate  
This node determines when the vehicle is slipping by estimating what the velocity of the whole vehicle should be based on the front left wheel and steering angle, and again based on the front right wheel and steering angle. A larger difference between the two estimates signifies slippage of the vehicle. This process is shown below:  

![Wheel Odometry error](http://i64.tinypic.com/1z2f80m.png)  

We then find the variance of the difference between this node's output and the ground truth across different error values. The state estimator using and IMU and GPS was used as the ground truth. Functions were then fit to the variance plot and used in the covariance matrices. 

# How to use the WheelOdometry node

The WheelOdometry node can be found in the autorally_private_control package. The node can be launched using:  
```c++
roslaunch autorally_private_control wheelOdometry.launch
```
The WheelOdometry node has several launch parameters.   
* vehicle_wheelbase: the distance between the front and rear axles  
* vehicle_width: the distance between the center of the front (or rear) two wheels
* using_sim: The simulator vehicle's steering has a slightly different mechanism than the AutoRally platform. It has a max steering angle of 21 degrees in both directions and is centered at 0. 
* time_delay: There is a delay between commands to the vehicle and the vehicle's response. Delaying the output of the yaw rate by approximately 0.1 seconds significantly decreases the error between the estimated yaw rate and the ground truth.
* debug: When debug is true, the node subscribes to /pose_estimate. This can allow the node to get an initial pose, or test the odometry output using state estimator values.

The WheelOdometry output can be visualized in RVIZ when you add the /wheel_odometry topic.