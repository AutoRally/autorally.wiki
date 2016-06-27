The waypoint follower is a controller used to steer the AutoRally platform between successive waypoints defined in the global coordinate frame used by the state estimator.  As such, the [state estimator](State-Estimator) must be started before the waypoint follower.

*** Recording Waypoints
By running `recordWpts.launch` a set of coordinates (in the x-y plane) is recorded.  The parameter `WaypointDistance` controls the distance that must be traveled before a new waypoint is recorded.  Once you have recorded all points, press ctrl-c to stop the node and stop recording of waypoints.  

Because the waypoint follower will automatically switch back to the first waypoint after the last is reached, it is recommended to place the first waypoint at the end of a straight and the final waypoint at the beginning of the same straight.  If the car is going straight after the first waypoint, and in the same direction when the last waypoint is recorded, the waypoint follower will operate more reliably.  

*** Following Waypoints
After recording a set of waypoints, run the node `gpsWaypoint.launch`.  This node will follow waypoints, in order, in this file.  Parameters `WaypointRadius` and `HeadingP` can be tuned to reaction speed of the steering and how close you must get to a waypoint before steering toward the next.  Once all waypoints in the file have been reached, the waypoint follower will automatically begin again at the first waypoint.

**UNDER CONSTRUCTION**