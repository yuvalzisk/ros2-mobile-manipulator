# ROS 2 Mobile Manipulator

A simulated differential-drive robot with a two-joint arm and a front-facing RGB camera. Drive the base and position each arm joint independently from ROS 2, then compare the commanded motion with joint feedback in RViz.

Built as the final project for *ROS 2 for Beginners – Level 2* using **Ubuntu 24.04**, **ROS 2 Jazzy** and **Gazebo Harmonic**.

## Demo

![Gazebo and the front camera as the robot approaches a capsule and raises its arm](media/demo.gif)

[Download the 14-second recording (MP4)](media/mobile-manipulator.mp4)

The left panel shows the robot in Gazebo. The right panel shows the same motion from the front camera on `/camera/image_raw`. The capsule was placed manually for the recording.

## Run the simulation

Start with ROS 2 Jazzy and its apt repositories configured. These commands use a separate workspace so the two packages do not conflict with other course projects.

```bash
source /opt/ros/jazzy/setup.bash
sudo apt update
sudo apt install git python3-colcon-common-extensions ros-jazzy-ros-gz \
  ros-jazzy-xacro ros-jazzy-robot-state-publisher ros-jazzy-rviz2 \
  ros-jazzy-joint-state-publisher-gui ros-jazzy-rqt-image-view

mkdir -p ~/manipulator_ws/src
cd ~/manipulator_ws
git clone https://github.com/yuvalzisk/ros2-mobile-manipulator.git src/ros2-mobile-manipulator
colcon build --symlink-install
source install/setup.bash
ros2 launch my_robot_bringup my_robot_gazebo.launch.xml
```

Gazebo starts in [demo_world.sdf](my_robot_bringup/worlds/demo_world.sdf) (an empty world with the Sensors system enabled) with the OGRE renderer. RViz opens by default. To run Gazebo alone, append `use_rviz:=false` to the launch command.

**VirtualBox:** If the Gazebo window stays black, stop the launch and try software rendering:

```bash
QT_QPA_PLATFORM=xcb LIBGL_ALWAYS_SOFTWARE=1 \
  ros2 launch my_robot_bringup my_robot_gazebo.launch.xml use_rviz:=false
```

## Try the robot

Keep the simulation running. In a second terminal, load the workspace and send a target angle to each arm joint. Both joints accept **0 to π/2 radians** (0–90°).

```bash
source ~/manipulator_ws/install/setup.bash
ros2 topic pub --once /arm_base_to_forearm std_msgs/msg/Float64 "{data: 0.5}"
ros2 topic pub --once /forearm_to_hand std_msgs/msg/Float64 "{data: 1.0}"
ros2 topic echo /joint_states --once
```

Match each entry in `name` with the same index in `position` to read the measured angle. The feedback includes both arm joints and both drive wheels.

Drive forward at 0.3 m/s, then send a zero velocity command to stop:

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.3}}"
sleep 2
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{}"
```

For the camera feed, run `ros2 run rqt_image_view rqt_image_view` and select `/camera/image_raw`. The camera is configured for 640 × 480 RGB at 20 Hz.

## How the pieces fit together

The [launch file](my_robot_bringup/launch/my_robot_gazebo.launch.xml) expands the [main Xacro model](my_robot_description/urdf/my_robot.urdf.xacro) into URDF. The spawn process reads `/robot_description` from `robot_state_publisher` to create the robot in Gazebo.

```mermaid
flowchart TD
    A["ROS 2 velocity and angle commands"] --> B["ros_gz_bridge"]
    B --> C["Gazebo: drive and arm controllers"]
    C --> D["Simulated robot"]
    D -->|Joint states, base TF and camera images| B
    B -->|/joint_states| E["robot_state_publisher"]
    E -->|Robot transforms and description| F["RViz"]
    B -->|Base transform| F
    B -->|/camera/image_raw| G["rqt_image_view"]
```

| To change… | Edit |
| --- | --- |
| Chassis dimensions and wheel placement | [mobile_base.xacro](my_robot_description/urdf/mobile_base.xacro) |
| Drive geometry and joint feedback | [mobile_base_gazebo.xacro](my_robot_description/urdf/mobile_base_gazebo.xacro) |
| Arm dimensions, limits and controller gains | [arm.xacro](my_robot_description/urdf/arm.xacro) |
| Camera resolution, field of view and update rate | [camera.xacro](my_robot_description/urdf/camera.xacro) |
| ROS and Gazebo topic mappings | [gazebo_bridge.yaml](my_robot_bringup/config/gazebo_bridge.yaml) |

The bridge targets model `my_robot` in world `empty`. If you rename either, update the corresponding Gazebo topic paths. The included `test_world.sdf` references local assets and is not used by the default launch.

## Inspect the model without Gazebo

Stop the simulation first, then run:

```bash
ros2 launch my_robot_description display.launch.xml
```

Use the joint sliders to inspect the wheel and arm motion in RViz. In this mode the sliders supply the joint states instead of Gazebo.
