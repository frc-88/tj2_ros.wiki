This package subscribes to object locations published by [tj2_yolo](https://github.com/frc-88/tj2_ros/wiki/tj2_yolo) and publishes velocity commands that drive the robot to the object.

There are two nodes in the package
- `tj2_pursuit_node` - uses move_base to guide the robot. This was not run at worlds.
- `tj2_simple_pursuit_node` - uses a simple PID. This was running at worlds.

As discussed in [this paper](https://docs.google.com/document/d/1uQ992ursn1nzvreEl5DJQcbwoV_wYsm6inpkA1r8KVY/edit#), the RealSense camera has a limited field of view. 
This node prioritizes keeping the robot pointing at the object as it drives towards it. 
If the object is out of sight for too long, we have no way of tracking reliably.

The pursuit sequence of events happens here:

[tj2_pursuit/src/tj2_simple_pursuit_node.py#319](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_pursuit/src/tj2_simple_pursuit_node.py#319)

# How to chase down disappearing objects

When we receive object positions, they're in robot centric coordinates. In other words, they're in the `base_link` frame.
We convert them to the `odom` frame here:

[tj2_pursuit/src/tj2_simple_pursuit_node.py#235](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_pursuit/src/tj2_simple_pursuit_node.py#235)
```Python
            odom_state = self.get_odom_state()
            if odom_state is not None:
                target_state = tracking_state_base.relative_to(odom_state)
                target_state.stamp = detections_msg.header.stamp.to_sec()
```

This transform needs to be reversed so we can find out how far the robot has to drive.

```Python
        odom_state = self.get_odom_state()
        if odom_state is None:
            return False
        track_robot_relative = self.tracking_state.relative_to_reverse(odom_state)
        distance = self.distance_filter.update(
            track_robot_relative.distance(states="xy")
        )
```

What we found is if the object went out of sight, the robot would keep driving and not stop. 
This is because the object positions are robot centric.
Say we see an object 3 meters away and it disappears. 
If we keep chasing that object, we'll keep thinking the object is 3 meters away even if it's actually getting closer and we can't see it.
We need to tell the robot where it saw the object last in a global frame.
So even if we don't get a new measurement, our distance from the goal will update correctly.

I discussed how this could be done using ROS TF in the [tj2_yolo](https://github.com/frc-88/tj2_ros/wiki/tj2_yolo) wiki page. 
Here, I've opted to use a custom solution out of convenience. 
ROS TF takes PoseStamped objects. I'm using the FilterState object to represent object positions (defined in [tj2_tools/tj2_tools/particle_filter/state.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_tools/tj2_tools/particle_filter/state.py)) because it has some convenient methods for calculating distance and heading that PoseStamped does not. 
I could convert back and forth between PoseStamped and FilterState but that get annoying and confusing. 
You can actually see the remnants of when I was doing that on line 238.

I used the odom frame as the global reference and not the map frame.
This is because in short runs of picking up objects, our odometry doesn't drift a significant amount and we get way more frequent updates.

So, now object positions are represented in the "global" odom frame. 
When the object dips below the camera's view, the distance to the goal updates correctly. 
Looking at this piece of code again,

```Python
        odom_state = self.get_odom_state()
        if odom_state is None:
            return False
        track_robot_relative = self.tracking_state.relative_to_reverse(odom_state)
        distance = self.distance_filter.update(
            track_robot_relative.distance(states="xy")
        )
```

`odom_state` changes as the robot drives towards the object. 
`self.tracking_state` is in the odom frame. 
If no object measurements are received, this will stay frozen.
So `distance` will decrease at the robot drive towards the object because `odom_state` is updating while `self.tracking_state` is still.

# Simple PIDs

The rest of the code in the `pursue_object` method is computing the PID controller outputs and publishing the velocity message.

Here, we compute the angle between the robot and the object using the `.heading()` method.

[tj2_pursuit/src/tj2_simple_pursuit_node.py#343](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_pursuit/src/tj2_simple_pursuit_node.py#343)

```Python
        error = track_robot_relative.heading()
        # angular_velocity = self.rotate_kP * error
        angular_velocity = self.angular_pid.update(0.0, -error, dt)
        if abs(angular_velocity) > self.max_angular_vel:
            angular_velocity = math.copysign(self.max_angular_vel, angular_velocity)
```

We want our angle or error to zero. 
`angular_pid`'s parameters are reference, measurement, and time since the last update.
Internally, `angular_pid` computes error as `reference - measurement`. 
If we supply 0 for the reference and error as the measurement, `angular_pid` will add a negative sign and spin the robot in the wrong direction.
I could have set reference to be error and measurement to be 0, but that just felt wrong. 
So I added a negative sign to error to have the robot spin in the correct direction.

I've also capped the angular velocity to `self.max_angular_vel`. 
Using the `math.copysign`, I can check if the angular velocity is too large or small in the positive and negative directions with a single if statement.

There's a similar story going on for the linear PID:

[tj2_pursuit/src/tj2_simple_pursuit_node.py#363](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_pursuit/src/tj2_simple_pursuit_node.py#363)
```Python
            linear_command = self.linear_pid.update(0.0, -target_dist, dt)
            self.limited_linear_command += math.copysign(self.max_linear_accel * dt, linear_command - self.limited_linear_command)
            self.limited_linear_command = min(self.max_linear_vel, max(-self.max_linear_vel, self.limited_linear_command))
            twist.linear.x = self.limited_linear_command
```

Some extra functionality is software acceleration. 
I found the robot launched way too violently when it saw an object far away. 
So I've artificially ramped the linear velocity command by adding or subtracting `self.max_linear_accel * dt` every loop.
If the velocity exceeds the limits defined by `self.max_linear_vel`, I cap the velocity.

# Action Server

I needed a mechanism for telling this node that I ready for it to start sending velocity commands.
In this scenario, the roboRIO signals that it's done with the two ball auto static routine and it's ready to start tracking down cargo.
This is where ROS' action server library comes in.

For those familiar with [Command-Based Programming from WPI](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html), actions in ROS serve a similar function.
You send an action goal to a server, the server will process the request and give feedback on its progress, then return a result.

The action server is initialized here:

[tj2_pursuit/src/tj2_simple_pursuit_node.py#139](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_pursuit/src/tj2_simple_pursuit_node.py#139)
```Python
        self.pursue_object_server = actionlib.SimpleActionServer("pursue_object", PursueObjectAction, self.pursue_object_callback, auto_start=False)
        self.pursue_object_server.start()

```

So when another node calls the `pursue_object` action, this action server is activated.
When this action is called, the `pursue_object` method (which we reviewed in the sections above) is called in a loop. 
If a timer expires or it thinks the robot reached the object, the action will end.

This action is called from [tj2_waypoints](https://github.com/frc-88/tj2_ros/wiki/tj2_waypoints), the main state machine.

# tj2_pursuit

This node fills essentially the exact same role except uses move_base as the controller to get the robot to the object.
We didn't have much luck with this method because of the poor camera FOV. 
move_base doesn't prioritize keeping the robot centered with the goal and would often lose sight of the object and stop tracking it.
These issues are discussed in detail in [this paper](https://docs.google.com/document/d/1uQ992ursn1nzvreEl5DJQcbwoV_wYsm6inpkA1r8KVY/edit#). 
We may revisit this node in the future.
