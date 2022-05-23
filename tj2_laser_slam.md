This package manages amcl, gmapping, and the various maps we test on.

In addition to housing our amcl settings, it can also dynamically switch to mapping mode upon request.

This is the main launch file for the package:

[tj2_laser_slam/launch/tj2_laser_slam.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_laser_slam/launch/tj2_laser_slam.launch)

It's called from the tj2_bringup package via this line:

[tj2_bringup/launch/2022_robot_bringup.launch#L33](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bringup/launch/2022_robot_bringup.launch#L33)

```xml
    <arg name="map_name" default="$(env ROS_MAP_NAME)"/>
    <include file="$(find tj2_laser_slam)/launch/tj2_laser_slam.launch">
        <arg name="mode" value="localize"/>
        <!-- <arg name="mode" value="idle"/> -->
        <arg name="map_name" value="$(arg map_name)"/>
    </include>
```

The launch mode is `localize` meaning amcl will be launched.
Note how the `map_name` is pulled from an environment variable.
This is used in a few different places:
- tj2_laser_slam - the main map amcl uses to localize
- tj2_waypoints - the static waypoints associated with the main map
- tj2_target - hood up and down probability maps

This environment variable is defined in [scripts/startup.sh#L2](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/scripts/startup.sh#L2)

I wrote this node primarily because I wanted a way to save the map after gmapping exits.
The way you normally make a map is,
- Launch gmapping
- Drive around the area and let gmapping do its thing, or launch a bag file
- Run map_saver to generate map `.pgm` and `.yaml` files
- Exit gmapping

Very often, I'll forget to run map_saver before exiting gmapping and lose the map, meaning I have to run around the room again. This node will listen for the exit event (user presses control-C), run map_saver, then tell gmapping to exit.

It can also switch between localization and mapping modes using ROS services. 
When you're done making your map, you can switch to localize mode right away. 
No need to relaunch the whole robot.

In a competition setting, these features are not needed. 
I could launch amcl and map_server directly.
However, I've never encountered issues with launching amcl with this method, so I saw no point in switching back.

# amcl config

The main point of this package though is to store amcl settings in a convenient location.
The setting file can be found here:

[tj2_laser_slam/config/amcl.yaml](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_laser_slam/config/amcl.yaml)

It has every parameter amcl accepts along with comments.

## Key learnings for tuning amcl

This file is really what makes this whole project work.
Figuring out the right settings for this competition was key to the success of the project.
[I highly recommend this book on various filter types.](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python) [Here's the section on particle filters](https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python/blob/master/12-Particle-Filters.ipynb).
It has a lot of interactive examples which is the way I prefer to learn.
[I implemented my own (inferior) particle filter here.](https://github.com/frc-88/tj2_ros/blob/diffyjr/tj2_tools/tj2_tools/particle_filter/particle_filter.py)
It helped build my intuition for what a healthy particle filter looks like.

Here's the key things we learned:
- Only allocate the particles you need.
    - If you have too many particles, fast motions of the robot will slow the loops times of amcl down and lead to outdated localization estimates
    - If you have too few particles, your estimate of localization will have large error bars
- Set `update_min_d` and `update_min_a` for fast moving robots. These values control how frequently (in terms of distance) to update the particles given odometry movements. I found lower values lead to smoother particles motions
- `resample_interval` affects how often particles get deleted. 
    - You want particles to stick around long enough for odometry to have a significant weigh in on position.
    - Our robot has pretty good odometry. So extending out the resample interval allowed odometry to have more of an influence in the short run
    - If it's too large, some particles stick around too long and pull the estimate in bad directions
- `transform_tolerance` is the oldest message amcl will accept
    - I think we had to set this high because of the laser combiner. We definitely didn't see 0.25 second delays in localization estimates, but setting this higher was the only way to get amcl to stop complaining.
- Set `recovery_alpha_slow` and `recovery_alpha_fast` to 0.0
    - These values control when amcl sprinkles random poses around the map
    - This feature is for scenarios where you don't provide an initial pose estimate. So AMCL will attempt to guess where your robot is.
    - This is not what you want for FRC because we always provide an initial estimate and in no scenario does the robot teleport to the other side of the field (yet)
- `laser_max_beams` the max value is 180 for some reason. We've got 360 samples on our laser. Not sure why we're not using them all.
- These values are a mystery to me:
    - laser_z_hit - Keep this at 0.95. Lower values means amcl trusts the laser less and won't converge as fast. If it's too high amcl crashes
    - laser_z_short - I don't know what short, max, and rand do. Turning these down seemed to improve how fast amcl converged on the correct position after significant odometry drift.
    - laser_z_max
    - laser_z_rand
    - laser_sigma_hit - This is most likely how much to weigh the laser if it's close but not a spot on measurement
    - laser_lambda_short - no idea
- `odom_model_type` use `diff-corrected` or `omni-corrected` if you're making a new robot. They had a bug with the `diff` and `omni` models.
- `odom_alpha1..5` influence how much the particles spread out when certain odometry motions come in.
    - You always want at least a handful of particles very close to the robot's true position. If you don't, amcl will never check that position and won't converge on the true position.
    - If you're too spread out, amcl may converge on the wrong solution or increase the error bars on your estimate too much
    - The particles don't need to spread out so much during linear motion because our odometry is good in that direction. In addition, the lasers don't "smear" when drive straight.
    - While we're rotating, we're relying on the IMU which is less precise. The lasers also tend to smear when we do fast rotations.
    - Smearing is when the start of the laser scan is in a significantly different place than the end of the scan. This is similar to a rolling shutter effect.
    - I can't trust the lasers as much while we're turning, so I spread the particles out during these motions to have a better chance of capturing the true position when we start driving straight again.
    - That's why `odom_alpha1` and `odom_alpha2` are 0.05 and `odom_alpha3` and `odom_alpha4` are 0.15


![alt text](tj2-target-demo-2022-05-13_20.16.39.gif "amcl demo")

Here's a demo of amcl running in a match at worlds 2022. 
Notice how there's always a decent spread of particles but not too far from the robot.
The spread grows the faster the robot moves and the more it turns.
The robot is able to recover crashing into walls and other robots because there's always a collection of particles in the true position the filter can start to weigh more highly.

# Creating a new map

Follow the headings in this order:
- Either do "From bag" or "Live method"
- Move on to "Map prep"
- Then "Set the center waypoint"
- Then "Build probability maps"

## From bag

- Log into the Jetson: `ssh -i ~/.ssh/tj2_porygon tj2@10.0.88.44 -p 5810`
- `rosservice call /tj2/set_slam_mode "{mode: idle}"`
- `roslaunch tj2_laser_slam record_laser.launch`
- Drive the robot around the room
- Press control-C to stop the bag recording
- The bag will be under `/media/storage/bags/laser_??` where ?? is the current date and time

- Copy the bag to `tj2_ros/tj2_laser_slam/bags`:
    - Via command line:
        - `scp -i ~/.ssh/tj2_porygon -P 5810 tj2@10.0.88.44:/media/storage/bags/laser_?? ~/tj2_ros/tj2_laser_slam/bags`
    - Via Ubuntu file explorer:
        - Open file explorer:
        ![alt text](file_explorer.png "file explorer")

        - Click `+ Other Locations`
        ![alt text](other_locations.png "other locations")

        - Click the `Enter server address...` box
        ![alt text](connect_to_server.png "connect to server")

        - Type: `sftp://tj2@10.0.88.44:5810/`
        - Navigate to `/home/tj2/tj2_ros/tj2_laser_slam/bags`
        - Select the bag you just generated and drag it to a folder on your local machine.
        - Move this to `tj2_ros/tj2_laser_slam/bags` on your local machine.

- Open 3 new terminal windows on your local machine
- In window #1, run `roscore`
- In window #2, run:
    `roslaunch tj2_laser_slam slam_from_bag.launch bag_name:=laser_<today’s date>.bag map_name:=<a descriptive map name>`

    !! Don't just copy this command !!

    I usually put a descriptive name for `<a descriptive map name>`. 
    Usually the location and a date. 
    For example: `br-114-03-29-2022`.
    Omit the file extension. No spaces or special characters.
- In window #3, run:
    `rviz -d ~/tj2_ros/tj2_viz/rviz/standard.rviz`
- Switch back to window #2 and press space to start the bag
- Ensure the map is being created successfully in rviz
- When the bag file ends, press ctrl-C and the map saver will start
- When map saver is done, the path of the new map will be displayed. It will be under ~/tj2_ros/tj2_laser_slam/maps
- Copy the map to the Jetson: `~/tj2_ros/install/upload.sh 10.0.88.35 ~/.ssh/tj2_porygon2 n`

## Live method

- Log into the Jetson: `ssh -i ~/.ssh/tj2_porygon tj2@10.0.88.44 -p 5810`
- `rosservice call /tj2/set_slam_mode "{mode: mapping, map_name: <a descriptive map name>}"`

    !! Don't just copy this command !!

    I usually put a descriptive name for `<a descriptive map name>`. 
    Usually the location and a date. 
    For example: `br-114-03-29-2022`.
    Omit the file extension. No spaces or special characters.
- Drive the robot around the room after gmapping signals that it's running.
- Open a new terminal and run `source ~/tj2_ros/scripts/set_client.sh <interface name> 10.0.88.35`
    - Replace `<interface name>` with the networking device that you're using the to connect to the robot.
    - This can be found with this command: `ip route | grep 10.0.88.*`
    - My output is:
    ```
    default via 10.0.88.129 dev wlp4s0 proto dhcp metric 20600 
    10.0.88.0/24 dev wlp4s0 proto kernel scope link src 10.0.88.180 metric 600
    ```
    - I would select `wlp4s0` as the `<interface name>`
- Then run `rviz -d ~/tj2_ros/tj2_viz/rviz/standard.rviz`
- Ensure the map is being created successfully in rviz
- After map is done, in the terminal logged into the Jetson, run: `sudo systemctl stop roslaunch.service`
- When map saver is done, the path of the new map will be displayed. It will be under ~/tj2_ros/tj2_laser_slam/maps
    - You can view map_saver's output with `~/tj2_ros/scripts/tail-session.sh`

## Map prep

- Edit the new map: `nano ~/tj2_ros/tj2_laser_slam/maps/<a descriptive map name>.yaml`
    - Note the addition of `.yaml`
- Remove the full map path:
    <table>
    <tr>
    <td> Example before </td> <td> Example After </td>
    </tr>
    <tr>
    <td> 
    
    ```yaml
    image: /home/benjamin/ros_ws/src/tj2_ros/tj2_laser_slam/maps/br-114-03-29-2022.pgm
    resolution: 0.050000
    origin: [-15.000000, -15.000000, 0.000000]
    negate: 0
    occupied_thresh: 0.65
    free_thresh: 0.196
    ```
    
    </td>
    <td>


    ```yaml
    image: br-114-03-29-2022.pgm
    resolution: 0.050000
    origin: [-15.000000, -15.000000, 0.000000]
    negate: 0
    occupied_thresh: 0.65
    free_thresh: 0.196
    ```
    

    </td>
    </tr>
    </table>

- Press control-S to save
- Press control-X to exit

<br>

- On your local machine, open the file `tj2_ros/scripts/startup.sh`
- Edit the environment variable `ROS_MAP_NAME` to use your new map. 
    - For example: `export ROS_MAP_NAME=br-114-03-29-2022`
- Save the file
- Upload these changes to the Jetson: `~/tj2_ros/install/upload.sh 10.0.88.44 ~/.ssh/tj2_porygon y`
    - Note the inclusion of `y`. This indicates we want roslaunch to restart after the upload is complete.
- After roslaunch is up, check rviz that your map loaded correctly. You can check its progress with `~/tj2_ros/scripts/tail-session.sh`

## Set the center waypoint

- Ensure the robot has localized within the map. Use the "set 2d pose estimate" button in rviz

    ![alt text](set_pose_2d.png "connect to server")

    - Click and drag on a location to set position and orientation
    - It may take some guess work to find the robot's starting position.
    - It doesn't need to be exact. If it's close enough, the robot will converge on the true position quickly.

- Drive to any point around the center waypoint to be
- Run this command on the Jetson: `~/tj2_ros/scripts/set_robot_waypoint.sh point1`
- Drive to a point on the other side of the center waypoint as close to 180 degrees on the same radius as possible
- Run this command on the Jetson: `~/tj2_ros/scripts/set_robot_waypoint.sh point2`
- Drive the robot such that it is parallel to the hangar (this marks where zero degrees would be on the real field)
- Run this command on the Jetson: `~/tj2_ros/scripts/set_robot_waypoint.sh point3`
- `cd ~/tj2_ros/playground/field_map_util`
- `python3 average_center_waypoint.py <a descriptive map name> point1 point2 point3`

## Build probability maps

- `cd ~/tj2_ros/playground/field_map_util`
- `python3 build_probability_map.py rapid-react-2022 <a descriptive map name> -d recorded_data_manual.csv --draw-field-elements`
    - replace `<a descriptive map name>` with your map name
- Restart roslaunch to load these new maps and waypoints: `sudo systemctl restart roslaunch.service`

# How mode switching works

Let's go over the less interesting part of this package which is how we can switch between localization and mapping modes.

I wrote a tool called `LaunchManager`. You can find it here:

[tj2_tools/tj2_tools/launch_manager.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_tools/tj2_tools/launch_manager.py)

I'm using the subprocess module to run the `roslaunch` command.
I send the SIGINT signal to shutdown the roslaunch command.
It's kinda janky but it works much better than ROS' own [roslaunch API](http://wiki.ros.org/roslaunch/API%20Usage). 
It's been a while, but I recall I was having issues getting launches to shutdown using the API.
The subprocess method works because the `roslaunch` command line tool will automatically escalate to a SIGKILL if the process doesn't shutdown in 15 seconds.
This is a little scary because if the map_saver doesn't finish within 15 seconds, roslaunch will kill it.
So that may be a fatal flaw on slower machines or larger maps.

To switch modes, I'm utilizing ROS services. 
These can be thought of ROS "functions".
They take parameters, do some computation, and return a result. Usually within a few seconds or less.

The services for this node are defined here:

[tj2_laser_slam/src/tj2_laser_slam_node.py#L75](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_laser_slam/src/tj2_laser_slam_node.py#L75)

```Python
        self.switch_mode_srv = rospy.Service(self.service_ns_name + "/set_slam_mode", SetSlamMode, self.switch_mode_callback)
        self.get_mode_srv = rospy.Service(self.service_ns_name + "/get_slam_mode", GetSlamMode, self.get_mode_callback)
```

To call it, I use a bash command:
`rosservice call /tj2/set_slam_mode "{mode: localize, map_name: some_map}"`

Note the omission of `.yaml` from the map name.
A bug I need to work out is when switching from mapping mode to localize mode, the map doesn't save correctly some times.
So keep that in mind before you use this node.
