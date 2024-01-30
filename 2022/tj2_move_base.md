This package was not used at worlds.

This package is used to house config files for [move_base](http://wiki.ros.org/move_base).
Its purpose, should it be used in competition, is to guide the robot to any arbitrary goal on the field.

tj2_waypoints and tj2_pursuit use move_base to drive the robot to waypoints on the map and any visible cargo.

This is the main launch file for guiding the robot to waypoints:

[tj2_move_base/launch/tj2_move_base.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_move_base/launch/tj2_move_base.launch)

It loads [global_planner](http://wiki.ros.org/global_planner?distro=noetic) as, well, the global planner and [teb_local_planner](http://wiki.ros.org/teb_local_planner) as the local planner.

That gets configured here:

[tj2_move_base/config/move_base_global_params.yaml#L2](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_move_base/config/move_base_global_params.yaml#L2)
```yaml
base_global_planner: "global_planner/GlobalPlanner" # alternatives: navfn/NavfnROS, global_planner/GlobalPlanner, carrot_planner/CarrotPlanner, navigation_experimental/goal_passer
# base_global_planner: "goal_passer/GoalPasser"
# base_local_planner: "dwa_local_planner/DWAPlannerROS"
# base_local_planner: "base_local_planner/TrajectoryPlannerROS"
base_local_planner: "teb_local_planner/TebLocalPlannerROS"
```

GlobalPlanner finds the most cost efficient path to goals. It avoids static and dynamic obstacles.
TebLocalPlannerROS is great driving tank and car-like robots.
It can work itself out of tricky situations since it can do parallel parking maneuvers.
However, it is more CPU intensive than [dwa_local_planner](http://wiki.ros.org/dwa_local_planner?distro=noetic).

tj2_pursuit uses a separate instance of move_base that loads carrot_planner as the global planner.
This is because it's possible to rapidly send new goals to it.

That launch file is here:

[tj2_move_base/launch/pursuit_planning.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_move_base/launch/pursuit_planning.launch)

We also experimented with [move_base_flex](http://wiki.ros.org/move_base_flex).
This lets you define your own state machine for move_base so you can have complex recovery behaviors.
I was hoping I could implement moving goals or waypoints with it but I didn't have much luck.

We decided to focus on ROS for turret tracking, so we didn't tune this subsystem enough.
The robot randomly would stop and start. 
This could be a bug in our roboRIO Java code or teb_local_planner's loop overrunning (too much CPU usage).
I suspect the local costmap size is set too large.

When we revisit autonomous driving with ROS, we will have to define the use case. 
As described in [this paper](https://docs.google.com/document/d/1uQ992ursn1nzvreEl5DJQcbwoV_wYsm6inpkA1r8KVY/edit#), move_base doesn't support moving goals, so it isn't viable for tracking moving objects.
move_base also doesn't have great support for waypoints.
We may have to find another tool.
