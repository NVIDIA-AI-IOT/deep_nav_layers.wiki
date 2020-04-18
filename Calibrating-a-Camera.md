You can use calculate_homography.cpp to do simple camera calibration. Just edit calibration_points.yml to change the points for your use case. There are also fancier repos for the purpose like https://github.com/tum-phoenix/drive_ros_camera_homography (as mentioned in [issue #1](https://github.com/NVIDIA-AI-IOT/deep_nav_layers/issues/1)).

However, for this project to get the points I just set up my bot, then taped out squares in front of it. Most people will print a checkerboard pattern, but I just used a meter stick and sticky notes because I wanted a pretty large pattern. I then took a picture with the camera and used the display software to mouse over key points in my pattern and record those pixel coordinates.

