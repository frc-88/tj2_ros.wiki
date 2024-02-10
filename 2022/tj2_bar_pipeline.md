This package was not used at worlds.

It implements an OpenCV pipeline that looks for climbing bars in depth images.
The purpose of this node is to find the climbing bars at the end of the match and auto align the climbing hooks.

Here's a demo of this node running on a recording of a week 3 match:

![alt text](2022/bar-demo-2022-05-14_23.17.18.gif "Bar demo")

The top left image shows the color camera on the RealSense. 
Note how lines in blue and red appear as the robot lines up with the bar.
Blue lines indicate the pipeline has find a bar within a valid distance range.
Red lines indicate the bar is outside the valid range.

The bottom left image shows the depth image with some debug information.

The right image shows the bars and depth image drawn in 3D.
Note how the bars identified in blue line up with the depth image point cloud.

Normally OpenCV pipelines run on color or grayscale images.
Here, we're applying a [Hough line transform](https://docs.opencv.org/3.4/d9/db0/tutorial_hough_lines.html) on the RealSense's depth image to find lines.
Using a depth image has the advantage of being able to filter out possible bars that are too far away.

The code for this node can be found here:

[tj2_bar_pipeline/scripts/tj2_bar_pipeline_node.py](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bar_pipeline/scripts/tj2_bar_pipeline_node.py)

If this algorithm ever gets used in a competition, it will be translated to C++ to ease the CPU load on the Jetson.
That work was started here:

[tj2_bar_pipeline/src/tj2_bar_pipeline/tj2_bar_pipeline.cpp](https://github.com/frc-88/tj2_ros/blob/f803708e1cf40d906302e250e8b52effacc9e441/tj2_bar_pipeline/src/tj2_bar_pipeline/tj2_bar_pipeline.cpp)

