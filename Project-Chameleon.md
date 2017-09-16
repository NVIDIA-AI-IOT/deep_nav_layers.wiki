## Introduction
Named for its green color and sensitivity to the visual environment, "chameleon" is the name given to the robot we used to apply the segmentation layer presented in this repository. Chameleon uses a segmentation network to process the data from its webcam in order to project grass as an obstacle on the ROS costmap. 

## Software Specifications
Chameleon uses `gscam` to read in from the webcam, then the `caffe_ros` node to run the segmentation network. We simply used an FCNAlexnet architecture trained on the Cityscapes dataset, though there is certainly room for improvement by tuning the model on custom data. For a lot of the debugging, the `output_view` node (also in the caffe_ros repository) came in handy. Of course, chameleon also relies on the segmentation layer plugin running as part of `move_base`.

## Hardware Specifications
Chameleon runs on the NVIDIA Jetson TX2 (which is specifically optimized for deep learning), though it could work with any robot running a ROS navigation stack.