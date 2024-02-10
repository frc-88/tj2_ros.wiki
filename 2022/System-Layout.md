This section provides a rough layout of the system as a starting point for using it.

All documentation here refers to the ship/2022-robot branch.

This is a basic flow diagram describing the Jetson's sequence of events:

![alt text](2022/tj2_ros_basic_flow_diagram.png "Basic system flow diagram")

All subsystems are started and managed by systemd. This is a tool for starting and controlling processes in linux automatically.

Self assigning a static ip is critical for fast start up. roscore requires a network IP to start. No other node will launch until roscore is running. The router takes a long time (~1..2 minutes) to assign an IP. If a static IP is used, ROS will launch all the nodes while the router is booting.

jetson_clocks is a feature on all Jetson devices that tells the CPU to run at its maximum clock speed at the expense of power consumption. It's basically the all-gas-no-brakes mode.

For our 2022 robot, the following packages are used:
| Package | Description |
|---|---|
| [tj2_description](https://github.com/frc-88/tj2_ros/wiki/tj2_description) | Describes where sensors and actuators are placed |
| [tj2_networktables](https://github.com/frc-88/tj2_ros/wiki/tj2_networktables) | Two-way communication with the roboRIO via NetworkTables |
| [tj2_camera](https://github.com/frc-88/tj2_ros/wiki/tj2_camera) | Connects to the RealSense camera, applies basic filters, and logs its FPS. Converts the camera's IMU to orientation |
| [tj2_match_watcher](https://github.com/frc-88/tj2_ros/wiki/tj2_match_watcher) | Starts recording a bag file when match start events are detected |
| [tj2_rplidar](https://github.com/frc-88/tj2_ros/wiki/tj2_rplidar) | Connects to both lasers and combines the data into a single scan with robot obstructions
| [tj2_limelight](https://github.com/frc-88/tj2_ros/wiki/tj2_limelight) | Log target location computed by the limelight |
| [tj2_yolo](https://github.com/frc-88/tj2_ros/wiki/tj2_yolo) | Takes RGB-D camera data and returns 3D poses of objects |
| [tj2_simple_pursuit](https://github.com/frc-88/tj2_ros/wiki/tj2_simple_pursuit) | Runs the PID controller for chasing down objects |
| [tj2_target](https://github.com/frc-88/tj2_ros/wiki/tj2_target) | Takes the robot's state and reutrns target position and probability of the shot. Also connects to the REV robotics color sensor. |
| [tj2_laser_slam](https://github.com/frc-88/tj2_ros/wiki/tj2_laser_slam) | Launches amcl and map_server. Takes laser, odometry, and map data and returns the robot's pose within the map.
| [tj2_waypoints](https://github.com/frc-88/tj2_ros/wiki/tj2_waypoints) | Hosts important locations on the map like auto start positions |
| [tj2_tools](https://github.com/frc-88/tj2_ros/wiki/tj2_tools) | shared python packages |
| [tj2_viz](https://github.com/frc-88/tj2_ros/wiki/tj2_viz) | settings for rviz |

Here are the packages we didn't use:
| Package | Description |
|---|---|
| [tj2_bar_pipeline](https://github.com/frc-88/tj2_ros/wiki/tj2_bar_pipeline) | find bar objects in a depth image. Return the poses |
| [tj2_debug_joystick](https://github.com/frc-88/tj2_ros/wiki/tj2_debug_joystick) | manual joystick from ROS |
| [tj2_driver_station](https://github.com/frc-88/tj2_ros/wiki/tj2_driver_station) | hosts a simple driver station on the Jetson |
| [tj2_kalman](https://github.com/frc-88/tj2_ros/wiki/tj2_kalman) | merges IMU, odometry, and limelight data into a corrected measure of position |
| [tj2_move_base](https://github.com/frc-88/tj2_ros/wiki/tj2_move_base) | runs autonomous path planning and trajectory generation within a map |
| [tj2_riolog](https://github.com/frc-88/tj2_ros/wiki/tj2_riolog) | logs roboRIO print statements |

Click the links to learn more about each package.
