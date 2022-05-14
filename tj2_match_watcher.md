This package watches for events that can trigger recording a bag file. 
ROS bag files store published messages to a file for playback later.

This is the launch file that starts it:

[tj2_match_watcher/launch/tj2_match_watcher.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_match_watcher/launch/tj2_match_watcher.launch)

It's called from the tj2_bringup package via this line:

[\<include file="$(find tj2_match_watcher)/launch/tj2_match_watcher.launch"/>](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bringup/launch/2022_robot_bringup.launch#L13)

Two events can trigger the start of a bag file: the robot's initial pose estimate is set and the match timer starts counting. 
The driver will press a button corresponding to the autonomous mode they want to run. 
When the button is pressed a message is published on the `/tj2/reset_pose` topic and the `/initialpose` topics.
amcl listens on `/initialpose` which can receive messages from any source setting the initial pose estimate.
We don't want to false start the bag file so we specifically listen for inital pose estimates set by a button press.
When any message is received on `/tj2/reset_pose`, the start bag command is called.

[tj2_match_watcher/src/tj2_match_watcher_node.py#L70](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_match_watcher/src/tj2_match_watcher_node.py#L70)
```python
        self.initial_pose_sub = rospy.Subscriber("/tj2/reset_pose", PoseWithCovarianceStamped, self.initialpose_callback, queue_size=10)
```

[tj2_match_watcher/src/tj2_match_watcher_node.py#L101](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_match_watcher/src/tj2_match_watcher_node.py#L101)
```python
    def initialpose_callback(self, msg):
        rospy.loginfo("Initial pose set! Resuming match bag")
        self.resume_bag()
```

Alternatively, if no message is received on `/tj2/reset_pose` for some reason, 
the start bag command is called when the match timer is between `0.0` and `14.0` and the the game mode is autonomous. 
We had to use this range because the FMS differs from the one provided by the driver station app.
Before the match starts on the app, the match timer is `-1`. 
On the real FMS, the match timer is stuck at `15.0` until the match starts.

We prefer using the inital pose estimate trigger because it takes around 10..15 seconds for the bag file to start up. 
If the bag starts right when the match starts, we'll miss most or all of the autonomous mode.
I'm aware of a ROS bag utility called [rosbag_snapshot](https://github.com/ros/rosbag_snapshot) which acts as a [ring buffer](https://en.wikipedia.org/wiki/Circular_buffer).
Unfortunately, this doesn't work for us as the camera recording get's so big that the Jetson runs out of memory.
We could switch back to this method now that we're not recording the camera anymore, but we had a working system at worlds we didn't want to touch.
A few dead seconds at the beginning of the bag wasn't a problem anyway.

# Playing match bags

This package also contains scripts for playing match bags. The best way to run them is with the `tj2_ros/scripts/play_match_bag.sh` and `tj2_ros/scripts/play_minimal_match_bag.sh` script.

Download the bag files from here [LINK PENDING DOESN'T WORK YET](https://i.kym-cdn.com/photos/images/newsfeed/002/203/505/797.png).

Create a directory under `tj2_match_watcher` called `bags` and put them there.
In a new tab run `roscore`.
In another tab, run `~/tj2_ros/scripts/play_minimal_match_bag.sh name-of-the-bag.bag`
In yet another tab, run `rviz -d ~/tj2_ros/tj2_viz/rviz/standard.rviz`.
Press space in the tab running the bag file to start the playback.
Minimal bags have some topics removed. Most TF messages on the `/tf` topic are removed.
I've labeled which bags are normal and which are minimal by the postfix `-minimal.bag`.

# Creating minimal bag files

I created a utility to generate stripped down bag files.
This is so they're easier to copy around. 
Some of the bag files we generated are over 20 GB! 
This also allows us to run laser localization with different parameters.
This was super handy as we were tuning amcl during competitions.

Replace `2022_robot_2022-04-21-15-05-39.bag` with the name of the bag file you want to filter.

[tj2_match_watcher/src/minimal_match_bag_filter.py#L135](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_match_watcher/src/minimal_match_bag_filter.py#L135)

```Python
bags = {
        # "2022_robot_2022-04-09-17-19-55.bag": 0
        # "2022_robot_2022-04-10-11-43-55.bag": 30
        # "2022_robot_2022-04-10-12-28-01.bag": 25
        # "2022_robot_2022-04-15-17-18-12.bag": 15,
        # "2022_robot_2022-04-10-16-59-54.bag": 0,
        # "2022_robot_2022-04-10-16-43-33.bag": 0,
        # "2022_robot_2022-04-10-16-22-54.bag": 0,
        # "2022_robot_2022-04-10-16-03-57.bag": 0,
        # "2022_robot_2022-04-21-09-33-21.bag": 0,
        "2022_robot_2022-04-21-15-05-39.bag": 0,
    }
    for bag, start_time in bags.items():
        main(directory, bag, time_start=start_time)
```

Note how you can filter multiple bags in a row.
After the script finishes, it will create a new file called `name-of-the-bag-minimal.bag` in the `tj2_match_watcher/bags` directory.
