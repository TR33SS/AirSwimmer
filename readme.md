# Air swimmer (Ubuntu 24.04, ROS 2 Jazzy, Gazebo Harmonic)

## 1. Install (once)
Install ROS 2 Jazzy following docs.ros.org, then:

    sudo apt install ros-jazzy-desktop ros-jazzy-ros-gz ros-dev-tools

## 2. Build

    mkdir -p ~/swim_ws/src/air_swimmer
    unzip -o ~/Downloads/air_swimmer.zip -d ~/swim_ws/src/air_swimmer
    cd ~/swim_ws
    source /opt/ros/jazzy/setup.bash
    colcon build
    source install/setup.bash

## 3. Run
Terminal 1 (Gazebo, robot, bridge, controller):

    ros2 launch air_swimmer sim.launch.py

Terminal 2 (keyboard; source both setup files first, and keep this window focused):

    ros2 run air_swimmer teleop

Hold a key to move; release it to brake and level out.

| Key | Action |
|---|---|
| W | swim forward |
| A, Left / D, Right | swim and turn |
| Up / Down | swim and climb / dive (case slides back / forward) |
| S, Space | stop now |
| R | reset the fish to home |
| Q | quit |

Braking is a simulation assist: a real air swimmer cannot reverse.
Automatic sequence instead of the keyboard: `ros2 run air_swimmer demo`

## Nodes
| Node | Job |
|---|---|
| air_swimmer_teleop | keys -> /cmd_vel |
| air_swimmer_controller | /cmd_vel -> tail, track and thrust topics |
| ros_gz_bridge | carries topics between ROS and Gazebo |
| robot_state_publisher | URDF and TF |

Sensors out: /air_swimmer/odom, /joint_states. Run without a window: add `headless:=true`.

Rebuild model: `blender -b -P blender/build.py -- air_swimmer_external.blend $PWD` then `python3 blender/make_urdf.py`

## Modelling assumptions
- Thrust is applied by two virtual thrusters at the tail pivot; flapping aerodynamics are not simulated.
- Neutral buoyancy, total mass 78 g. Masses are estimates (top of build.py): weigh your parts.
- Track: arc of radius 1.01 m. Track joint 0 = level, case at x=+0.148 m, travel +/-0.17 m, about -27/+31 deg pitch.
- A 360 deg servo has no position feedback; use the two limit switches to home the case.
- The pushrod is cosmetic (moves with the servo horn, not solved as a linkage).

## Arena and phone remote
The launch loads the arena69 room by default (`arena:=false` for the empty world).

    sudo apt install ros-jazzy-rosbridge-suite
    ros2 launch air_swimmer sim.launch.py phone:=true

On a phone on the same Wi-Fi open `http://<laptop-ip>:8000` (`hostname -I` prints the IP).
Ports 8000 and 9090 have no password: use a network you trust.
