# QSimulationInterfaces

A tool to change the simulation parameters using a GUI interface.
It utilizes https://github.com/ros-simulation/simulation_interfaces to change the simulation parameters.

# Prerequisites

Use simulation_interfaces 2.x and the Qt version used by rviz_common.
The build uses Qt 6 with ROS 2 Lyrical on Ubuntu 26.04 and retains a Qt 5
fallback for older RViz builds. The 2.1 API uses a nested world resource
and explicit pose and twist flags. The 1.x API lacks the world services
used here.

```shell
sudo apt install ros-$ROS_DISTRO-rviz2 ros-$ROS_DISTRO-simulation-interfaces
```

# Building

```shell
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
git clone -b feat/lyrical-qt6 https://github.com/decwest/q_simulation_interfaces.git
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
source install/setup.bash
```

The tool is available in two flavors:

- A standalone GUI application that can be launched as a ROS 2 node:
```shell  
ros2 run q_simulation_interfaces q_simulation_interfaces_standalone
```
- A Rviz 2 panel plugin that can be launched from Rviz 2 by clicking on the `Panels` menu and selecting `Add New Panel...`
  and then selecting `SimulationInterfacesPanel` from 'q_simulation_interfaces' package.

## Checking a state-only simulator

Start one simulator in an isolated ROS domain. Open the panel and check
the selected services on the Services tab before changing state. Automatic
selection works by service type and may pick different simulators when
multiple servers are present.

To restrict discovery to one simulator, add `Service Namespace: /gzserver`
to the `SimulationInterfacesPanel` entry in a saved RViz configuration.
Use an absolute namespace. An empty or omitted value searches all namespaces.

1. Request the simulator features and query its current state.
2. On a paused simulator, select `STATE_PLAYING`, apply it and query again.
3. Return to `STATE_PAUSED` and request `SCOPE_STATE` if supported.
4. Confirm the reset completes without a missing GetEntities warning
   when the simulator does not implement entity management.
5. Select `STATE_STOPPED`, verify the result and close RViz.
