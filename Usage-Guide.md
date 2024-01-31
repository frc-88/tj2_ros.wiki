# Prerequisites

This assumes you're running a machine (real or virtual) with Ubuntu 20.04 or higher.
Most of these instructions definitely won't work with Windows or macOS machines. `ping` works on most machines.

NEVER enter commands into the terminal unless you completely understand what that command is doing.
It's extremely easy to destory your machine with only a few characters.

This assumes you've run the docker install/update instructions:

[Workstation Bringup](https://github.com/frc-88/tj2_ros/wiki/Workstation-Bringup)

# Basic controls

-   Open a terminal: `ctrl-alt-T`
-   New terminal tab: `ctrl-shift-T`

# Connecting to the Jetson

This assumes your machine is connected to the robot's powered radio
and the Jetson is connected over ethernet to said radio.

-   Ping the Jetson (is it alive): `ping 10.0.88.44`
-   Log into the Jetson: `~/tj2_ros/shortcuts/login porygon`
    -   Depending on what the Jetson's name is, you may need to replace `porygon` with something else.
    -   Check the contents of `~/tj2_ros/shortcuts/lib/get-key.sh` for a list of available names.
-   Exit the SSH session: ctrl-C ctrl-D
-   If the Jetson was powered off while connected, enter this sequence: `enter ~ .`

-   If you want to log in from a non Ubuntu machine, run this command: `ssh tj2@10.0.88.44 -p 5810`
    -   Ask a mentor for the password.
    -   If you have the ssh key, run this instead: `ssh -i ~/.ssh/tj2_porygon tj2@10.0.88.44 -p 5810`

# Launch visualization

`~/tj2_ros/shortcuts/launch-rviz porygon`

# Remote driver station

This only applies to Diffy Jr. Plug a USB joystick into your machine (ideally an Xbox controller).

-   Try `sudo jstest /dev/input/js0`.

    -   If jstest isn't installed, run `sudo apt-get install -y joystick`
    -   If the output doesn't respond, run `ls /dev/input/js*` for a list of available joysticks.
        Try one of those paths instead.

-   Run joystick app. `~/tj2_ros/shortcuts/run-debug-joystick porygon /dev/input/js0`
-   Enable the robot by holding menu (the small button right of center) and then left trigger (L button, not brake) together.
-   Disable by pressing left or right trigger.

## Check Rio logs

-   Log into the Jetson: `~/tj2_ros/shortcuts/login porygon`
-   Check rio logs: `~/tj2_ros/playground/riolog/tail-log.sh`

## Check battery

-   Log into the Jetson: `~/tj2_ros/shortcuts/login porygon`
-   Enter container: `tj2_ros`
-   `rostopic echo /tj2/robot_status`

# Check application status

-   Is systemd running? `sudo systemctl status tj2_ros.service`
    -   Output should contain status running active
-   Is docker running? `docker ps`
    -   Output should contain `tj2_ros` in the list
-   Watch the logs: `~/tj2_ros/scripts/logs`
    -   If you're in the container, you can run just `logs`

# Upload new code

Run these on your local machine.

-   If you edited a compiled language file, run this:
    -   `~/tj2_ros/shortcuts/build-and-upload porygon`
    -   Some examples of files that require compilation:
        _.h, _.c, _.hpp, _.cpp, _.msg, _.srv, CMakeList.txt, package.xml, setup.py
    -   This script automatically stops the application to speed up compilation. If `n` is appended to the end of
        the command, the application will not be restarted.
-   If you only edited run time interpreted files, run this:
    -   `~/tj2_ros/shortcuts/upload porygon`
    -   Some examples of files that DON'T require compilation:
        _.py, _.launch, \*.yaml
    -   If `n` is appened to the end of the command, the application will continue to run if it was already running.
        It will not restart the application if it wasn't running.

# Restart without uploading

-   Log into the Jetson: `~/tj2_ros/shortcuts/login porygon`
-   Restart systemd: `sudo systemctl restart tj2_ros.service`
