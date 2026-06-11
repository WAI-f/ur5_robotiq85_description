# robotiq_85_description

Standalone ROS 2 description package for the Robotiq 2F-85 gripper model extracted from `robot_description`.

## Package Contents

- `urdf/robotiq_85_gripper.urdf.xacro`: reusable gripper macro.
- `urdf/robotiq_85_gripper_standalone.urdf.xacro`: standalone model attached to `world`.
- `urdf/robotiq_85_gripper.transmission.xacro`: original transmission/mimic Gazebo plugin macro.
- `meshes/visual` and `meshes/collision`: Robotiq 85 meshes only.
- `rviz/display.rviz`: default RViz display configuration used by `view_gripper.launch.py`.

## Build

```bash
colcon build --packages-select robotiq_85_description --symlink-install
source install/setup.bash
```

## Macro Usage

```xml
<xacro:include filename="$(find robotiq_85_description)/urdf/robotiq_85_gripper.urdf.xacro" />

<xacro:robotiq_85_gripper prefix="" parent="tool0">
  <origin xyz="0 0 0.004" rpy="0 ${-pi/2} ${pi}"/>
</xacro:robotiq_85_gripper>
```

## View in RViz

```bash
ros2 launch robotiq_85_description view_gripper.launch.py
```

The launch file starts `robot_state_publisher`, `joint_state_publisher_gui`, and `rviz2`. RViz loads `rviz/display.rviz` by default.

Launch arguments:

- `model`: path to the URDF/Xacro file. Defaults to `urdf/robotiq_85_gripper_standalone.urdf.xacro`.
- `rviz_config`: path to the RViz config file. Defaults to `rviz/display.rviz`.

Example with a custom RViz config:

```bash
ros2 launch robotiq_85_description view_gripper.launch.py rviz_config:=/path/to/custom.rviz
```
