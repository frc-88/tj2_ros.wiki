This package manages the drivers that connect to the RealSense L515 camera

This is the launch file that kicks everything off:

[tj2_camera/launch/tj2_camera.launch](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_camera/launch/tj2_camera.launch)


It's called from the tj2_bringup package via this line:

[\<include file="$(find tj2_camera)/launch/tj2_camera.launch"/>](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bringup/launch/2022_robot_bringup.launch#L11)

Several nodes are launched in this file:
|Node type|Description
|---|---
|depth_image_proc/point_cloud_xyz|Convert depth image to point cloud
|tj2_depth_converter|Removing noisy pixels from depth image
|pointcloud_to_laserscan_node|Convert a slice of the pointcloud to a laser scan message
|rs_camera|RealSense camera driver

The stuff that's been commented out is functionality that wasn't needed or offloaded to the camera. 
The `register_depth` node shifts pixels in the depth image so they correspond with pixels in the color image. 
The camera does this when the `align_depth` is true.

`downsample_rgb` scales the color image down. 
This reduces bandwidth when viewing the image remotely. 
We didn't need to do this on the field so it was a waste of CPU.

`rotate_rgb` rotates the color image according to a coordinate frame transform. The camera was upside down at one point. 
It was right side up at worlds. Also it never really worked correctly.

The last interesting piece of info is that all the post processing operations are run under the same process. 
Normally nodes launch as their own process. 
This can be taxing on the OS as it decides which of the many processes to run. Some nodes are built as nodelets. 
A nodelet manager is launched and it runs the nodelets associated with it. [Read more about nodelets here](http://wiki.ros.org/nodelet).
