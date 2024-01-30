This package was not used at worlds.

The purpose of this package is to send joystick commands from the Jetson to the roboRIO.
Check out the [tj2_driver_station wiki](https://github.com/frc-88/tj2_ros/wiki/tj2_driver_station) for why this is useful.

[tj2_debug_joystick/src/tj2_debug_joystick_node.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_debug_joystick/src/tj2_debug_joystick_node.py)

This node subscribes to a ROS topic that publishes the [Joy message](https://docs.ros.org/en/api/sensor_msgs/html/msg/Joy.html). It passes this message to the `Joystick` class defined here:

[tj2_tools/tj2_tools/joystick.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_tools/tj2_tools/joystick.py)

This class adds some extra functionality that a plain Joy message doesn't get you like
- Checking whether a button changed state: `did_button_change`
- Checking whether an axis changed value: `did_axis_change`
- Map button indices to descriptive names
- Apply a deadband with proper value scaling: `deadband_axis`
- Get button events for multiple buttons at once: `check_list`

It's only two functions at the moment are enable and disable the robot, and publish velocity commands.
