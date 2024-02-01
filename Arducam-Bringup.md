# Serial assignment

Download this tool on a windows machine: https://www.arducam.com/wp-content/uploads/2023/10/ArducamUVCSerialNumber_Official.zip

Unzip the file and run the ArducamUVCSerialNumber.exe file.

Follow this guide to assign a serial number: https://docs.arducam.com/UVC-Camera/Serial-Number-Tool-Guide/

# Camera calibration

Add the camera to your robot's launch file and replace the serial number fields:

```xml
    <include file="$(find tj2_northstar)/launch/dual_camera.launch">
        <arg name="common_camera_params"
            value="$(find tj2_bringup)/config/$(arg robot)/northstar/ov2311.yaml" />
        <arg name="camera_0_info_url"
            value="package://tj2_data/data/arducam/calibration/UC621_1600x1200.yaml" />
        <arg name="serial_0" value="UC621" />
        <arg name="name_0" value="camera_0" />

        <arg name="camera_1_info_url"
            value="package://tj2_data/data/arducam/calibration/UC622_1600x1200.yaml" />
        <arg name="serial_1" value="UC622" />
        <arg name="name_1" value="camera_1" />
    </include>
```

-   Upload and restart the application.
-   You can find the image topics under `/northstar/camera_0/image_raw` and `/northstar/camera_1/image_raw`

    -   Verify images are being published either from rviz or `rostopic hz <topic>`

-   Enter the dev container locally: `~/tj2_ros/docker/workstation/enter_dev_container`
-   Point ROS master to the robot: `source set_client 10.0.88.44`
-   Run the camera calibration tool: `roslaunch tj2_northstar record_calibration.launch serial:=UC621 name:=camera_0`
    -   To calibrate the second camera, change the `name` argument to `camera_1`
-   Hold the calibration target in front of the camera.
-   In the image view finder, press `s` to save an image.
-   Press `q` to exit
-   Generate the calibration file:

```bash
cd ~/tj2_ros/src/tj2_northstar/scripts
python calibrate.py images/UC621 5 8 0.025
```

-   Move the generated files to the calibration folder. For example
    `mv UC621_1600x1200.yaml ~/tj2_ros/src/tj2_data/data/arducam/calibration/`
-   Repeat for each camera.
