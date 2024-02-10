This package hosts the interface between ROS and YOLOv5 neural net.

![alt text](2022/cargo-demo-2022-05-04_14.52.33.gif "Cargo demo")

Its functions are,

- Pass the RealSense color image to YOLOv5
- Take the returned bounding box coordinates and find the average depth value in the corresponding depth image
- Resolve the identified objects in 3D space relative to the robot's origin
- Publish these coordinates on a ROS topic and visualize the results

These functions manifest in the `rgbd_callback` method in `tj2_yolo/src/tj2_yolo.cpp`

[tj2_yolo/src/tj2_yolo.cpp#L103](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L103)

```C++
void TJ2Yolo::rgbd_callback(const sensor_msgs::ImageConstPtr& color_image, const sensor_msgs::ImageConstPtr& depth_image)
```

Step 1, convert the RealSense color and depth ROS image messages to OpenCV Mat.

[tj2_yolo/src/tj2_yolo.cpp#L117](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L117)

```C++
    cv_bridge::CvImagePtr color_ptr;
    try {
        color_ptr = cv_bridge::toCvCopy(color_image, sensor_msgs::image_encodings::BGR8);
    }
    catch (cv_bridge::Exception& e)
    {
        ROS_ERROR("Failed to convert color image: %s", e.what());
        return;
    }

    cv_bridge::CvImagePtr depth_ptr;
    try {
        depth_ptr = cv_bridge::toCvCopy(depth_image);  // encoding: passthrough
    }
    catch (cv_bridge::Exception& e)
    {
        ROS_ERROR("Failed to convert depth image: %s", e.what());
        return;
    }

    cv::Mat color_cv_image = color_ptr->image;
    cv::Mat depth_cv_image = depth_ptr->image;

```

Step 2, run the YOLOv5 detector.

[tj2_yolo/src/tj2_yolo.cpp#L150](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L150)

```C++
    auto result = _detector->Run(color_cv_image, _conf_threshold, _iou_threshold);
```

Step 3, find the bounding box in the corresponding depth image.

[tj2_yolo/src/tj2_yolo.cpp#L193](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L193)

```C++
        double z_dist = get_depth_from_detection(depth_cv_image, detection_2d_msg);
```

Step 4, resolve the objects relative to the robot's origin.

[tj2_yolo/src/tj2_yolo.cpp#L195](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L195)

```C++
        tf_detection_pose_to_robot(detection_3d_msg);
```

Step 5, publish these coordinates for further processing and visualization.

[tj2_yolo/src/tj2_yolo.cpp#L199](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L199)

```C++
    _detection_pub.publish(detection_3d_arr_msg);
    _marker_pub.publish(marker_array);
```

The rest of this code is for debugging purposes or converting data to different formats.

# detector.cpp

This class wraps interactions with PyTorch libraries which is what YOLOv5 is built on.
This class was adapted from... somewhere. I can't find the original source. If someone recognizes where this is from, let me know and I'll give proper credit.

Most of this code is mashing the image into a workable format.
It's possible to feed multiple images at once in a "batch" format, but I don't use that functionality.
It may be possible to process multiple camera sources at once with this technique.

A similar class was first tested in Python. That code lives on in other branches like this one [tj2_yolo/scripts/tj2_yolo_node.py](https://github.com/frc-88/tj2_ros/blob/diffyjr/tj2_yolo/scripts/tj2_yolo_node.py).
It does exactly the same things as the C++ version.
We found Python adds ~100..150 milliseconds of delay to each image compared to 50 milliseconds or less with the C++ version.
An important note is the C++ version doesn't accept the same model format as the Python version.
This is notable when tracking fast moving objects.

The C++ version requires the TorchScript format.
This script does the conversion: [dataset_builder/cargo_2022/export.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/dataset_builder/cargo_2022/export.py)

# get_depth_from_detection

This method is the result of a few learnings we had in the development process.
The first is the RealSense camera will label pixels with "infinite" depth (or no measurement) as 0.
So when taking averages, these zeros would drag the resulting distance way closer to the camera.
The second is there is occasionally edge bleed with surrounding objects.
If simply average the pixels in an equivalent oval, you may catch some of the floor in view above or below the object and skew your measurement.

We used OpenCV masks to fix these issues.
Masks in this case tell the `cv::mean` function which pixels we want to count in our average and which we want to ignore.

First we draw a black image indicating we don't want any pixels in the average.
We define a circle within the bounding box defined by YOLOv5 and shrink it by some scaling factor.
This avoids the issue of edge bleed.

[tj2_yolo/src/tj2_yolo.cpp#L252](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L252)

```C++
    radius -= (double)_circle_mask_border_offset_px;
    if (_circle_mask_border_divisor > 0.0) {
        radius /= _circle_mask_border_divisor;
    }
    if (radius < 1.0) {
        radius = 1.0;
    }
    int mask_radius = (int)radius;

    cv::circle(circle_mask, cv::Size(center_x, center_y), mask_radius, cv::Scalar(255, 255, 255), cv::FILLED);
```

To ignore pixels that are zero, we black out the mask in locations where the depth image is zero:

[tj2_yolo/src/tj2_yolo.cpp#L254](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L254)

```C++
    cv::Mat nonzero_mask = (depth_cv_image > 0.0);
```

We pass this mask to `cv::mean` along with the depth image.
In return we get the average value in the white regions of the mask.
This is our measurement for how far away the object is from the camera.

# tf_detection_pose_to_robot

This method uses ROS TF libraries to do the conversion from camera centric coordinates to robot centric coordinates.
[REP-105](https://www.ros.org/reps/rep-0105.html) defines conventions for how TF trees are to be structured.
Check the wiki page for [tj2_description](https://github.com/frc-88/tj2_ros/wiki/tj2_description) for how we structured our robot's TF tree.

Essentially we ask ROS TF for the coordinate transform between the camera's frame and the robot's center.
These frame names happen to be `camera_optical_color_frame` and `base_link`.

To ask, we call `tfBuffer.lookupTransform`

[tj2_yolo/src/tj2_yolo.cpp#L328](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L328)

```C++
        transform_camera_to_target = tfBuffer.lookupTransform(
            _target_frame, detection_3d_msg.header.frame_id,
            detection_3d_msg.header.stamp, ros::Duration(1.0)
        );
```

`_target_frame` is defined as a launch parameter in [tj2_yolo/src/tj2_yolo.cpp#L24](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L24) which is `base_link` by default.
`detection_3d_msg.header.frame_id` is assigned the same frame name as the color image in [tj2_yolo/src/tj2_yolo.cpp#L185](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_yolo/src/tj2_yolo.cpp#L185).

We use `transform_camera_to_target` to convert the coordinates in the color image frame to what they should be the `base_link` frame.
This is a little tricky to wrap your head around.
Imagine we have the camera's center at the origin of our coordinate system.
The camera is tilted at an angle, so that means the whole world would appear tilted.
That's what we see here:

![alt text](2022/tf-camera-demo-2022-05-13_17.30.19.gif "TF camera relative")

If you follow the grid lines, we see that an object that appears in the center of the image has no vertical height.
This tilt is pretty annoying to compensate for when trying to draw a path to the object.
So we convert to the robot's origin to make working with the object's position more intuitive.
This is what the world looks like in a robot centric frame:

![alt text](2022/tf-base-link-demo-2022-05-13_17.31.05.gif "TF robot relative")

The object's position relative to the camera hasn't changed, we just changed the object's origin.
