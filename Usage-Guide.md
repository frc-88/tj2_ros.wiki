# Prerequisites

This assumes you're running a machine (real or virtual) with Ubuntu 20.04 or higher.
These instructions probably won't work with Windows or macOS machines.

# Basic controls

- Open a terminal: `ctrl-alt-T`
- New terminal tab: `ctrl-shift-T`

# Connecting to the Jetson

This assumes your machine is connected to the robot's powered radio 
and the Jetson is connected over ethernet to said radio.

- Ping the Jetson (is it alive): `ping 10.0.88.44`
- Log into the Jetson: `~/tj2_ros/shortcuts/login porygon`
    - Depending on what the Jetson's name is, you may need to replace `porygon` with something else.
    - Check the contents of `~/tj2_ros/shortcuts/lib/get-key.sh` for a list of available names.
