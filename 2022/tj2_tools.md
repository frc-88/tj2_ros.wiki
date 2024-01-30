This is a Python library that allows me to quickly share code between rospy nodes.
It's also home to code that could potentially be used reused outside of the ROS context.

Major use cases include:
| Module name | Description
|---|---
robot_state, filter_state | Representing the robot's state in a standard format with bonus helpful functionality
training | functionality to assist with training yolov5 models
occupancy_grid | managing maps with a better API than the one ROS provides. Use in tj2_target
motion_profile | A place to implement custom controllers, PIDs, and other motion profiles
transforms | I call `tf_buffer.lookup_transform` in a very specific way multiple times through out the project. Here's a place to reuse that piece of code.
rev_color_sensor | A place to put a general use driver for this particular sensor on the NVidia Jetson
launch_manager | Manages roslaunch commands via subprocess. Used in tj2_laser_slam and [tj2_launcher](https://github.com/frc-88/tj2_ros/tree/diffyjr/tj2_launcher)

Unused features include:
| Module name | Description
|---|---
yolo | An interface to the yolov5 library specific to detecting objects. The C++ library obsoleted this functionality.
tunnel | A protocol for parsing bytes be them from RS-232, sockets, or something else. See [tj2_tunnel](https://github.com/frc-88/tj2_ros/tree/diffyjr/tj2_tunnel)
particle_filter | A semi-general use particle filter
joystick | parse joystick inputs with a new interface
predictions | Draw trajectories where rolling objects could go. Used (unsuccessfully) for intercepting cargo.
rosbag_to_file | a utility for converting bag files to json or csv files

To install it, change directories to `tj2_tools` and run `python3 setup.py install --user`
Alternatively, change directories to `tj2_ros/install/source_installation` and run `09_install_python_libraries.sh`

The `tj2_ros/install/deploy.sh` script runs this command on the Jetson.
