
This package defines the sensor and actuator locations in space. 
It also defines the robot's physical boundaries for collision detection (we don't do this currently).

![alt text](description-layout-2022-05-13_15-17-59.png "TF tree layout")

This package tells where various algorithms should do math relative to.
amcl requires you to define where the laser sensors are located on your robot.
We defined two transform frames (TFs) dextra_laser_link and sinistra_laser_link for this.
We need to calculate the distance between the turret and the center goal, so we use the turret_link transform frame.
This is also useful for visualizing what the robot was doing during the match. Here's a playback of the climber arms running a climb routine:

![alt text](description-demo-2022-05-13_15.06.28.gif "Climb routine")

and another showing which way the turret thought it was pointing:

![alt text](description-demo-2022-05-13_15.08.39.gif "Shooting and moving")

This is the launch file that kicks everything off:

[tj2_description/launch/tj2_description_2022_robot.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_description/launch/tj2_description_2022_robot.launch)

It's called from the tj2_bringup package via this line:

[\<include file="$(find tj2_description)/launch/tj2_description_2022_robot.launch"/>](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bringup/launch/2022_robot_bringup.launch#L10)

The two nodes that run the show are `joint_state_publisher` and `robot_state_publisher`. They read this file to build a model of the robot:

[tj2_description/urdf/2022-robot.urdf.xml](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_description/urdf/2022-robot.urdf.xml)

```xml
    <arg name="model" default="$(find tj2_description)/urdf/2022-robot.urdf.xml"/>
    <param name="robot_description" command="$(find xacro)/xacro $(arg model)" />

    <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher" />
    <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" />
```

[This guide from ROS](http://wiki.ros.org/urdf/Tutorials/Building%20a%20Visual%20Robot%20Model%20with%20URDF%20from%20Scratch) gives a pretty good run down on how these urdf files are constructed. There are three types of joints I used for this robot: fixed, continuous, and prismatic. 
- Fixed joints are coordinate frames that don't move like the pivot point for the turret.
- Continuous joints (in this robot's case) are coordinate frames that have one rotation point, like the turret's position relative to the stationary pivot.
- Prismatic joints are coordinate frames that move linearly in one direction, like the climber arms.

 The joint and robot state publisher nodes listen on the topic `/tj2/joint_states` for the dynamic "joint" locations. 

```xml
    <rosparam param="source_list" subst_value="True">
    [
        "/tj2/joint_states",
    ]
    </rosparam>
```

 `tj2_networktables` takes joint positions reported by the roboRIO and publishes them on topics defined in this config file:

 [tj2_description/config/2022_robot_joints.yaml](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_description/config/2022_robot_joints.yaml)

 `tj2_description_node` subscribes to these topics and maps them to the correct joints defined in [2022-robot.urdf.xml](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_description/urdf/2022-robot.urdf.xml). This is done this way because the roboRIO transmits joint positions mapped by index. This config file provides `tj2_networktables` a mapping between index and topic name. It also provides `tj2_description_node` a mapping from topic name to URDF joint name. Joints are mapped by indexed on the roboRIO because for a previous protocol we tried, it was more efficient to transmit the joint's index instead of the full joint name every time.
 
```xml
    <group ns="tj2" >
        <node name="tj2_description" pkg="tj2_description" type="tj2_description_node" output="screen">
            <rosparam param="joint_names" file="$(find tj2_description)/config/2022_robot_joints.yaml" command="load"/>
        </node>
    </group>
```

 The `static_transform_publisher`'s define coordinate frames that don't have any dynamic joints associated with them like the lasers, limelight, and the camera's position relative to the tilter.

 ```xml
    <node pkg="tf" type="static_transform_publisher" name="base_link_to_sinistra_laser" args="-0.290143 0.294453 0.227728   -1 0 0 0 base_link sinistra_laser_link 20" />
    <node pkg="tf" type="static_transform_publisher" name="base_link_to_dextra_laser" args="-0.290143 -0.294453 0.227728   -1 0 0 0 base_link dextra_laser_link 20" />

    <node pkg="tf" type="static_transform_publisher" name="turret_to_limelight" args="0.227 0.0 0.233   0.3625  -0.0000  0.9320  0.0000 turret_link limelight_link 20" />
    <node pkg="tf" type="static_transform_publisher" name="tilt_to_camera" args="0.017000 0 0   0 0 0 1 camera_tilt_link camera_link 20" />
</launch>
 ```
 