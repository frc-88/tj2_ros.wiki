This package contains communications with the roboRIO via networktables. It contains two nodes that do this:
- tj2_networktables
- tj2_networktables_node.py

tj2_networktables is a C++ based node that hosts a NetworkTables server. High update rate data is sent to and from this server. For example odometry data from the roboRIO and turret target distance and angle from the Jetson.

tj2_networktables_node.py is a Python based node that sends diagnostics data from the Jetson to the roboRIO. Some information includes the ping time between the Jetson, RIO, and back, Wi-Fi connection status, and running topics and their publish rates. It also can log data published to SmartDashboard.

# tj2_networktables

The plumbing between the roboRIO and the Jetson.

This node is started from this file:
[tj2_networktables/launch/tj2_networktables.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/launch/tj2_networktables.launch)

```xml
        <node name="tj2_networktables" pkg="tj2_networktables" type="tj2_networktables" output="screen" required="false">
            <rosparam file="$(find tj2_networktables)/config/2022_robot_networktables.yaml" command="load"/>
            <rosparam param="joint_names" file="$(find tj2_description)/config/2022_robot_joints.yaml" command="load"/>
            <!-- <rosparam file="$(find tj2_networktables)/config/diffyjr_networktables.yaml" command="load"/> -->
            <!-- <rosparam param="joint_names" file="$(find tj2_description)/config/diffyjr_joints.yaml" command="load"/> -->
            <param name="nt_port" value="5800"/>
            <param name="publish_odom_tf" value="$(arg publish_odom_tf)"/>
            <param name="update_interval" value="0.033"/>
            <param name="min_angular_z_cmd" value="0.01"/>
            <param name="min_linear_cmd" value="0.01"/>
            <param name="classes_path" value="$(find tj2_yolo)/models/$(env OBJECT_MODEL_NAMES)"/>
            <remap from="camera_joint" to="camera_joint_nt"/>
        </node>
```

## Hooking up a new data stream

Say we added a new sensor that we wanted ROS to know about like a switch that detects when something has touched the robot's bumper. We'll say this sensor is either on or off for simplicity. 

### Adding stuff to the include file

We'll start by adding objects that represent the NetworkTable entry for the sensor:

[tj2_networktables/include/tj2_networktables.h#L215](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/include/tj2_networktables.h#L215)

```C++
// Bumper state
NT_Entry _bumper_state_entry;
NT_Entry _bumper_state_update_entry;
```

An object representing the topic we'll publish the data on:

[tj2_networktables/include/tj2_networktables.h#L250](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/include/tj2_networktables.h#L250)

```C++
ros::Publisher _bumper_pub;
```

Finally, a callback for when the NT entry updates:

[tj2_networktables/include/tj2_networktables.h#L287](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/include/tj2_networktables.h#L287)
```C++
void bumper_state_callback(const nt::EntryNotification& event);
```

### Constructor hookups

Now we need to initialize the objects we created.

Let's define the publisher topic:

[tj2_networktables/src/tj2_networktables.cpp#L91](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/src/tj2_networktables.cpp#L91)

```C++
_bumper_pub = nh.advertise<std_msgs::Bool>("bumper", 10);
```

and the NT entry as well as the callback:

[tj2_networktables/src/tj2_networktables.cpp#L215](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/src/tj2_networktables.cpp#L215)
```C++
_bumper_state_entry = nt::GetEntry(_nt, _base_key + "bumper/state");
_bumper_state_update_entry = nt::GetEntry(_nt, _base_key + "bumper/update");
nt::AddEntryListener(_bumper_state_update_entry, boost::bind(&TJ2NetworkTables::bumper_state_callback, this, _1), nt::EntryListenerFlags::kNew | nt::EntryListenerFlags::kUpdate);
```

We'll need to remember `"bumper/state"` and `"bumper/update"`. These are the same paths we'll put in the roboRIO code.

### Callback and publish

Now we'll need to define the callback for when NT publishes an update. Since the callback only gets called when the entry value changes, we'll be listening on `"bumper/update"`. This will contain the roboRIO's current time. We don't actually care what time the roboRIO says it is, we'll just assume that when `"bumper/update"` changes, `"bumper/state"` needs to be published.

[tj2_networktables/src/tj2_networktables.cpp#L673](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/src/tj2_networktables.cpp#L673)
```C++
void TJ2NetworkTables::bumper_state_callback(const nt::EntryNotification& event)
{
    std_msgs::Bool msg;
    msg.data = get_boolean(_bumper_state_entry, false);
    _bumper_pub.publish(msg);
}
```

In this case the Bool message has one field "data" which contains the boolean value. We just assign it to our message and call publish. If the message is more complex, please refer to the message's documentation. [Here's the documentation for the Bool msg](http://docs.ros.org/en/noetic/api/std_msgs/html/msg/Bool.html). I found it by googling "bool msg ros".

The other data type methods are `get_double` and `get_string`. Note that NetworkTables doesn't publish integers. Cast the output of get_double to int if you want this data type.

## Publishing from the roboRIO

This is only half of the story since we need to tell the roboRIO to publish data. That's all done in this file:

[2022-Robot/src/main/java/frc/robot/util/ThisRobotTable.java](src/main/java/frc/robot/util/ThisRobotTable.java)

First add the two NT entries we defined earlier:

[2022-Robot/src/main/java/frc/robot/util/ThisRobotTable.java#L84](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/util/ThisRobotTable.java#L84)

```java
    private NetworkTable bumperTable;
    private NetworkTableEntry bumperEntry;
    private NetworkTableEntry bumperEntryUpdate;
```

and initialize them:

[2022-Robot/src/main/java/frc/robot/util/ThisRobotTable.java#L137](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/util/ThisRobotTable.java#L137)

```java
        bumperTable = rootTable.getSubTable("bumper");
        bumperEntry = bumperTable.getEntry("state");
        bumperEntryUpdate = bumperTable.getEntry("update");
```

Let's define a method that pushes the bumper's state.

[2022-Robot/src/main/java/frc/robot/util/ThisRobotTable.java#L239](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/util/ThisRobotTable.java#L239)

```java
    private void setBumperState(boolean state) {
        bumperEntry.setBoolean(state);
        bumperEntryUpdate.setDouble(getTime());
    }
```

If we need this to update as fast as possible, we would put the next block of code here (in the update method):

[2022-Robot/src/main/java/frc/robot/util/ThisRobotTable.java#L155](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/util/ThisRobotTable.java#L155)

Since we don't need this as fast as possible, we'll put it here (in the updateSlow method):

[2022-Robot/src/main/java/frc/robot/util/ThisRobotTable.java#L232](https://github.com/frc-88/2022-Robot/blob/da56f598be8754656b44acec4e3b9b557e98fb27/src/main/java/frc/robot/util/ThisRobotTable.java#L232)

```java
        // bumper
        setBumperState(this.sensors.getBumperState());
```

`sensors.getBumperState` doesn't actually exist, but this would wrap a call to the roboRIO's digital IO pin or something else.

Now when tj2_networktables is running and the roboRIO is connected via networktables, it will publish boolean values to the `/tj2/bumper` topic.

# tj2_networktables_node.py

The source code for this node is here: [tj2_networktables/scripts/tj2_networktables_node.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/scripts/tj2_networktables_node.py)

and is started from this file:
[tj2_networktables/launch/tj2_networktables.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/launch/tj2_networktables.launch)

```xml
        <node name="tj2_networktables_watcher" pkg="tj2_networktables" type="tj2_networktables_node.py" output="screen" required="false">
            <!-- <rosparam file="$(find tj2_networktables)/config/diffyjr_watchers.yaml" command="load" ns=""/> -->
            <rosparam file="$(find tj2_networktables)/config/2022_robot_watchers.yaml" command="load" ns=""/>
            <param name="nt_host" value="$(arg robot_address)"/>
        </node>
```

Features of this node are:
- Get the names of all running nodes and publish them to NT
- Pull a list of node names from a config file and check if they're running or not. Publish results to NT
- Pull a list of topic names from a config file and check their publish rate. Publish results to NT
- Check the status of bag recording
- Check whether Jetson wifi is on or off
- Signal Jetson to turn wifi on or off
- Restart roslaunch service
- Pull requested SmartDashboard paths and publish them to a ROS topic

Add new SmartDashboard logging entries here:

[tj2_networktables/scripts/tj2_networktables_node.py#L112](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_networktables/scripts/tj2_networktables_node.py#L112)

```Python
            self.smart_dashboard_key: {
                "L Drive Speed": 0.0,
                "R Drive Speed": 0.0,
                "L Drive Command Speed": 0.0,
                "R Drive Command Speed": 0.0,
                "Max Drive Speed": 0.0,
            }
```
