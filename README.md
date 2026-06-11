## 搭建UR5+robotiq2f_85 URDF

### 环境配置
1. 系统环境配置
- ubuntu24.04

2. 软件环境配置
- ros2 jazzy
- ros-jazzy-xacro
- ros-jazzy-joint-state-publisher-gui


### 编译
1. 下载当前仓库代码
```
git clone git@github.com:WAI-f/ur5_robotiq85_description.git
```
2. 编译代码
```
cd ur_robotiq_realsense_description
colcon build
```

### 可视化
- 激活工作空间的环境变量
```
source install setup.bash
```
- 可视化urdf
```
ros2 launch ur5_robotiq85_rsd455_description display.launch.py
```
![rviz查看urdf](pic/rviz_view.png)

### 说明
1. ur直接使用的是Universal_Robots_ROS2_Description仓库源码，分支是jazzy，可以根据使用ros2版本做调整
2. robotiq仓库包含多个ros2 packages，但是这里只将robotiq_description包单独拿出来做编译，这个package包含了robotiq urdf的定义
3. realsense仓库也包含多个ros2 package，这里只用了realsense2_description