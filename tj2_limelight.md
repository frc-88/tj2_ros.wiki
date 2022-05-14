This package currently publishes Limelight NetworkTable entries for logging purposes. 
Initially it had a grander purpose of passing the Limelight image through a neural net.

It contains two nodes and several utilities:
- tj2_limelight
- limelight_target_node

tj2_limelight connects to the Limelight via NetworkTables as well as the camera web stream. 
It publishes this data as ROS messages.
The Limelight's image gets published along with camera parameters. 
It's possible to draw a mapping between a pixel in image and real world units if you know the camera's parameters. 
That's what the utilities in this package do under the scripts folder. 
I'll get into these later in this page.

# tj2_limelight

This node is started from this file:

[tj2_limelight/launch/tj2_limelight.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/launch/tj2_limelight.launch)

```xml
        <node pkg="tj2_limelight" type="tj2_limelight" name="tj2_limelight" output="screen" respawn="true">
            <param name="video_url" value="http://10.0.88.11:5802/" />
            <param name="nt_host" value="10.0.88.2" />
            <param name="camera_info_url" value="package://tj2_limelight/config/320x240.yaml" />
            <!-- <param name="camera_info_url" value="package://tj2_limelight/config/960x720.yaml" /> -->
            <param name="frame_id" value="limelight_optical_link" />
            <param name="max_frame_rate" value="15.0" />
            <remap from="camera/image" to="color/image_raw" />
            <param name="publish_video" value="false" />
            <rosparam command="load" file="$(find tj2_limelight)/config/limelight.yaml" />
        </node>
```

The Limelight publishes target information on NetworkTables. 
[Check this doc](https://docs.limelightvision.io/en/latest/networktables_api.html) for the complete Limelight NetworkTables API. 
The roboRIO hosts the NetworkTables server, so we provide the roboRIO's IP address for the `nt_host` parameter.
`10.0.88.1:5802` is the Limelight image stream without any text or target overlays.
We provide this URL to OpenCV's VideoCapture object and it will return images that get published on that URL.

Limelight NetworkTables entries are added here.

[tj2_limelight/src/tj2_limelight.cpp#L48](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/src/tj2_limelight.cpp#L48)

```C++
    _main_tx_entry = nt::GetEntry(_nt, "/limelight/tx");
    _main_ty_entry = nt::GetEntry(_nt, "/limelight/ty");
```

The roboRIO does some math to figure out how far away the target is and what angle it's at relative to the turret.
That data is pushed to SmartDashboard which is really just a subtable under NetworkTables.
This node subscribes to that data here:

[tj2_limelight/src/tj2_limelight.cpp#L50](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/src/tj2_limelight.cpp#L50)

```C++
    _limelight_target_angle_entry = nt::GetEntry(_nt, "/SmartDashboard/Limelight Target Angle");
    _limelight_target_distance_entry = nt::GetEntry(_nt, "/SmartDashboard/Limelight Target Distance");

```

For worlds, we didn't use the Limelight camera images in ROS, so `publish_video` is set to false.
If it were true, the `watchVideoCapture` would check the last time an image was published.
I found the Limelight's video regularly would stop working randomly. 
This is true even with the Limelight's stock web viewer. 
So when no image is received for a certain amount of time, the node exits and relaunches. 
This behavior is defined by the `respawn="true"` parameter in the launch file.

# limelight_target_node

This was not used at worlds.

The goal of this node is to verify if the target the Limelight is looking at is actually the correct target. 
Sometimes, the Limelight will mistake a sunbeam or window as a target. 
I was experimenting with feeding the image to a neural net and deciding which target was valid. We used [jetson_inference](https://github.com/dusty-nv/jetson-inference) and MobileNetV2 to do this.
This was before we had discovered YOLOv5. 
This node is modeled very closely to [tj2_detectnet](https://github.com/frc-88/tj2_ros/tree/main/tj2_detectnet) found in the `main` and `diffyjr` branches.
If work continues in this avenue, this node will be revisited and fixed up.

# Calibration scripts

Under the scripts folder, you'll find various utilities for capturing images and calibrating the camera.
I mentioned previously you can do measurements in real-world units using camera pixel values if you know the camera's parameters.
This utilities help figure out the camera parameters.

Limelight provides the camera parameters for the 960x720 [mode at the bottom of the page](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#output), but not for the 320x240 mode for some reason.
So I had to compute the camera parameters using a script from OpenCV.
[Here's a tutorial from OpenCV on how this is done](https://opencv24-python-tutorials.readthedocs.io/en/stable/py_tutorials/py_calib3d/py_calibration/py_calibration.html).

Here's the process:
- Generate a chessboard pattern and print it out
- Take a bunch of pictures of a chess-like board with squares of a known size
- Run the calibration script on those images
- Copy the camera parameters to a configuration file

To generate the pattern found in the [scripts/chessboard.svg](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/scripts/chessboard.svg) file, I ran the [scripts/gen_pattern.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/scripts/gen_pattern.py) script like so:
```bash
python3 gen_pattern.py -o chessboard.svg -c 6 -r 9 -s 28 -u mm -h 279.4 -w 215.9 -T checkerboard
```

I printed this file ensuring the scaling was 100%. 
I pasted the printed sheet on a piece of cardboard to ensure it wouldn't bend or warp.

To take pictures, I used the [scripts/viewer.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/scripts/viewer.py) file.
This subscribes to the Limelight's web stream and writes images to a local directory on a keyboard button press.
```bash
python3 viewer.py
```
Make sure to keep the chessboard in view, that the chessboard finder correctly draws circles at each of the chessboard squares, and to cover the corners and center of the image.
This was a challenge since the image resolution is so low.

The calibrate script takes these images and generates camera parameters.
```bash
python3 calibrate.py
```
It will automatically generate a file called `320x240.yaml` which is a format ROS prefers when loading parameters.
I moved this file to [tj2_limelight/config/320x240.yaml](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/config/320x240.yaml) and now this file gets loaded when `tj2_limelight` starts.

Now in `limelight_target_node`, I can correlate a pixel value to a ray projected from the camera's center.

[tj2_limelight/src/limelight_target_node.cpp#L236](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_limelight/src/limelight_target_node.cpp#L236)
```C++
    cv::Point3d ray = _camera_model.projectPixelTo3dRay(target_point);

    double z_dist = get_target_z(depth_cv_image, bndbox);

    cv::Point3d center;
    center.x = ray.x * z_dist;
    center.y = ray.y * z_dist;
    center.z = z_dist;
```

If I combine that with the RealSense camera's depth image, I can figure out exactly where the target is in 3D.
