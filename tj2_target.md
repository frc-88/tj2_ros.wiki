This package is where the magic happens ✨️.
It's where compute our turret's target and implement our shoot-on-the-fly algorithm. The REV color sensor node also piggybacks on this package.

The `tj2_target` node has several features that can be turned on and off in a config file. These were in use at worlds:
- Shot correction based on the robot's velocity (shooting while moving)
- Stationary shot probability - Compute probability of the shot based on historical map data
- Moving shot probability - Compute probability of the shot based on robot acceleration
- Marauding - If an opponent's colored cargo is ingested, shoot it to a place that's inconvenient for the opponent

This node is where the loop is closed on laser localization and turret positioning.
Here's a diagram that shows the flow of information.

![alt text](tj2_ros%20targeting%20flow.png "Targeting flow diagram")

This is the main loop:

[tj2_target/src/tj2_target_node.py#L364](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/tj2_target_node.py#L364).

By the end of this method, all of the information shown in the diagram is processed and a target is pushed to NetworkTables.

# Finding the target

The first step getting the target position.
This is done with `get_target_waypoint`.
Static points on the map are published on the `/tj2/waypoints` topic. 
`tj2_target` stores publications on this topic to `self.waypoints` which is of type `dict`.
This object maps names (or strings) to `PoseStamped` objects.
See the [tj2_waypoints](https://github.com/frc-88/tj2_ros/wiki/tj2_waypoints) wiki for details.
We labeled a point on the map `center`. This happens to be the origin of the map.

We now have our desired target stored in the `target_pose_map` local variable.

# Finding the target relative to the robot

In order to find the target relative to the robot, we first need to find the robot.

We use ROS TF to do this.

`tj2_description` is publishing a transform from `turret_tilt_link` to `base_link` which is how far the turret is from the center of our robot (it's not perfectly center).

`tj2_networktables` is publishing a transform from `base_link` to `odom` as defined by our wheel odometry.

`amcl` is publishing the transform between `odom` to `map` which is a correction for our odometry drift.


On this line, we ask for the transformation from the `map` to `turret_tilt_link` frame and soon after transform the target waypoint into the `turret_tilt_link` frame

[tj2_target/src/tj2_target_node.py#L397](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/tj2_target_node.py#L397)

```Python
            map_to_target_tf = lookup_transform(self.tf_buffer, self.target_base_frame, self.map_frame)
            ...
            target_pose = tf2_geometry_msgs.do_transform_pose(target_pose_map, map_to_target_tf)
```

We're flipping our reference frame to be relative to the turret's center instead of the map's origin:

![alt text](tj2_ros%20transform%20diagram.png "Transform diagram")

Now it's a really simple trigonometry problem to get the shooter's goal distance and turret's goal angle.
That math is done here with the call to `.heading()` and `.distance()`:

[tj2_target/src/tj2_target_node.py#L430](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/tj2_target_node.py#L430)

```Python
            self.target_heading = target.heading() + self.target_cosmic_ray_compensation
            self.target_heading = Pose2d.normalize_theta(self.target_heading + math.pi)
            self.target_distance = target.distance() + self.target_dark_energy_compensation
            self.publish_target(self.target_distance, self.target_heading, shot_probability)
```

There's some weird things happening in this section. The first is `self.target_cosmic_ray_compensation`. 
In our practice area, we saw the turret was consistently off by 1..3 degrees when compared to the limelight no matter where we shot on the field. 
We were not able to track down the root cause so we added a gross constant offset.
It's not a perfect fix, but it made our shots more consistent.
We'll need to run more tests to see if this is still an issue. 
We never checked if setting it to zero on the real field makes our shooting better or worse.

`target` now contains the position the turret and shooter should aim for.

# Correcting the shot for robot velocity

In order to shoot while moving, we need to cancel out the robot's velocity.
If we shoot directly at the target while moving, the cargo will have velocity in the direction the robot is moving and miss.
Essentially, we need to "lead" the shot.

We need to compute how much we would miss by if we were to shoot without correction. 
We can find this by multiplying our robot's current velocity by the time it takes for the cargo to reach the target or "time-of-flight" (TOF).
There's two methods to do this. 
We could run a physics simulation using kinematics equations and find the parabola that reaches the target.
The other method is measure the TOF at every feasible distance to the target.
We opted for the second method.
After we took the data, we did a linear regression through the data and got a function that correlates current distance to TOF.

![alt text](tj2_ros%20tof%20fit.png "TOF fit")

Our shooter has an up and down position for "close" and "far" shots. 
We collected data for these two settings.

This method applies the correction:

[tj2_target/src/tj2_target_node.py#L447](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/tj2_target_node.py#L447)

```Python
    def compensate_for_robot_velocity(self, target: Pose2d, iterations=4):
        if not self.enable_shot_correction:
            return target
        initial_target = Pose2d.from_state(target)
        target = Pose2d.from_state(target)
        for _ in range(iterations):
            if self.hood_state:
                tof = tof_fit_fn(target.distance(), self.tof_up_a_const, self.tof_up_b_const)
            else:
                tof = tof_fit_fn(target.distance(), self.tof_down_a_const, self.tof_down_b_const)
            if tof > 0.0:
                target.x = initial_target.x - self.robot_velocity.x * tof
        return target
```

Since our robot is a tank drive and can't instantaneously translate, we only need to subtract from the X component of our target.
If this were holonomic drive system like a swerve drive, we would need to subtract our Y velocity from the Y component as well.

`tof_fit_fn` is just a linear function (mx + b = y) and we swap the constants based on whether the hood is up or down.
We run this same calculation 4 times. 
This is because if you calculate the TOF for the static shot and compensate it, you're now shooting to a different distance so that TOF is no longer valid.
In order to get the true TOF, you need to iteratively run this function until you converge on the final compensated distance and TOF.
We run it 4 times to keep the loop times low.

# Computing stationary shot probability

We wanted to have the robot decide when it should shoot.
This will take some load off the drive team as they only need to focus on collecting cargo.
To do this, we assign a probability to the shot. 
The roboRIO defines a threshold. If ROS says the probability is above that threshold and there's loaded cargo, then it will shoot.

To assign probabilities to our shots we did at least 10 shots and various distances from the target and measured our success rate.
We recorded these probabilities and generated two maps:

Hood down map:

![alt text](hood-down-map.png "Hood down map")

Hood up map:

![alt text](hood-up-map.png "Hood up map")

Lighter colors mean a higher shot percentage. 
White is 100%, black is 0%.
The map was set to 50% transparency for visualization.
The dark circle the center of both maps is 0%.

To find the robot's current stationary probability, we pull our robot's current position from amcl via ROS TF and find the corresponding pixel color in the map.

That's done in this method

[tj2_target/src/tj2_target_node.py#L461](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/tj2_target_node.py#L461)


```Python
    def get_stationary_shot_probability(self, pose2d: Pose2d):
        # see OccupancyGrid message docs
        # cost is -1 for unknown. Otherwise, 0..100
        # I remap this to 1.0..0.0 for probability (0 == 100% probability, 100 == 0% probability)
        if self.hood_state:
            ogm = self.ogm_up
        else:
            ogm = self.ogm_down
        if ogm is None:
            return 1.0

        try:
            cost = ogm.get_cost_from_world_x_y(pose2d.x, pose2d.y)
        except BaseException as e:
            rospy.logerr_throttle(1.0, "Failed to get probability: %s" % str(e))
            return 0.0
        if cost < 0.0:
            return 0.0
        else:
            return 1.0 - (cost / 100.0)
```

`ogm` represents the hood up or down map. 
We input the robot's position and get back a probability at that pixel.

One thing to note is we should calculate the probability from the robot's compensated position, not the robot's current position.
Something for a future version.

# Computing moving shot probability

If the robot is accelerating, our shot compensation calculations break down. 
This is because there is significant delay between when amcl produces a position estimate and when the turret receives a command.
In the flow diagram from earlier, every step introduces lag. Most of it comes from network communications.
We record anywhere between 50 and 150 milliseconds of delay round-trip between the roboRIO and the Jetson.
This means our TOF calculations are no longer accurate if the robot's velocity is changing.

To prevent the robot making bad shots due to this delay, we reduce our probability of the shot if the target is changing a lot. 
To do this, I calculate the standard deviation of the past few target positions.
I input this standard deviation into a gaussian probability distribution and use the resulting value as the moving shot probability.

It's arbitrary, but gives a smooth function to transition between accelerating and stationary targets.
When the driver moves at a constant velocity, the probability nearly matches the stationary probability.

To get the final probability, we simply multiply the moving and stationary probabilities together. Also arbitrary but produces the desired effect.

[tj2_target/src/tj2_target_node.py#L482](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/tj2_target_node.py#L482)


```Python
    def get_moving_shot_probability(self, target: Pose2d):
        # returns probability of the shot based on how much the target has changed in the past (cargo_egress_timeout) seconds
        # also returns the covariance of the X and Y components for display
        self.prev_targets[self.prev_target_index, 0] = target.x
        self.prev_targets[self.prev_target_index, 1] = target.y
        self.prev_target_index = (self.prev_target_index + 1) % self.prev_target_len
        axis_std_dev = np.std(self.prev_targets, axis=0)
        x_std_dev = axis_std_dev[0]
        y_std_dev = axis_std_dev[1]
        x_prob = self.moving_probability_fn(x_std_dev)
        y_prob = self.moving_probability_fn(y_std_dev)

        return x_prob * y_prob, x_std_dev * x_std_dev, y_std_dev * y_std_dev
```

# Marauding

Our vision was to pick up cargo without being picky about shooting location or cargo color. 
The driver would just focus on driving and the robot would decide when and where to shoot.
Part of this is being able to pick up opponent cargo and **not** shoot it at the goal.
We call this cargo marauding.

## REV Robotics Color Sensor
First, we need to sense what color cargo we're holding.
Normally, we'd hook up the [REV robotics color sensor](https://www.revrobotics.com/rev-31-1557/) to the roboRIO and transmit the data over NetworkTables.
Unfortunately, there's a bug with the roboRIO that causes the whole system lock up if you use I2C sensors. Bummer.
Luckily, the Jetson has the ability to read I2C sensors without locking up.

This file contains a node that reads this sensor:

[tj2_target/src/color_sensor.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/color_sensor.py)

We match the color sensor's reading by "distance". 
Similar how you can compute the distance between two points on an XY plane, you can compare how close two colors are by computing the distance of their RGB channels.
If the distance between our ideal colors and the sensor measurement is within a certain threshold, we say the robot is holding a red or blue cargo.

Another thing to note is the Jetson Xavier NX's I2C pins on the J12 header map to bus 8.
Raspberry pi example use bus 0. That was a source of confusion for a bit.

## Selecting a target

Now we can switch targets based on what color cargo the robot is holding.
All this code is really saying is use the nearest marauding waypoint if the cargo color doesn't match the team color.
We stationed the marauding waypoints in our hanger so the opponent would have a tough time getting to it.
We also account for delays associated with shooting the cargo. 
The last valid measurement is used for some number of seconds if none is received.

[tj2_target/src/tj2_target_node.py#L512](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_target/src/tj2_target_node.py#L512)

```Python
    def get_target_waypoint(self, robot_pose):
        if rospy.Time.now() - self.color_timestamp > self.color_message_timeout:
            rospy.logwarn_throttle(1.0, "No color sensor message received for at least %s s" % (self.color_message_timeout.to_sec()))
            return None
        if rospy.Time.now() - self.team_timestamp > self.color_message_timeout:
            rospy.logwarn_throttle(1.0, "No team color message received for at least %s s" % (self.color_message_timeout.to_sec()))
            return None
        
        if len(self.loaded_object_color) == 0:
            # If the color sensor doesn't currently see a matching object,
            if rospy.Time.now() - self.cargo_egress_timer > self.cargo_egress_timeout:
                # If the egress timer has expired, assume we want to shoot at the goal
                return None
            # otherwise, use the last detected object name
        else:
            # else use the currently detected object name
            self.cargo_egress_timer = rospy.Time.now()
            self.buffered_object_color = self.loaded_object_color

        if self.team_color == self.buffered_object_color:
            return None
        else:
            team_prefix = self.marauding_target_prefix.replace("<team>", self.team_color)
            closest_dist = None
            closest_point = None
            for name, waypoint in self.waypoints_pose2d.items():
                if name.startswith(team_prefix):
                    distance = waypoint.distance(robot_pose)
                    if closest_dist is None or distance < closest_dist:
                        closest_point = waypoint
                        closest_dist = distance
            if closest_point is None:
                return None
            else:
                closest_pose = PoseStamped()
                closest_pose.header.frame_id = self.map_frame
                closest_pose.pose = closest_point.to_ros_pose()
                return closest_pose
```

We couldn't really use this at worlds because we had an issue where the second piece of cargo shot wouldn't register with the sensor. 
It doesn't spend enough time in front of the sensor to register a color so it just shoots at the last target selected.
So we have to make sure our second ingested cargo is the same color as the first which is too much to think about in the competition setting.
A potential solution is two color sensors so we know what color cargo is queued up after the first one.

# Putting it all together

This is what it looks like in action.

![alt text](tj2-target-demo-2022-05-13_20.16.39.gif "Targeting demo")

Note the hood up and down stationary probability maps overlaid on each other. 
When the robot is still, the probability at that pixel is used.
When it's accelerating, the target probability decreases to zero in some cases like when the robot is doing sharp turns.
Also note the location of the target represented by the red arrow orbiting the center of the map.
It moves in a direction opposite to the robot's linear velocity.

# Future fixes and next steps

We didn't shoot on the fly as much as we wanted to this season.
We mostly did it when we were confident we had some breathing room to lose some points.

Some issues we need to address if we want this to competitively viable are:
- Shooting while accelerating. the delays in our system add up and a few milliseconds can make the difference
- Why is ROS off by 1..3 degrees when compared to the Limelight?
- What is our actual probability while we're shooting and how should we adjust our stationary probability?
- Improve the response time of cargo marauding so we don't accidently score opponent cargo

# Recording new a TOF table

For new robots, this is the procedure for generating a new distance to time-of-flight function.

Unless otherwise specified, all commands are to be run on the Jetson.

## Initial setup

Log into the Jetson via SSH.

Start a fresh data file. It's all recorded in git, so if you delete it, that's ok.

Start a new file by running:
`mv ~/tj2_ros/tj2_target/config/recorded_data.csv ~/tj2_ros/tj2_target/config/recorded_data.csv.bak`

A new file will be created if a new value is recorded or the program is restarted.

Restart the program to create new file:

`sudo systemctl restart roslaunch.service`

Wait for the program to come back. Ensure tj2_target is running by executing:

`rosnode info /tj2/tj2_target`

The output should look something like this:

```
Node [/tj2/tj2_target]
Publications: 
 * [...some stuff goes here...]

Subscriptions: 
 * [...some stuff goes here...]

Services: 
 * [...some stuff goes here...]

contacting node http://xx:xxxxxx/ ...
Pid: xxxxxx
Connections:
 * topic: /rosout
    * to: /rosout
    * direction: outbound (xxxxxx - xxx.xxx.xxx.xxx:xxxxx) [8]
    * transport: TCPROS

```

Ensure the robot is localized. Open rviz and use the 2D Pose Estimate tool.

Check that the published distance and angle look right. 
Open shuffleboard and set the host to 10.0.88.44:5800.
Look for the entries `target/distance_in` (distance in inches) and `target/heading_deg` (angle in degrees).
Observe that they move correctly relative to the center waypoint.

## Start recording

Line the robot up to the closest point we shoot from.
If the limelight or ROS targeting are in use, no further adjustment is required.
Otherwise, manually angle the robot (with the turret fixed at zero degrees) and adjust the 
flywheel speed until the shots make it in.

To record flywheel speeds run this command:

`rosservice call /tj2/record_flywheel "{value: 1000}"`

Replace `1000` with the flywheel RPM used. This part is optional as it's not used to generate
the TOF table.

Shoot some shots. Record each shot with a slow motion video camera.
Time-of-flight is defined from when the robot receives the command to shoot to when the ball
crosses the ring of the goal.
In the video use the time between when the ball first starts moving inside the robot
to when it crosses into the goal.

Record this value by running:

`rosservice call /tj2/record_tof "{value: 1.0}"`

`value` is in seconds.

Ensure your values are being recorded by running:

`tail ~/tj2_ros/tj2_target/config/recorded_data.csv`

If at least 10 shots were made at one location, record the number of shots that made it in:

`rosservice call /tj2/record_probability "{value: 1.0}"`

`value` is a probability out of 1.

Drive the robot to the next location and repeat the recording process.

## Prepping the data

Run this to generate a TOF table. It will be under `~/tj2_ros/tj2_target/config/time_of_flight.csv

`rosservice call /tj2/convert_to_tof_file`

## Save the data locally

Download the files we made to your local workstation.

Run this command on your local machine:

`scp -i ~/.ssh/tj2_porygon -P 5810 -R tj2@10.0.88.44:/home/tj2/tj2_ros/tj2_target/config/ ~/tj2_ros/tj2_target/config/`

## Generate TOF constants

Run the following:

```
cd ~/tj2_ros/playground/target_utils
python3 tof_plotter.py
```

The output should look something like this:

```
Loading tof table from ~/tj2_ros/tj2_target/config/time_of_flight.csv
---------
TOF fit constants:
tof_a_const = 0.13722855
tof_b_const = 0.68763185
---------
```

If you downloaded this file onto your local machine and have tj2_ros setup,
you can run this:

```
cd ~/tj2_ros/playground/target_utils
python3 tof_plotter.py show
```

This will display the fitted plot.

Copy the values for `tof_a_const` and `tof_b_const` into 
`~/tj2_ros/playground/target_utils/target_config.yaml`.
Make this change locally on your development workstation and upload the file using the upload script.

Restart roslaunch.service to apply these changes.
