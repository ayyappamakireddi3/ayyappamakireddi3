# Ayyappa Makireddi

**Robotics · 3D perception · Embedded systems**

I write C++ software for ROS 2. My recent work focuses on two questions: where is an object I can see in a camera image, and why do two LiDAR scans of the same room sometimes disagree?

I'm pursuing an M.Sc. in Electrical Systems Engineering at Paderborn University in Germany, specializing in Signals and Information Processing.

**Open to working student (Werkstudent) roles, internships and collaborations** in robotics and embedded software. [Connect on LinkedIn ↗](https://www.linkedin.com/in/ayyappa-makireddi-8a940226b)

## [Finding objects in 3D with SAM3 and LiDAR](https://github.com/ayyappamakireddi3/3D-Object-Detection-using-Camera-LiDAR-Fusion-and-SAM3)

[![Four chairs segmented in a camera image alongside their selected 3D LiDAR points](https://raw.githubusercontent.com/ayyappamakireddi3/3D-Object-Detection-using-Camera-LiDAR-Fusion-and-SAM3/main/docs/images/chairs.png)](https://github.com/ayyappamakireddi3/3D-Object-Detection-using-Camera-LiDAR-Fusion-and-SAM3#experimental-results)

*Four chairs, one camera frame. The points on the right are the LiDAR returns selected by the masks on the left.*

I wanted a separate position for each chair, even when they were side by side. My fusion node projects LiDAR points into the image and groups them by instance mask. It filters each group, then publishes a centroid and a 3D bounding box in the LiDAR frame.

[Source code](https://github.com/ayyappamakireddi3/3D-Object-Detection-using-Camera-LiDAR-Fusion-and-SAM3/tree/main/src) · [More examples](https://github.com/ayyappamakireddi3/3D-Object-Detection-using-Camera-LiDAR-Fusion-and-SAM3#experimental-results) · [Build and launch](https://github.com/ayyappamakireddi3/3D-Object-Detection-using-Camera-LiDAR-Fusion-and-SAM3#build-and-launch)

## [Estimating LiDAR motor delay with ICP](https://github.com/ayyappamakireddi3/ROS2-LiDAR-Motor-Calibration)

When a rotating LiDAR scans past the same edge in opposite directions, a timing offset can make the edge appear twice. I use Iterative Closest Point (ICP) to align the two sweeps, then estimate the delay from the relative roll and the configured motor speed.

One detail matters when reading the logs. The time ICP takes to run is separate from the motor delay. The node reports the latter as `t_offset` in milliseconds.

[Source code](https://github.com/ayyappamakireddi3/ROS2-LiDAR-Motor-Calibration/blob/main/src/laser_motor_calibration_ros2/src/laser_motor_calibration.cpp) · [Before and after alignment](https://github.com/ayyappamakireddi3/ROS2-LiDAR-Motor-Calibration#experimental-results) · [Run the calibration](https://github.com/ayyappamakireddi3/ROS2-LiDAR-Motor-Calibration#installation-and-execution)

## Tools I use

- **Robotics and perception** — ROS 2 Jazzy, OpenCV, Point Cloud Library (PCL), Eigen
- **Development** — C++, Python, Linux, Git, CMake
