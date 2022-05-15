This package was not used at worlds.

This package acts as a very simple driver station so you don't have to have the full Windows app open.
Why would you want this? ROS 1 is really only supported on Ubuntu.
You can try to run it on Windows but I assure you, it's not worth it.
The FRC driver station app is Windows only, so the only way to drive the robot around is to have two computers up, one running Windows and another running Ubuntu.

I found this extremely inconvenient when developing at home on our mini test bot.
My solution was to put the driver station on the Jetson and control it via the joystick.
The only feature I really cared about was setting its mode to "Autonomous", "TeleOp", or "Disabled".

The FRC community has developed [LibDS](https://github.com/FRC-Utilities/LibDS) which provides an API for controlling the roboRIO as if it's a full driver station.
I installed this library on the Jetson (described in the [manual installation wiki](https://github.com/frc-88/tj2_ros/wiki/Manual-installation#install-libds)) and added it as a build dependency for the tj2_driver_station package.

Now I can enable and disable the robot with a ROS service call.
I've mapped a few buttons to the joystick to call this service (See the [tj2_debug_joystick wiki](https://github.com/frc-88/tj2_ros/wiki/tj2_debug_joystick)).

This method probably isn't kosher, but I haven't had any issues with it since implementing it around a year ago.
