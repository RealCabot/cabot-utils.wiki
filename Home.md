# General Guide on using Cabot

## Preparation

1. Create a catkin workspace somewhere
2. clone some of our repositories [here](https://github.com/RealCabot) to the `/src` folder except the archived ones
3. In the root of your workspace, run `rosdep install --from-paths src --ignore-src -r -y`
4. Configure Lidar according to the Wiki [here](https://github.com/RealCabot/lidar_map/wiki/Lidar-configuration)
5. Configure Kinect package according to README [here](https://github.com/RealCabot/kinect2_tracker)
6. Configure Arduino package according to README [here](https://github.com/RealCabot/arduino_node)
7. Configure GUI: `cd` into `src/awesome_gui` and then follow the README [here](https://github.com/RealCabot/awesome_gui)
8. To eliminate build errors, get [catkin tools](https://catkin-tools.readthedocs.io/en/latest/)
9. Just compile everything: `catkin build`

## Usage

- `roslaunch localizer move_base.launch` to launch all the nodes
- `roslaunch localizer simply_rviz.launch` to see `rviz`
  - Optionally, you can see rviz remotely by following [this README](https://github.com/RealCabot/cabot-utils)
- To see how to use the web-based GUI, refer to the [README here](https://github.com/RealCabot/awesome_gui)

