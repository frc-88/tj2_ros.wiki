This package was not used at worlds.

[tj2_riolog/scripts/tj2_riolog_node.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_move_base/tj2_riolog/scripts/tj2_riolog_node.py)

This node is used in conjunction with tj2_driver_station.
It mimics the functionality of the VS Code riolog tool used for viewing roboRIO print statements.

I've attempted to use the same websocket interface the VS Code utility uses, but encountered some issues.
For some reason no print statements come through. Or sometime it'll spam "Robot coding starting".
However, when the Windows driver station is connected, the websocket receives print statements correctly.
There's some connection that my tj2_driver_station is missing.

As a fallback, the roboRIO writes log statements to a file which I can download via SSH.
Essentially this node runs this bash command:

`ssh lvuser@10.0.88.2 "tail -F -n 80 /home/lvuser/FRC_UserProgram.log"`
