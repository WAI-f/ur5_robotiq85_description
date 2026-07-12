## 搭建UR5+robotiq2f_85 URDF

### update
1. remove ee_link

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
git clone -b v0.0.2 git@github.com:WAI-f/ur5_robotiq85_description.git
```
2. 编译代码
```
cd ur5_robotiq85_description
colcon build
```

### 可视化
- 激活工作空间的环境变量
```
source install setup.bash
```
- 可视化urdf
```
ros2 launch ur5_robotiq_85_description view_ur5_robotiq_85.launch.py
```
![rviz查看urdf](pic/rviz_view.png)

### 说明
1. ur5 description在官方提供的URDF基础上做了一定的简化
2. robotiq2f_85 description在官方提供的URDF基础上做了一定的简化
3. ur5_robotiq_85_description将ur5、robotiq2f_85连接到一起，并支持可视化