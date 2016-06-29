[note]: note_icon.png "Note"

The `waypointFollower` controller steers the AutoRally platform between successive waypoints that are defined in the global coordinate frame used by the state estimator.

### Following Waypoints
We provide an example [waypoints file](https://github.com/AutoRally/autorally/blob/devel/autorally_control/launch/waypoints) recorded in the simulation track. The `waypointFollower` loads the provided `waypoints` file by default, but can be changed in the launch file.

Launch the `waypointFollower` to steer the AutoRally platform around a track with the following procedure:
* Run some method to control the platform (gamepad in simulation or transmitter in the real world)
* Run the [`stateEstimator`](State-Estimator) and ensure it has converged
* Drive the AutoRally platform to the start of the waypoints. For the provided `waypoints` from simulation this is the spawn location of the platform.
* Launch the waypoint follower

        roslaunch autorally_control waypointFollower.launch

![alt text][note] The `waypointFollower` does not control the throttle. You can control the throttle manually, run the provided [Constant Speed controller](Constant-Speed), or [use your own controller](Controlling-the-AutoRally-Platform).

#### Some waypoint details

The waypoint follower reads in the waypoints file as an ordered list. Once all waypoints in the file have been reached, the waypoint follower will automatically begin again at the first waypoint.

Launch parameters `WaypointRadius` and `HeadingP` can be tuned to change the reaction speed of the steering and how close you must get to a waypoint before switching to the next waypoint.

### Recording Waypoints
Record your own set of waypoints with the following process:

![alt text][note] The waypoint follower automatically switches back to the first waypoint after the last is reached, it is recommended to place the first waypoint at the end of a straight and the final waypoint at the beginning of the same straight.  If the car is going straight after the first waypoint, and in the same direction when the last waypoint is recorded, the waypoint follower will operate more reliably.  
* Run some method to control the platform (gamepad in simulation or transmitter in the real world)
* Run the `stateEstimator` and ensure it has converged
* Record waypoints as you drive with the command:

        roslaunch autorally_control recordWpts.launch

to record a set of coordinates (in the x-y plane). The parameter `WaypointDistance` controls the distance that must be traveled before a new waypoint is recorded.

* Stop the `recordWpts` node once you have recorded your desired trajectory to stop waypoint recording.
