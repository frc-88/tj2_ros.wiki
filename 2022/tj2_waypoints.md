This package handles two major functions:

- Host a list of static waypoints corresponding to the currently loaded map
- Accepts a list of waypoints and/or object names and run a mission plan to visit each destination

# The waypoint manager

The waypoint manager does the following:

- Takes a `map_name` parameter and finds the corresponding waypoint file
- If none exists, make an empty file
- Create/delete waypoints via ROS service calls
- Create new a waypoint where the robot is currently located
- Publish messages that allow waypoints to be displayed in rviz
- Provide an easy conversion between the internal (x, y, theta) format and ROS pose message objects like PoseStamped

Code from this point downward are methods involved with handling and hosting waypoints:

[tj2_waypoints/src/tj2_waypoints_node.py#L342](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_waypoints/src/tj2_waypoints_node.py#L342)

All waypoints are published to `/tj2/waypoints` at a rate of 3 Hz.
Visualization markers for rviz are published to `/tj2/waypoint_markers` at the same rate.

# The mission state machine

The main purpose of the state machine is to provide an interface for the roboRIO to control ROS.
The roboRIO will send the waypoints or objects it wants ROS to go to and the state machine will tell the roboRIO when it's done.

Here's a flow diagram showing how waypoint plans propegate:

![alt text](2022/tj2_ros%20state%20machine%20workflow.png "State machine workflow")

## The roboRIO kicks off a waypoints plan

Build a waypoint plan starts here:

[2022-Robot/src/main/java/frc/robot/RobotContainer.java#L304](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/RobotContainer.java#L304)

```Java
          new DriveToCargo(m_nav, m_ros_interface, m_drive, m_shooter, m_sensors, 5).withInterrupt(m_chamber::hasCargo),
```

This command wraps calls to `CoprocessorTable::sendGoal`, `CoprocessorTable::executeGoal` and `CoprocessorTable::getGoalStatus`.
This particular instance is sending a [WaypointPlan](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/util/roswaypoints/WaypointsPlan.java) of length 5 all containing the waypoint name `cargo_<team>`. The postfix `<team>` gets replaced with the team color just before being transmitted over NetworkTables.

This means the state machine will search for 5 \<team color> cargo before signalling that it's done or the roboRIO signals to cancel.

Waypoints have several options for customizing behavior:
[2022-Robot/src/main/java/frc/robot/util/roswaypoints/Waypoint.java](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/util/roswaypoints/Waypoint.java)
| Flag | Description
|---|---
is_continuous | merge the path to this waypoint with one that comes next. I'll explain this later
ignore_orientation | whether to rotate the robot to face the orientation of the waypoint after reaching it
intermediate_tolerance | the distance to consider the robot as "arrived"
ignore_obstacles | whether to disable the obstacle map for this waypoint
ignore_walls | whether to ignore static walls for this waypoint
interruptableBy | if another waypoint or object of this name appears at a closer distance, go to this one instance (this doesn't work)
timeout | how long to wait before giving up on this object or waypoint and moving on to the next one

It's also possible to provide specific coordinates as destinations not just waypoint or object names.

After the `DriveToCargo` command starts and the waypoints plan is sent, the roboRIO waits for a done signal.
In the meantime, it runs any velocity commands it receives from ROS.

## tj2_networktables receives the plan and forwards it

As tj2_networktables does, it converts data received on NetworkTables into a format ROS likes.
After receiving the execute plan command in this callback and checking that no waypoints are missing:

```C++
void TJ2NetworkTables::exec_waypoint_plan_callback(const nt::EntryNotification& event)
```

[tj2_networktables/src/tj2_networktables.cpp#L600](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/src/tj2_networktables.cpp#L600)

it calls the `tj2_waypoints/follow_path` action:

```C++
_waypoints_action_client->sendGoal(goal);
```

[tj2_networktables/src/tj2_networktables.cpp#L860](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/src/tj2_networktables.cpp#L860)

# tj2_waypoints parses the waypoints plan

This call to the `tj2_waypoints/follow_path` is received on this callback:

```Python
    def follow_path_callback(self, goal):
```

[tj2_waypoints/src/tj2_waypoints_node.py#L194](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_waypoints/src/tj2_waypoints_node.py#L194)

The plan gets parsed in `get_waypoint_plan`.
This method combines waypoints that have been marked as `is_continuous`.

The state machine is started here:

```Python
        self.state_machine.execute(waypoint_plan, self)
```

[tj2_waypoints/src/tj2_waypoints_node.py#L203](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_waypoints/src/tj2_waypoints_node.py#L203)

# The state machine runs the mission

I'm using [smach](http://wiki.ros.org/smach) to execute on this waypoints plan.
[This tutorial](http://wiki.ros.org/smach/Tutorials/Simple%20State%20Machine) gives a quick overview of how smach works.

Each segment in the waypoint plan is executed.
If it's a valid waypoint name or a coordinate, the `GoToWaypointState` is run ([tj2_waypoints/src/states/go_to_waypoint.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_waypoints/src/states/go_to_waypoint.py)).

If it's a valid object name, the `PursueObjectState` is run ([tj2_waypoints/src/states/pursue_object.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_waypoints/src/states/pursue_object.py)).
This state calls the `tj2_simple_pursuit_node` action.
Check out the [tj2_simple_pursuit wiki](https://github.com/frc-88/tj2_ros/wiki/tj2_simple_pursuit) to see how that works.

When there are no waypoints left, `NextWaypointState` will see that there are no waypoints left and signal to finish.
The `tj2_waypoints/follow_path` will return a success signal to `tj2_networktables` which push the signal on NetworkTables.
The `DriveToCargo` will get the message that the plan finished and exit.

# What's the deal with is_continuous?

This is a feature that attempts to deal with an issue with move_base that makes it not ideal to use in FRC.
When sending a goal to move_base, the global planner will find the best way to get there.
If you want to introduce a detour, you need to send goals in series and wait for each to finish.
There are many situations in FRC where you want to do a detour with no stops.
For example, to pick an object on the way to the shooting area.

I've forked move_base and added the ability to mash multiple goals together to get this effect.
This fork lives here: https://github.com/frc-88/navigation

Now instead of just accepting `PoseStamped` messages for a goal, it can receive `PoseArray` as goals.
Now when the global planner draws a path, it's a continuous path through all the poses defined in the `PoseArray` message.

Awesome, so why aren't all waypoints continuous for each plan?
Mashing global plans together creates another issue.
The local planner's job is to get the robot onto the closest point on the global plan, among other things.

![alt text](2022/tj2_ros%20move_base%20PoseArray%20problem.png "PoseArray problem")

From testing, if you create a plan that loops back on itself, the local planner will shortcut the global path and drive to the nearest plan point.

By adding the `is_continuous` flag, you can break up the plan and prevent these shortcuts from happening.

# Future work

I really badly want to start from scratch on this package.

For one, the state machine should probably be a separate node, but I decided to keep them merged because I used a decent number of the same methods used in managing the waypoints.
I would need to reimplement these methods in a new node and that's a nonzero amount of work.

The interaction of the roboRIO and Jetson over NetworkTables is kind of janky.
It's not 100% guaranteed the done signal will come back and might cause the roboRIO to stall out, wasting precise autonomous mode seconds.
I'd like to re-evaluate the entire interface between the Jetson and roboRIO.
Who's running the show? How much functionality should be kept on the roboRIO vs. the Jetson?
If functionality is split between the two devices, how can we create an interface that leads to the fewest number of errors and mistakes?

I'd like to field the community for this one. It will largely depend on what each team wants to do.
