This package was not used at worlds.

We were experimenting with alternative localization methods and considered fusing our sensors together using a kalman filter.

Team 195 uses ROS as their primary robot driver.
The roboRIO simply acts as a passthrough for motor commands and sensors.
Their localization strategy is to find the center target using the Limelight and fuse it with their odometry sensors.
[Their settings file is here](https://github.com/frcteam195/2022_ROS_Robot/blob/af3bbe76ebaa34d2c63ec8bd9400f6189db0e291/params/robot_localization_ukf.yaml)

The package of choice for kalman filters in ROS is [robot_localization](http://wiki.ros.org/robot_localization).
This config file configures the behavior of this node similar to how we configured amcl to work with our sensor data.

We borrowed this settings file, however we couldn't get it to work in 20 minutes we tried it.
We may revisit this strategy when have the time to do this kind of testing.