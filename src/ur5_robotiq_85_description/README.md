# ur5_robotiq_85_description

ROS 2 description package combining `ur5_description` and `robotiq_85_description`.

The Robotiq 2F-85 gripper is mounted directly to the UR5 `tool0` frame. The original
`robot_description` model's `robotiq_coupler` link, joint, mesh, inertia, Gazebo
properties, and 8 mm coupler height are intentionally omitted.

## Files

- `urdf/ur5_robotiq_85.urdf.xacro`: combined UR5 and Robotiq 2F-85 model.
- `launch/view_ur5_robotiq_85.launch.py`: starts `robot_state_publisher`,
  `joint_state_publisher_gui`, and RViz.
- `rviz/display.rviz`: default RViz config for the combined model.

## View

```bash
ros2 launch ur5_robotiq_85_description view_ur5_robotiq_85.launch.py
```

## Xacro Usage

```xml
<xacro:include filename="$(find ur5_robotiq_85_description)/urdf/ur5_robotiq_85.urdf.xacro" />
```

The default gripper mount is:

```xml
<origin xyz="0 0 0" rpy="0 -1.57079632679 1.57079632679"/>
```

This keeps the gripper orientation equivalent to the original two-joint mounting chain
while removing the coupler link and its 8 mm height.
