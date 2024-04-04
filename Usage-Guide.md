# Prerequisites

This assumes you're running a machine (real or virtual) with Ubuntu 20.04 or higher.
Most of these instructions definitely won't work with Windows or macOS machines. `ping` works on most machines.

NEVER enter commands into the terminal unless you completely understand what that command is doing.
It's extremely easy to destroy your machine with only a few characters.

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
    -   If `n` is appended to the end of the command, the application will continue to run if it was already running.
        It will not restart the application if it wasn't running.

# Restart without uploading

-   Log into the Jetson: `~/tj2_ros/shortcuts/login porygon`
-   Restart systemd: `sudo systemctl restart tj2_ros.service`

# Download logs and bags

Logs are located in `/media/storage/logs` on the Jetson.

Bags are located in `/media/storage/bags` on the Jetson.

## Command line method

If local directories don't exist, create them:

```bash
mkdir -p /media/storage/tj2_ros_media/logs
mkdir -p /media/storage/tj2_ros_media/bags
```

If permissions aren't set correctly on the local directories, run this command:

```bash
sudo chown -R $USER:$USER /media/storage/tj2_ros_media
```

To download all logs, run this command:

```bash
rsync -rtuv -e "ssh -i ~/.ssh/tj2_porygon -p 5810" tj2@10.0.88.44:/media/storage/logs /media/storage/tj2_ros_media/logs
```

To download all logs from a specific date, run this command:

```bash
rsync -rtuv -e "ssh -i ~/.ssh/tj2_porygon -p 5810" tj2@10.0.88.44:/media/storage/logs/tj2_ros-2024-04-03T*.log /media/storage/tj2_ros_media/logs
```

To download all bags, run this command:

```bash
rsync -rtuv -e "ssh -i ~/.ssh/tj2_porygon -p 5810" tj2@10.0.88.44:/media/storage/bags /media/storage/tj2_ros_media/bags
```

Utilizing the `rsync` command will only download new files. So if you run the command multiple times, it will only download new and changed files.

## File explorer method

This only works from an Ubuntu 20+ host machine.

-   Open file explorer:

    ![alt text](2022/file_explorer.png "file explorer")

-   Click `+ Other Locations`

    ![alt text](2022/other_locations.png "other locations")

-   Click the `Enter server address...` box

    ![alt text](2022/connect_to_server.png "connect to server")

-   Type: `sftp://tj2@10.0.88.44:5810/`
-   Navigate to `/media/storage`. Type ctrl-L to enter a path manually.
-   Select desired logs, bags, or folders.
-   Drag and drop to desired location. Alternatively type ctrl-C, navigate to a local folder on your machine, and type ctrl-V.
