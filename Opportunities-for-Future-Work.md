Since this space is so new, there are many opportunities for future work at the intersection of deep learning and robotics. Below are just a few initial ideas we've had, and we welcome users to create issues with more ideas, or pull requests with more layers to add! If you end up creating something at this intersection (whether from one of our ideas or not), please submit an issue linking to your project so we can feature you in this wiki!

## Segmentation Layer
There are many potential applications of using segmentation data to aid standard navigation systems. Currently the segmentation layer only performs well on obstacles that are on the ground plane because of the lack of depth information, but it could certainly be extended to include depth information. There are a range of obstacles that could then be detected, including:
 - potholes, rocks and other small obstacles (potentially using a segmentation network such as in [this paper](arxiv.org/pdf/1612.06573v1.pdf))
 - water, stairs or cliffs
 - forklift blades
 - grass, dirt or the road (for a sidewalk-driving robot)
 - glass doors/walls
 - chain link fences (where a laser-based approach would fail)

## Object Detection Layer
There are many instances where objects are either not picked up by standard sensors (such as LIDAR), or are not semantic obstacles even if there aren't physically blocking the robot. By converting a 2 or 3D bounding box into a mark on the costmap, these "obstacles" could be avoided. Such obstacles include:
 - caution tape
 - stop signs
 - [obstacles mentioned above]

## 3D Segmentation Layer
Of course, the current segmentation layer is limited to 2D segmentation data, as well as a 2D costmap. There may be a case where a 3D approach is necessary.