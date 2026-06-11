# ur5_description

Standalone ROS 2 description package for the UR5 arm model extracted from `robot_description`.

## Files

- `urdf/ur5.urdf.xacro`: reusable UR5 arm macro.
- `urdf/ur5_standalone.urdf.xacro`: standalone UR5 model attached to `world`, without Gazebo plugins.
- `urdf/ur5_robot.xacro`: original non-joint-limited wrapper with Gazebo plugin include.
- `urdf/ur5_joint_limited_robot.urdf.xacro`: original joint-limited wrapper with Gazebo plugin include.
- `urdf/ur.transmission.xacro`: original UR arm transmission macro.
- `meshes/visual` and `meshes/collision`: UR5 meshes only.
- `rviz/display.rviz`: default RViz config for `view_ur5.launch.py`.

## Macro Usage

```xml
<xacro:include filename="$(find ur5_description)/urdf/ur5.urdf.xacro" />

<xacro:ur5_robot prefix="" joint_limited="true"/>
```

## View

```bash
ros2 launch ur5_description view_ur5.launch.py
```

By default, this loads `rviz/display.rviz`. To use another RViz config:

```bash
ros2 launch ur5_description view_ur5.launch.py rviz_config:=/absolute/path/to/display.rviz
```
