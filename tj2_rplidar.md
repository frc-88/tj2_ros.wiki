
This package contains launch files and settings for the two LIDAR units.
It also launches a node that merges the two LIDARs into one laser scan message.

[As noted in the tj2_description wiki page](https://github.com/frc-88/tj2_ros/wiki/tj2_description), the lasers locations are defined at dextra_laser_link and sinistra_laser_link.

![alt text](laser-layout-2022-05-13_15-15-21.png "Laser layout")

The three launch files used are

| Launch file | Description
|---|---
[tj2_rplidar/launch/sinistra_laser.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_rplidar/launch/sinistra_laser.launch)|Left laser
[tj2_rplidar/launch/dextra_laser.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_rplidar/launch/dextra_laser.launch)|Right laser
[tj2_rplidar/launch/laser_combiner.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_rplidar/launch/laser_combiner.launch)|Laser scan merger

It's called from the tj2_bringup package via these lines:

[\<include file="$(find tj2_rplidar)/launch/sinistra_laser.launch"/>](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bringup/launch/2022_robot_bringup.launch#L17)

[\<include file="$(find tj2_rplidar)/launch/dextra_laser.launch"/>](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bringup/launch/2022_robot_bringup.launch#L18)

[\<include file="$(find tj2_rplidar)/launch/laser_combiner.launch"/>](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bringup/launch/2022_robot_bringup.launch#L19)

The sinistra and dextra launches launch two sets of nodes:
- `rplidar_ros/rplidarNode`
- `laser_filters/scan_to_scan_filter_chain`

We launch `rplidar_ros/rplidarNode` via `tj2_rplidar/launch/tj2_rplidar.launch` because most of the settings we want are the same. The main differences are which USB port we connect on, the name of the node, and the coordinate frame name of the LIDAR.

`laser_filters/scan_to_scan_filter_chain` blocks certain parts of the laser from being published. This is because a good chunk of the LIDAR's field-of-view is blocked by the robot. We don't want to confuse amcl with points that don't move between laser scans.

`laser_combiner.launch` launches the combiner node as well as a watcher node.
`ira_laser_tools/laserscan_multi_merger` first combines the nearest laser scan messages received within a certain window into a point cloud.
It then flattens the point cloud into a new laser scan.
We're using the filtered laser scans produced by `laser_filters/scan_to_scan_filter_chain` to generate this new message.

The watcher node simply subscribes to the filtered laser topics and prints a warning if they're not publishing within a certain range.
