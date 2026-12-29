# Air swimmer simulation: complete guide

A helium "air swimmer" fish in ROS 2 Jazzy and Gazebo Harmonic, driven from the keyboard or an Android browser inside the arena69 room.

## Contents
1. How it works
2. Install from zero
3. Get the project and build
4. Run the simulation
5. Keyboard control
6. Android remote
7. Port safety
8. Checks and troubleshooting
9. Backup and restore
10. Code, file by file

## 1. How it works

~~~mermaid
flowchart LR
  K[Keyboard: teleop] -->|/cmd_vel| C[controller]
  P[Android browser] -->|port 9090| RB[rosbridge] -->|/cmd_vel| C
  C -->|tail, track, thrust| B[ros_gz_bridge] --> G[Gazebo]
  G -->|odom, joints, clock| B --> C
~~~

| Motion | How the sim does it |
|---|---|
| Float | Buoyancy equals weight |
| Swim | Tail flaps; a virtual thruster at the tail pushes the fish (flapping air is not simulated) |
| Turn | Tail is biased to one side, plus a side push |
| Climb / dive | Case slides back / forward on the curved track, which tilts the nose while swimming |
| Tail drive | Servo horn, pushrod and tail horn form a pinned linkage, solved in `linkage.py` |
| Gear and rollers | Spin in step with the case (visual only) |
| Stop | Controller brakes using odometry (a real fish cannot do this) |
| Walls | Arena mesh, hidden slabs and a separate collision-only "hull" link on the fish |

## 2. Install from zero

You need **Ubuntu 24.04**. Open a terminal (`Ctrl+Alt+T`). `sudo` asks for your login password, and nothing shows while you type.

**Add the ROS 2 software source** (skip if `/opt/ros/jazzy` already exists):

~~~bash
sudo apt update && sudo apt install -y software-properties-common curl
sudo add-apt-repository universe
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
~~~

**Install ROS 2, Gazebo and rosbridge:**

~~~bash
sudo apt update
sudo apt install -y ros-jazzy-desktop ros-jazzy-ros-gz ros-jazzy-rosbridge-suite ros-dev-tools zip unzip
~~~

`ros-jazzy-ros-gz` brings Gazebo Harmonic and the link between it and ROS. Official instructions: https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html

**Check it:**

~~~bash
source /opt/ros/jazzy/setup.bash
printenv ROS_DISTRO     # jazzy
gz sim --versions
~~~

`source` loads ROS into the current terminal, so every new terminal needs it.

## 3. Get the project and build

Clone your repository, or unzip the download:

~~~bash
mkdir -p ~/fish_ws/src
git clone <YOUR_REPO_URL> ~/fish_ws/src/air_swimmer
# or: unzip air_swimmer_public.zip -d ~/fish_ws/src/air_swimmer
cd ~/fish_ws
source /opt/ros/jazzy/setup.bash
colcon build
source install/setup.bash
~~~

A good build ends with `Summary: 1 package finished`. Rebuild after editing any file.

**Optional short commands** (`swim`, `swimkeys`, `swimstop`), pasted once:

~~~bash
cat >> ~/.bashrc <<'EOF'
fishenv() {
  export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST GZ_IP=127.0.0.1
  source /opt/ros/jazzy/setup.bash
  source ~/fish_ws/install/setup.bash
}
swimkeys() { ( fishenv && ros2 run air_swimmer teleop ); }
swim() {
  echo "Phone: http://$(hostname -I | awk '{print $1}'):8000"
  gnome-terminal -- bash -ic 'swimkeys; exec bash'
  ( fishenv && ros2 launch air_swimmer sim.launch.py phone:=true "$@" )
}
swimstop() {
  pkill -f "gz sim"; pkill -f parameter_bridge; pkill -f rosbridge
  pkill -f "http.server 8000"; pkill -f "lib/air_swimmer"
}
EOF
source ~/.bashrc
~~~

`swim` starts the phone server too; use `swim phone:=false` to leave the ports closed.

Folder layout:

~~~text
fish_ws/src/air_swimmer/
  air_swimmer/   Python nodes      launch/    start-up file
  urdf/          robot model       worlds/    arena and empty room
  meshes/        3D shapes         config/    ROS to Gazebo topics
  web/           phone page        blender/   model generators
~~~

## 4. Run the simulation

~~~bash
export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
export GZ_IP=127.0.0.1
source /opt/ros/jazzy/setup.bash
source ~/fish_ws/install/setup.bash
ros2 launch air_swimmer sim.launch.py
~~~

| Option | Effect |
|---|---|
| `phone:=true` | start the Android remote |
| `arena:=false` | empty world instead of the room |
| `headless:=true` | no Gazebo window |

In Gazebo, right-click `air_swimmer` in the Entity Tree and choose **Move to** to find it. Stop with `Ctrl+C`.

## 5. Keyboard control

In a **second terminal**, run the four setup lines from section 4, then:

~~~bash
ros2 run air_swimmer teleop
~~~

Keep that terminal focused and hold a key.

| Key | Action |
|---|---|
| `W` | swim forward |
| `A` / Left, `D` / Right | swim and turn |
| Up / Down | swim and climb / dive |
| `S`, Space | stop |
| `R` | reset to start |
| `Q` | quit |

Automatic sequence instead: `ros2 run air_swimmer demo`

## 6. Android remote

1. Put phone and laptop on the same Wi-Fi, or use the phone's hotspot.
2. Launch with `ros2 launch air_swimmer sim.launch.py phone:=true`.
3. Get the **laptop's** IP with `hostname -I` (ignore `172.17.x.x`, which is Docker).
4. In the phone's browser open `http://<LAPTOP_IP>:8000`. Include `:8000` and use `http`.
5. Wait for **connected**, then hold a button.

Port 8000 serves the page. Port 9090 carries the button presses; the page connects to it itself.

## 7. Port safety

The remote has no password or encryption. Find the phone's IP (Settings, Wi-Fi, your network), then allow only that phone:

~~~bash
read -p "Phone IP: " PHONE
sudo ufw allow from $PHONE to any port 8000 proto tcp
sudo ufw allow from $PHONE to any port 9090 proto tcp
sudo ufw status
~~~

- Rules that say `Anywhere` for 8000 or 9090 must go: `sudo ufw delete allow 8000/tcp`.
- `Status: active` is required. If you use SSH, run `sudo ufw allow ssh` before `sudo ufw enable`.
- The launch file limits rosbridge to `/cmd_vel` and `/air_swimmer/reset`.
- Use the remote only at home or on your own hotspot, and stop the launch afterwards.
- `1714:1764` rules belong to KDE Connect / GSConnect, not this project.

## 8. Checks and troubleshooting

~~~bash
ros2 node list
ros2 topic echo /cmd_vel
ros2 topic echo --once /air_swimmer/odom
sudo ss -ltnp | grep -E ':(8000|9090)\b'
~~~

| Problem | Fix |
|---|---|
| `Package 'air_swimmer' not found` | build, then `source ~/fish_ws/install/setup.bash` |
| `Address already in use` | find the `pid` with the `ss` command, check it with `ps -fp PID`, then `kill PID` |
| Keys change numbers but fish is still | stop everything; use the same two `export` lines in every terminal |
| Phone page won't open | check `:8000`, laptop IP, phone IP in `ufw`; turn off mobile data and VPN |
| Old fish or odd behaviour | clear leftovers (below) and relaunch |

~~~bash
pkill -f "gz sim"; pkill -f parameter_bridge; pkill -f rosbridge
pkill -f "http.server 8000"; pkill -f "lib/air_swimmer"
~~~

## 9. Backup and restore

~~~bash
cd ~/fish_ws/src
zip -r ~/fish_backup_$(date +%F).zip air_swimmer -x '*__pycache__*'
~~~

Restore with `unzip <BACKUP>.zip -d ~/fish_ws/src`, then build.

### Before publishing

- Set your own name and contact in `package.xml`, and the copyright holder in `LICENSE`.
- The arena was exported from Sweet Home 3D. Check you may redistribute it and any furniture models in it.
- Keep screenshots free of usernames, IP addresses and personal folders.
- A `.blend` file stores folder paths inside compressed data, so a plain text search can miss them.

## 10. Code, file by file

The URDF (`urdf/air_swimmer.urdf`), the arena world and the meshes are generated files. They are in the zip; their generators are listed here.

### Nodes

### `air_swimmer/controller.py`

The brain. `outputs()` turns a command into tail angle, case angle and thrust; `brake()` stops the glide. A 0.5 s watchdog stops the fish if commands cease, and `/air_swimmer/reset` moves it home.

~~~python
"""/cmd_vel -> servos. linear.x: swim 0..1, angular.z: turn -1..1 (+ left), linear.z: climb -1..1 (+ up)."""
import math
import subprocess
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist
from std_msgs.msg import Empty, Float64
from nav_msgs.msg import Odometry
from sensor_msgs.msg import JointState
from . import linkage
from .geometry import R, X0, TRAVEL, SPIN

FREQ = 1.5                      # tail beats per second
AMP = math.radians(20)        # AMP + BIAS stays inside the linkage's reach
BIAS = math.radians(16)
THRUST = 0.004                  # N at full swim; tune against the real fish


def clamp(v, lo, hi):
    return max(lo, min(hi, v))


def brake(vx, yaw_rate):
    """Sim assist (a real air swimmer cannot do this): kill the glide and spin when keys are released."""
    return clamp(-0.05 * vx, -0.006, 0.006), clamp(0.009 * yaw_rate, -0.004, 0.004)


def reset_pose():
    """Put the fish back where it spawned, level and facing +x."""
    req = 'name: "air_swimmer", position: {x: 0, y: 0, z: 1.2}, orientation: {w: 1}'
    subprocess.Popen(['gz', 'service', '-s', '/world/air/set_pose', '--reqtype', 'gz.msgs.Pose',
                      '--reptype', 'gz.msgs.Boolean', '--timeout', '2000', '--req', req],
                     stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)


def outputs(swim, turn, climb, t):
    """Pure function: (tail angle, track angle, forward force, side force)."""
    swim, turn, climb = clamp(swim, 0, 1), clamp(turn, -1, 1), clamp(climb, -1, 1)
    if turn and not swim:
        swim = 0.6              # a turn needs the tail beating
    # +yaw on the joint moves the fin toward -y, which pushes the tail to +y: nose turns right.
    tail = (-BIAS * turn + AMP * math.sin(math.tau * FREQ * t)) if swim else 0.0
    # climbing = case moves back = nose up
    track = math.asin(X0 / R) - math.asin((X0 - TRAVEL * climb) / R)
    fx = THRUST * swim
    # tail at -x: a force toward -y there yaws the nose left (+z)
    fy = -0.0008 * turn
    return tail, track, fx, fy


class Controller(Node):
    def __init__(self):
        super().__init__('air_swimmer_controller')
        self.cmd, self.stamp = Twist(), None
        self.pubs = [self.create_publisher(Float64, f'/air_swimmer/{n}', 10)
                     for n in ('tail', 'track', 'thrust_x', 'thrust_y')]
        self.create_subscription(Twist, '/cmd_vel', self.on_cmd, 10)
        self.create_subscription(Empty, '/air_swimmer/reset', lambda _: reset_pose(), 10)
        self.vx, self.wz = 0.0, 0.0
        self.create_subscription(Odometry, '/air_swimmer/odom', self.on_odom, 10)
        self.drive = {k: self.create_publisher(Float64, f'/air_swimmer/{k}', 10) for k in ('crank', 'rod')}
        self.wheels = {k: self.create_publisher(Float64, f'/air_swimmer/{k}', 10) for k in SPIN}
        self.create_subscription(JointState, '/joint_states', self.on_joints, 10)
        self.create_timer(0.02, self.step)

    def on_joints(self, msg):
        # gear and rollers turn with the case's real speed, so they stop when it stops
        if 'track_joint' in msg.name and msg.velocity:
            speed = msg.velocity[msg.name.index('track_joint')]
            for name, ratio in SPIN.items():
                self.wheels[name].publish(Float64(data=ratio * speed))

    def on_odom(self, msg):
        self.vx, self.wz = msg.twist.twist.linear.x, msg.twist.twist.angular.z

    def on_cmd(self, msg):
        self.cmd, self.stamp = msg, self.get_clock().now()

    def step(self):
        t = self.get_clock().now().nanoseconds * 1e-9
        # stop if the remote goes quiet (phone locked, Wi-Fi dropped)
        if self.stamp and (self.get_clock().now() - self.stamp).nanoseconds > 5e8:
            self.cmd, self.stamp = Twist(), None
        swim, turn, climb = self.cmd.linear.x, self.cmd.angular.z, self.cmd.linear.z
        tail, track, fx, fy = outputs(swim, turn, climb, t)
        if swim <= 0 and not turn:
            fx, fy = brake(self.vx, self.wz)
        for name, angle in zip(('crank', 'rod'), linkage.solve(tail)):
            self.drive[name].publish(Float64(data=angle))
        for pub, v in zip(self.pubs, (tail, track, fx, fy)):
            pub.publish(Float64(data=float(v)))


def main():
    rclpy.init()
    rclpy.spin(Controller())
~~~

### `air_swimmer/geometry.py`

Track radius, level case position and travel, written by the URDF generator.

~~~python
R = 1.01
X0 = 0.14775
TRAVEL = 0.17
SPIN = {'pinion': 148.88235294117646, 'roll_f': -252.12499999999997, 'roll_r': -252.12499999999997}
~~~

### `air_swimmer/linkage.py`

Solves the tail four-bar: for each tail angle, the servo horn and pushrod angles that keep the pins joined.

~~~python
"""Tail drive four-bar: servo horn (8 mm) -> pushrod -> tail horn (12 mm). Lengths in metres."""
import math

SERVO = (-0.5305, 0.0)
TAIL = (-0.570, 0.0)
R_SERVO, R_TAIL = 0.008, 0.012
ROD = math.hypot(TAIL[0] - SERVO[0], R_TAIL - R_SERVO)
ROD_REST = math.atan2(-(R_TAIL - R_SERVO), TAIL[0] - SERVO[0])


def pin(pivot, radius, angle):
    """Horn pin position; angle 0 points to -y."""
    return pivot[0] + radius * math.sin(angle), pivot[1] - radius * math.cos(angle)


def solve(tail):
    """For a tail angle, return (servo horn angle, rod joint angle relative to the horn)."""
    bx, by = pin(TAIL, R_TAIL, tail)

    def error(a):
        ax, ay = pin(SERVO, R_SERVO, a)
        return math.hypot(bx - ax, by - ay) - ROD

    a = math.asin(max(-1, min(1, R_TAIL / R_SERVO * math.sin(tail))))   # first guess
    for _ in range(20):                                                 # Newton iterations
        slope = (error(a + 1e-6) - error(a - 1e-6)) / 2e-6
        if abs(slope) < 1e-9:
            break
        a -= max(-0.2, min(0.2, error(a) / slope))
    ax, ay = pin(SERVO, R_SERVO, a)
    turn = math.atan2(by - ay, bx - ax) - ROD_REST
    turn = math.atan2(math.sin(turn), math.cos(turn))
    return a, turn - a
~~~

### `air_swimmer/teleop.py`

Reads raw terminal keys. A key stays active only while it auto-repeats, giving hold-to-move. It goes quiet when idle so it does not override the phone.

~~~python
"""Keyboard control: publishes /cmd_vel. Run in its own terminal."""
import os
import select
import sys
import termios
import time
import tty

import rclpy
from geometry_msgs.msg import Twist
from std_msgs.msg import Empty

HELP = """
  HOLD a key to move, let go to stop and level out.
  W  swim forward
  A / LEFT   turn left        D / RIGHT  turn right
  UP   swim and climb         DOWN  swim and dive
  S / SPACE  stop now         R  reset fish to home     Q  quit
"""
KEYS = {'\x1b[A': 'UP', '\x1b[B': 'DOWN', '\x1b[C': 'RIGHT', '\x1b[D': 'LEFT'}
HOLD = 0.6           # s; longer than the keyboard's auto-repeat delay


def parse(data):
    """Split raw terminal bytes into key names."""
    out, i = [], 0
    while i < len(data):
        if data[i:i + 3] in KEYS:
            out.append(KEYS[data[i:i + 3]])
            i += 3
        else:
            out.append(data[i].upper())
            i += 1
    return out


def apply_key(state, key, now):
    """Each movement key stays active only while it keeps repeating."""
    until = now + HOLD
    if key == 'W':
        state.update(swim=until, turn=0.0, climb=0.0)
    elif key in ('A', 'LEFT', 'D', 'RIGHT'):
        state.update(swim=until, climb=0.0, turn=1.0 if key in ('A', 'LEFT') else -1.0, turn_until=until)
    elif key in ('UP', 'DOWN'):
        state.update(swim=until, turn=0.0, climb=1.0 if key == 'UP' else -1.0, climb_until=until)
    elif key in ('S', ' ', 'R'):
        state.update(swim=0.0, turn=0.0, climb=0.0, turn_until=0.0, climb_until=0.0)


def command(state, now):
    """(swim, turn, climb) to publish."""
    return (1.0 if now < state['swim'] else 0.0,
            state['turn'] if now < state['turn_until'] else 0.0,
            state['climb'] if now < state['climb_until'] else 0.0)


def main():
    if not sys.stdin.isatty():
        sys.exit('teleop needs a real terminal: use ros2 run, not a launch file')
    rclpy.init()
    node = rclpy.create_node('air_swimmer_teleop')
    pub = node.create_publisher(Twist, '/cmd_vel', 10)
    reset = node.create_publisher(Empty, '/air_swimmer/reset', 10)
    zeros = 0       # stay quiet when idle so the phone remote is not overridden
    state = {'swim': 0.0, 'turn': 0.0, 'climb': 0.0, 'turn_until': 0.0, 'climb_until': 0.0}
    fd = sys.stdin.fileno()
    old = termios.tcgetattr(fd)
    print(HELP)
    try:
        tty.setcbreak(fd)
        while rclpy.ok():
            if select.select([fd], [], [], 0.05)[0]:
                keys = parse(os.read(fd, 64).decode(errors='ignore'))
                if 'Q' in keys:
                    break
                for k in keys:
                    apply_key(state, k, time.monotonic())
                    if k == 'R':
                        reset.publish(Empty())
            swim, turn, climb = command(state, time.monotonic())
            msg = Twist()
            msg.linear.x, msg.angular.z, msg.linear.z = swim, turn, climb
            zeros = 0 if (swim or turn or climb) else zeros + 1
            if zeros <= 5:
                pub.publish(msg)
            print(f"\rswim {swim:.0f}  turn {turn:+.0f}  climb {climb:+.0f}   ", end='', flush=True)
    except KeyboardInterrupt:
        pass
    finally:
        termios.tcsetattr(fd, termios.TCSADRAIN, old)
        if rclpy.ok():
            pub.publish(Twist())
        print()
~~~

### `air_swimmer/demo.py`

Publishes the forward, left, right, up, down sequence.

~~~python
"""Plays the sequence from wish.svg: forward, left, forward, right, forward, up, forward, down."""
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

STEPS = [('FORWARD', 1, 0, 0), ('LEFT', 1, 1, 0), ('FORWARD', 1, 0, 0), ('RIGHT', 1, -1, 0),
         ('FORWARD', 1, 0, 0), ('UP', 1, 0, 1), ('FORWARD', 1, 0, 0), ('DOWN', 1, 0, -1)]


class Demo(Node):
    def __init__(self):
        super().__init__('air_swimmer_demo')
        self.pub = self.create_publisher(Twist, '/cmd_vel', 10)
        self.i, self.ticks = 0, 0
        self.create_timer(0.1, self.step)

    def step(self):
        name, x, turn, climb = STEPS[self.i]
        if self.ticks == 0:
            self.get_logger().info(name)
        msg = Twist()
        msg.linear.x, msg.angular.z, msg.linear.z = float(x), float(turn), float(climb)
        self.pub.publish(msg)
        self.ticks += 1
        if self.ticks >= 60:                       # 6 s per step
            self.ticks, self.i = 0, (self.i + 1) % len(STEPS)


def main():
    rclpy.init()
    rclpy.spin(Demo())
~~~

### Starting and connecting

### `launch/sim.launch.py`

Starts Gazebo, spawns the fish, and starts the bridge, controller and (with `phone:=true`) rosbridge and the web server. It limits rosbridge to drive and reset.

~~~python
import os
from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import (IncludeLaunchDescription, AppendEnvironmentVariable, DeclareLaunchArgument,
                            ExecuteProcess)
from launch.conditions import IfCondition
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PythonExpression
from launch_ros.actions import Node


def generate_launch_description():
    share = get_package_share_directory('air_swimmer')
    urdf_file = os.path.join(share, 'urdf', 'air_swimmer.urdf')
    urdf = open(urdf_file).read()
    gz = os.path.join(get_package_share_directory('ros_gz_sim'), 'launch', 'gz_sim.launch.py')
    world = PythonExpression(["'", os.path.join(share, 'worlds', ''), "' + ('arena.sdf' if '",
                              LaunchConfiguration('arena'), "' == 'true' else 'air.sdf')"])
    flags = PythonExpression(["'-r -s ' if '", LaunchConfiguration('headless'), "' == 'true' else '-r '"])
    phone = IfCondition(LaunchConfiguration('phone'))
    return LaunchDescription([
        DeclareLaunchArgument('headless', default_value='false'),
        DeclareLaunchArgument('arena', default_value='true'),
        DeclareLaunchArgument('phone', default_value='false'),
        AppendEnvironmentVariable('GZ_SIM_RESOURCE_PATH', os.path.dirname(share)),
        IncludeLaunchDescription(PythonLaunchDescriptionSource(gz), launch_arguments={
            'gz_args': [flags, world]}.items()),
        Node(package='robot_state_publisher', executable='robot_state_publisher',
             parameters=[{'robot_description': urdf, 'use_sim_time': True}]),
        Node(package='ros_gz_sim', executable='create',
             arguments=['-world', 'air', '-file', urdf_file, '-name', 'air_swimmer', '-z', '1.2']),
        Node(package='ros_gz_bridge', executable='parameter_bridge',
             parameters=[{'config_file': os.path.join(share, 'config', 'bridge.yaml')}]),
        Node(package='air_swimmer', executable='controller', parameters=[{'use_sim_time': True}]),
        # phone remote: rosbridge for the data, a tiny web server for the page
        Node(package='rosbridge_server', executable='rosbridge_websocket', parameters=[{'port': 9090, 'topics_glob': '[/cmd_vel, /air_swimmer/reset]',
                                     'services_glob': '[]', 'params_glob': '[]'}],
             condition=phone),
        ExecuteProcess(cmd=['python3', '-m', 'http.server', '8000', '--directory', os.path.join(share, 'web')],
                       condition=phone),
    ])
~~~

### `config/bridge.yaml`

Which topics cross between ROS and Gazebo, and in which direction.

~~~yaml
- {ros_topic_name: /clock, gz_topic_name: /clock, ros_type_name: rosgraph_msgs/msg/Clock, gz_type_name: gz.msgs.Clock, direction: GZ_TO_ROS}
- {ros_topic_name: /air_swimmer/tail, gz_topic_name: /air_swimmer/tail, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /air_swimmer/track, gz_topic_name: /air_swimmer/track, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /air_swimmer/thrust_x, gz_topic_name: /model/air_swimmer/joint/thrust_x_joint/cmd_thrust, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /air_swimmer/thrust_y, gz_topic_name: /model/air_swimmer/joint/thrust_y_joint/cmd_thrust, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /joint_states, gz_topic_name: /air_swimmer/joint_states, ros_type_name: sensor_msgs/msg/JointState, gz_type_name: gz.msgs.Model, direction: GZ_TO_ROS}
- {ros_topic_name: /air_swimmer/odom, gz_topic_name: /air_swimmer/odom, ros_type_name: nav_msgs/msg/Odometry, gz_type_name: gz.msgs.Odometry, direction: GZ_TO_ROS}
- {ros_topic_name: /air_swimmer/pinion, gz_topic_name: /air_swimmer/pinion, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /air_swimmer/roll_f, gz_topic_name: /air_swimmer/roll_f, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /air_swimmer/roll_r, gz_topic_name: /air_swimmer/roll_r, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /air_swimmer/crank, gz_topic_name: /air_swimmer/crank, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
- {ros_topic_name: /air_swimmer/rod, gz_topic_name: /air_swimmer/rod, ros_type_name: std_msgs/msg/Float64, gz_type_name: gz.msgs.Double, direction: ROS_TO_GZ}
~~~

### `web/index.html`

The phone remote. It speaks the rosbridge JSON protocol over a WebSocket, so it needs no library.

~~~html
<!doctype html>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no">
<title>Fish remote</title>
<style>
html,body{margin:0;height:100%;background:#111;color:#eee;font-family:Arial,sans-serif;touch-action:none;user-select:none;-webkit-user-select:none}
body{display:flex;flex-direction:column;gap:10px;padding:12px;box-sizing:border-box}
#s{text-align:center}
#pad{flex:1;display:grid;gap:10px;grid-template-columns:repeat(3,1fr);grid-template-areas:". w u" "a x d" ". n r"}
button{font:bold 22px Arial;border:0;border-radius:14px;background:#333;color:#eee;touch-action:none}
button.on{background:#777}
</style>
<div id="s">connecting…</div>
<div id="pad">
 <button data-k="w" style="grid-area:w">FORWARD</button><button data-k="up" style="grid-area:u">UP</button>
 <button data-k="a" style="grid-area:a">LEFT</button><button data-k="stop" style="grid-area:x">STOP</button>
 <button data-k="d" style="grid-area:d">RIGHT</button><button data-k="down" style="grid-area:n">DOWN</button>
 <button data-k="reset" style="grid-area:r">RESET</button>
</div>
<script>
let ws, zeros = 9;
const held = new Map(), status = document.getElementById('s');
const send = o => ws && ws.readyState === 1 && ws.send(JSON.stringify(o));
function connect() {
  ws = new WebSocket(`ws://${location.hostname}:9090`);
  ws.onopen = () => { status.textContent = 'connected';
    send({op:'advertise', topic:'/cmd_vel', type:'geometry_msgs/msg/Twist'});
    send({op:'advertise', topic:'/air_swimmer/reset', type:'std_msgs/msg/Empty'}); };
  ws.onclose = () => { status.textContent = 'disconnected, retrying…'; setTimeout(connect, 1000); };
}
function publish() {
  const k = new Set(held.values());
  const turn = k.has('a') - k.has('d'), climb = k.has('up') - k.has('down');
  const swim = (k.has('w') || turn || climb) ? 1 : 0;
  zeros = swim ? 0 : zeros + 1;
  if (zeros <= 5) send({op:'publish', topic:'/cmd_vel',
    msg:{linear:{x:swim, y:0, z:climb}, angular:{x:0, y:0, z:turn}}});
}
for (const b of document.querySelectorAll('button')) {
  const up = e => { held.delete(e.pointerId); b.classList.remove('on'); publish(); };
  b.onpointerdown = e => {
    e.preventDefault(); b.setPointerCapture(e.pointerId); b.classList.add('on');
    if (b.dataset.k === 'reset') { held.clear(); send({op:'publish', topic:'/air_swimmer/reset', msg:{}}); }
    else if (b.dataset.k === 'stop') { held.clear(); zeros = 0; }
    else held.set(e.pointerId, b.dataset.k);
    publish();
  };
  b.onpointerup = b.onpointercancel = up;
}
document.addEventListener('visibilitychange', () => { held.clear(); publish(); });
setInterval(publish, 100);
connect();
</script>
~~~

### World and model

### `worlds/air.sdf`

Empty world with physics and buoyancy. `<enable>` gives lift to the body link only.

~~~xml
<?xml version="1.0"?>
<sdf version="1.9"><world name="air">
  <physics name="p" type="ode"><max_step_size>0.002</max_step_size><real_time_factor>1</real_time_factor></physics>
  <plugin filename="gz-sim-physics-system" name="gz::sim::systems::Physics"/>
  <plugin filename="gz-sim-user-commands-system" name="gz::sim::systems::UserCommands"/>
  <plugin filename="gz-sim-scene-broadcaster-system" name="gz::sim::systems::SceneBroadcaster"/>
  <plugin filename="gz-sim-buoyancy-system" name="gz::sim::systems::Buoyancy">
    <uniform_fluid_density>1.225</uniform_fluid_density><enable>air_swimmer::base_link</enable></plugin>
  <light type="directional" name="sun"><direction>-0.4 0.2 -0.9</direction><diffuse>0.9 0.9 0.9 1</diffuse></light>
  <model name="floor"><static>true</static><link name="l">
    <collision name="c"><geometry><plane><normal>0 0 1</normal><size>20 20</size></plane></geometry></collision>
    <visual name="v"><geometry><plane><normal>0 0 1</normal><size>20 20</size></plane></geometry>
      <material><diffuse>0.5 0.5 0.5 1</diffuse></material></visual></link></model>
</world></sdf>
~~~

### `blender/make_arena.py`

Builds `worlds/arena.sdf` from the empty world: your arena69 mesh plus thick hidden floor, ceiling and wall slabs.

~~~python
"""Writes worlds/arena.sdf (arena69 room + invisible floor, ceiling and wall slabs)."""
import os
here = os.path.dirname(os.path.abspath(__file__))
base = open(here + '/../worlds/air.sdf').read()

def box(n, x, y, z, sx, sy, sz):
    return (f'<collision name="{n}"><pose>{x} {y} {z} 0 0 0</pose><geometry><box><size>{sx} {sy} {sz}</size></box>'
            '</geometry></collision>')

mesh = '<geometry><mesh><uri>model://air_swimmer/meshes/arena69.obj</uri><scale>0.01 0.01 0.01</scale></mesh></geometry>'
arena = ('  <model name="arena"><static>true</static>'
         '<link name="room"><pose>-8.597 5.0946 0.02 1.5708 0 0</pose>'
         f'<visual name="v">{mesh}<material><ambient>0.45 0.5 0.58 1</ambient><diffuse>0.45 0.5 0.58 1</diffuse></material></visual>'
         f'<collision name="c">{mesh}</collision></link>'
         '<link name="shell">'        # thick slabs just outside the room so nothing tunnels out
         + box('floor', 0, 0, -0.24, 16, 11, 0.5) + box('ceiling', 0, 0, 2.71, 16, 11, 0.5)
         + box('east', 7.82, 0, 1.25, 0.5, 11, 2.5) + box('west', -7.82, 0, 1.25, 0.5, 11, 2.5)
         + box('north', 0, 5.24, 1.25, 16, 0.5, 2.5) + box('south', 0, -5.32, 1.25, 16, 0.5, 2.5)
         + '</link></model>\n')
a = base.index('  <model name="floor">'); b = base.index('</model>', a) + len('</model>')
open(here + '/../worlds/arena.sdf', 'w').write(base[:a] + arena + base[b:])
~~~

### `blender/make_urdf.py`

Builds the robot description: masses, joints, collision hull, buoyancy volume and Gazebo plugins.

~~~python
import json, math, os
here = os.path.dirname(os.path.abspath(__file__)); I = json.load(open(here+'/model.json'))
R, ZC, X0, T = I['R'], I['ZC'], I['X0'], I['TRAVEL']
def inertial(m, xyz, size):
    x, y, z = size; k = m/12
    return (f'<inertial><origin xyz="{xyz[0]:.4f} {xyz[1]:.4f} {xyz[2]:.4f}"/><mass value="{m}"/>'
            f'<inertia ixx="{k*(y*y+z*z):.3e}" iyy="{k*(x*x+z*z):.3e}" izz="{k*(x*x+y*y):.3e}" ixy="0" ixz="0" iyz="0"/></inertial>')
def visuals(link):
    link = 'base' if link == 'base_link' else link
    out = ''
    for fn, col, c in I['visuals'].get(link, []):
        out += (f'<visual><geometry><mesh filename="package://air_swimmer/meshes/{fn}"/></geometry>'
                f'<material name="{col}"><color rgba="{c[0]} {c[1]} {c[2]} {c[3]}"/></material></visual>\n    ')
    return out
def link(n, m, com, size, extra=''):
    return f'  <link name="{n}">\n    {inertial(m, com, size)}\n    {visuals(n)}{extra}\n  </link>\n'
def joint(n, child, xyz, axis, lo=None, hi=None, vel=20, kind='revolute', rpy='0 0 0'):
    lim = f'<limit lower="{lo:.4f}" upper="{hi:.4f}" effort="1" velocity="{vel}"/>' if kind == 'revolute' else ''
    return (f'  <joint name="{n}" type="{kind}"><parent link="base_link"/><child link="{child}"/>'
            f'<origin xyz="{xyz}" rpy="{rpy}"/><axis xyz="{axis}"/>{lim}</joint>\n')

base_m = I['M'] - .030 - .0035 - .0002          # everything not on a moving joint
# fixed parts CoM: envelope, track, tail servo, tail mount
parts = [(.033,0,0), (.006,X0,-.235), (.0037,-.525,-.012), (.002,-.545,0)]
mt = sum(p[0] for p in parts)
com = (sum(m*x for m,x,z in parts)/mt, 0, sum(m*z for m,x,z in parts)/mt)
V = (base_m + .0035 + .0001 + .030 + .0002 + .0001)/1.225                                 # displaced volume for neutral buoyancy
s = (V/(1.0*.35*.5))**(1/3)
box = f'<collision><geometry><box size="{1.0*s:.4f} {.35*s:.4f} {.5*s:.4f}"/></geometry></collision>'
ns = 'air_swimmer'
def ctrl(j, topic):
    return (f'    <plugin filename="gz-sim-joint-position-controller-system" name="gz::sim::systems::JointPositionController">\n'
            f'      <joint_name>{j}</joint_name><topic>{topic}</topic><use_velocity_commands>true</use_velocity_commands>'
            f'<cmd_max>{10 if j.split("_")[0] in ("tail", "crank", "rod") else 0.15}</cmd_max><p_gain>1</p_gain></plugin>\n')
def thrust(j):
    return (f'    <plugin filename="gz-sim-thruster-system" name="gz::sim::systems::Thruster">\n'
            f'      <namespace>{ns}</namespace><joint_name>{j}</joint_name><velocity_control>true</velocity_control><thrust_coefficient>0.01</thrust_coefficient>'
            f'<fluid_density>1.225</fluid_density><propeller_diameter>0.1</propeller_diameter>'
            f'<max_thrust_cmd>0.01</max_thrust_cmd><min_thrust_cmd>-0.01</min_thrust_cmd></plugin>\n')
p0 = math.asin(X0/R); lo = p0 - math.asin((X0+T)/R) - .02; hi = p0 - math.asin((X0-T)/R) + .02   # margin: a joint driven onto its limit sticks

u = '<?xml version="1.0"?>\n<robot name="air_swimmer">\n'
def hit(n, xyz, size):
    return f'<collision name="{n}"><origin xyz="{xyz}"/><geometry><box size="{size}"/></geometry></collision>'
# solid shapes for bumping into walls; buoyancy uses only the first box (see the world file)
solid = (hit('balloon', '0 0 0', '0.9 0.32 0.46') + hit('tail_fin', '-0.86 0 -0.012', '0.56 0.03 1.08')
         + hit('track', f'{X0:.3f} 0 -0.27', '0.45 0.05 0.07'))
u += link('base_link', round(base_m,4), com, (.8,.3,.4), box)
# separate rigid link so the bumper shapes collide but add no lift
u += link('hull', .0001, (0,0,0), (.1,.1,.1), solid)
u += '  <joint name="hull_joint" type="fixed"><parent link="base_link"/><child link="hull"/></joint>\n'
u += '  <gazebo reference="hull_joint"><preserveFixedJoint>true</preserveFixedJoint></gazebo>\n'
u += link('tail', .0035, (-.07,0,0), (.1,.005,.3))
u += link('crank', .00005, (0,0,0), (.05,.05,.05))
u += link('rod', .00005, (0,0,0), (.05,.05,.05))
u += link('case', .0297, (0,0,-R-.025), (.084,.036,.052))
u += link('thrust_x', .0001, (0,0,0), (.1,.1,.1))
u += link('thrust_y', .0001, (0,0,0), (.1,.1,.1))
u += joint('tail_joint', 'tail', '-0.57 0 -0.012', '0 0 1', -.8, .8)
u += joint('crank_joint', 'crank', '-0.5305 0 -0.012', '0 0 1', -1.4, 1.4)
u += ('  <joint name="rod_joint" type="continuous"><parent link="crank"/><child link="rod"/>'
      '<origin xyz="0 -0.008 0"/><axis xyz="0 0 1"/></joint>\n')
u += joint('track_joint', 'case', f'0 0 {ZC}', '0 1 0', rpy=f'0 {-p0:.6f} 0', kind='continuous')   # q=0 is level; no hard limit to jam on
for k, o in I['spin_origin'].items():           # pinion and roller axles, carried by the case
    u += link(k, .0001, (0,0,0), (.05,.05,.05))
    u += (f'  <joint name="{k}_joint" type="continuous"><parent link="case"/><child link="{k}"/>'
          f'<origin xyz="{o[0]:.4f} 0 {o[2]-ZC:.5f}"/><axis xyz="0 1 0"/></joint>\n')
# virtual joints where the tail's push is applied (stands in for flapping aerodynamics)
u += joint('thrust_x_joint', 'thrust_x', '-0.57 0 -0.012', '1 0 0', kind='continuous')
u += joint('thrust_y_joint', 'thrust_y', '-0.57 0 -0.012', '0 1 0', kind='continuous')
u += '  <gazebo>\n' + ctrl('tail_joint','/air_swimmer/tail') + ctrl('crank_joint','/air_swimmer/crank') + ctrl('rod_joint','/air_swimmer/rod') + ctrl('track_joint','/air_swimmer/track')
for k in I['spin']:
    u += (f'    <plugin filename="gz-sim-joint-controller-system" name="gz::sim::systems::JointController">'
          f'<joint_name>{k}_joint</joint_name><topic>/air_swimmer/{k}</topic></plugin>\n')
u += thrust('thrust_x_joint') + thrust('thrust_y_joint')
u += '''    <plugin filename="gz-sim-hydrodynamics-system" name="gz::sim::systems::Hydrodynamics">
      <link_name>base_link</link_name><water_density>1.225</water_density>
      <xU>-0.004</xU><yV>-0.02</yV><zW>-0.03</zW><kP>-0.005</kP><mQ>-0.02</mQ><nR>-0.002</nR>
      <xUabsU>-0.015</xUabsU><yVabsV>-0.1</yVabsV><zWabsW>-0.15</zWabsW>
    </plugin>
    <plugin filename="gz-sim-joint-state-publisher-system" name="gz::sim::systems::JointStatePublisher">
      <topic>/air_swimmer/joint_states</topic></plugin>
    <plugin filename="gz-sim-odometry-publisher-system" name="gz::sim::systems::OdometryPublisher">
      <odom_topic>/air_swimmer/odom</odom_topic><dimensions>3</dimensions></plugin>
  </gazebo>
</robot>
'''
open(here+'/../urdf/air_swimmer.urdf','w').write(u)
# constants the controller needs
open(here+'/../air_swimmer/geometry.py','w').write(f'R = {R}\nX0 = {X0:.5f}\nTRAVEL = {T}\nSPIN = {I["spin"]}\n')
~~~

### `blender/build.py`

Blender script that turns your external fish model into the track, moving case, electronics and meshes. Needed only to change the model:

~~~bash
cd ~/fish_ws/src/air_swimmer
blender -b -P blender/build.py -- <PATH_TO>/air_swimmer_external.blend $PWD
python3 blender/make_urdf.py
python3 blender/make_arena.py
~~~

~~~python
"""Rebuild the air swimmer: run with  blender -b -P build.py -- external.blend pkg_dir"""
import bpy, bmesh, math, sys, json
from mathutils import Vector, Matrix
src, pkg = sys.argv[-2], sys.argv[-1]
bpy.ops.wm.open_mainfile(filepath=src)
S = bpy.context.scene
A, B, C = .5, .175, .25            # balloon semi-axes
R, ZC = 1.01, .75                  # track arc radius, arc centre height
TAIL_P = Vector((-.57, 0, -.012))  # tail pivot (from external model)
CRANK_P = Vector((-.5305, 0, -.012))

# ---- mass budget: (kg, x, z)
FIXED = {'envelope': (.033, 0, 0), 'track': (.006, .14, -.235), 'tail_servo': (.0037, -.525, -.012),
         'tail_mount': (.002, -.545, 0)}
TAIL = (.0035, -.64, -.012); CASE_M = .030
moment = sum(m*x for m, x, z in FIXED.values()) + TAIL[0]*TAIL[1]
X0 = -moment/CASE_M                # case position that trims the fish level
TRAVEL = .17
def arc_z(x): return ZC - math.sqrt(R*R - x*x)
def phi(x): return math.asin(x/R)

def evaluated(o):
    d = bpy.context.evaluated_depsgraph_get()
    me = bpy.data.meshes.new_from_object(o.evaluated_get(d), depsgraph=d)
    me.transform(o.matrix_world); return me
S.frame_set(1)
keep = {'Sphere':('base','orange'), 'Circle':('base','fin'),
        'Mount':('base','grey'), 'Servo':('base','blue'), 'Crank':('crank','white'),
        'Pushrod':('rod','metal'), 'TailClamp':('tail','grey'), 'TailShaft':('tail','metal'),
        'Plane':('tail','fin')}
meshes = {k: evaluated(bpy.data.objects[k]) for k in keep}
for o in list(bpy.data.objects): bpy.data.objects.remove(o, do_unlink=True)

def rounded_fin(me, r=.05, seg=8):
    """Rebuild a flat XZ fin from its outline with every corner rounded."""
    bm = bmesh.new(); bm.from_mesh(me)
    bmesh.ops.remove_doubles(bm, verts=bm.verts, dist=1e-5)
    edges = [e for e in bm.edges if len(e.link_faces) == 1]
    nxt = {}
    for e in edges:
        a, b = e.verts
        nxt.setdefault(a, []).append(b); nxt.setdefault(b, []).append(a)
    start = edges[0].verts[0]; loop = [start]; prev = None; cur = start
    while True:
        step = next(v for v in nxt[cur] if v is not prev)
        if step is start: break
        loop.append(step); prev, cur = cur, step
    pts = [v.co.copy() for v in loop]; bm.free()
    pts = [p for i, p in enumerate(pts)                      # drop straight-line points
           if (p - pts[i-1]).normalized().dot((pts[(i+1) % len(pts)] - p).normalized()) < .999]
    i = 0
    while i < len(pts):                # merge tiny chamfer edges into one sharp corner
        a, b, c, d = (pts[(i+k-1) % len(pts)] for k in range(4))
        u, v = b - a, d - c
        den = u.x*v.z - u.z*v.x
        if (c - b).length < .05 and abs(den) > 1e-9:
            t = ((c.x-a.x)*v.z - (c.z-a.z)*v.x)/den
            j = (i+1) % len(pts)
            pts[i] = a + u*t; del pts[j]; i = 0
        else:
            i += 1
    out = []
    for i, p in enumerate(pts):
        u, v = pts[i-1] - p, pts[(i+1) % len(pts)] - p
        a = p + u.normalized()*min(r, u.length*.45); b = p + v.normalized()*min(r, v.length*.45)
        out += [a.lerp(p, t).lerp(p.lerp(b, t), t) for t in (k/seg for k in range(seg+1))]
    bm = bmesh.new(); bm.faces.new([bm.verts.new(c) for c in out])
    new = bpy.data.meshes.new('fin'); bm.to_mesh(new); bm.free(); return new
for n in ('Plane', 'Circle'): meshes[n] = rounded_fin(meshes[n])

COL = {'orange':(1,.55,.05,1), 'fin':(1,.25,.01,1), 'grey':(.45,.45,.47,1), 'blue':(.03,.2,.75,1),
       'white':(.9,.9,.9,1), 'black':(.01,.01,.01,1), 'metal':(.6,.6,.65,1), 'red':(.7,.02,.02,1),
       'silver':(.55,.6,.7,1), 'green':(.02,.3,.08,1), 'case':(.15,.16,.18,.35), 'wood':(.55,.33,.12,1)}
COL.update({'orange': (0.809, 0.809, 0.815, 1.0), 'fin': (0.68, 0.68, 0.687, 1.0), 'grey': (0.601, 0.601, 0.61, 1.0), 'blue': (0.437, 0.437, 0.449, 1.0), 'white': (0.827, 0.827, 0.832, 1.0), 'metal': (0.461, 0.461, 0.473, 1.0), 'case': (0.424, 0.424, 0.437, 0.35), 'wood': (0.566, 0.566, 0.575, 1.0), 'black': (0.221, 0.221, 0.248, 1.0), 'red': (0.506, 0.506, 0.517, 1.0), 'silver': (0.735, 0.735, 0.742, 1.0), 'green': (0.527, 0.527, 0.537, 1.0)})   # greys from the reference .blend
MAT = {}
for n, c in COL.items():
    m = bpy.data.materials.new(n); m.diffuse_color = c; m.use_nodes = True
    p = m.node_tree.nodes['Principled BSDF']; p.inputs['Base Color'].default_value = c
    p.inputs['Alpha'].default_value = c[3]; MAT[n] = m
parts = {}   # (link, colour) -> objects
def add(name, me, link, col):
    o = bpy.data.objects.new(name, me); S.collection.objects.link(o)
    me.materials.clear(); me.materials.append(MAT[col]); o.color = COL[col]
    parts.setdefault((link, col), []).append(o); return o
for n, (l, c) in keep.items():
    o = add({'Sphere':'Balloon','Plane':'TailFin','Servo':'TailServo'}.get(n, n), meshes[n], l, c)
    if n in ('Plane','Circle'):
        s = o.modifiers.new('t', 'SOLIDIFY'); s.thickness = .001

def box(name, size, loc, link, col, roty=0):
    bm = bmesh.new(); bmesh.ops.create_cube(bm, size=1)
    bmesh.ops.scale(bm, vec=size, verts=bm.verts)
    bm.transform(Matrix.Translation(loc) @ Matrix.Rotation(roty, 4, 'Y'))
    me = bpy.data.meshes.new(name); bm.to_mesh(me); bm.free(); return add(name, me, link, col)
def cyl(name, r, h, loc, link, col, axis='Y', seg=24):
    bm = bmesh.new(); bmesh.ops.create_cone(bm, cap_ends=True, segments=seg, radius1=r, radius2=r, depth=h)
    rot = {'X':Matrix.Rotation(math.pi/2,4,'Y'), 'Y':Matrix.Rotation(math.pi/2,4,'X'), 'Z':Matrix()}[axis]
    bm.transform(Matrix.Translation(loc) @ rot)
    me = bpy.data.meshes.new(name); bm.to_mesh(me); bm.free(); return add(name, me, link, col)
def wire(name, pts, col, link='base', r=.0006):
    cu = bpy.data.curves.new(name, 'CURVE'); cu.dimensions = '3D'; cu.bevel_depth = r
    sp = cu.splines.new('POLY'); sp.points.add(len(pts)-1)
    for p, v in zip(sp.points, pts): p.co = (*v, 1)
    t = bpy.data.objects.new(name+'_c', cu); S.collection.objects.link(t)
    d = bpy.context.evaluated_depsgraph_get()
    me = bpy.data.meshes.new_from_object(t.evaluated_get(d)); bpy.data.objects.remove(t)
    return add(name, me, link, col)

# ---- curved track fixed under the belly: rail + rack teeth + hangers
x_lo, x_hi = X0 - TRAVEL - .05, X0 + TRAVEL + .05
N = 48
for i in range(N):
    x = x_lo + (x_hi - x_lo)*(i+.5)/N
    box(f'Rail{i}', (1.04*(x_hi-x_lo)/N, .012, .003), (x, 0, arc_z(x)), 'base', 'wood', -phi(x))
for i in range(int((x_hi-x_lo)/.006)):
    x = x_lo + .006*i + .003
    box(f'Tooth{i}', (.003, .006, .002), (x, 0, arc_z(x)-.0024), 'base', 'wood', -phi(x))
for i, x in enumerate((x_lo+.004, x_hi-.004)):
    top = -C*math.sqrt(1-(x/A)**2); z = arc_z(x)
    box(f'Hanger{i}', (.004, .006, top - z), (x, 0, (top+z)/2), 'base', 'white')
    box(f'Saddle{i}', (.03, .04, .0015), (x, 0, top), 'base', 'white', -math.atan(C*x/(A*A*math.sqrt(1-(x/A)**2))))
for i, x in enumerate((x_lo, x_hi)):
    box(f'EndStop{i}', (.004, .02, .012), (x, 0, arc_z(x)-.003), 'base', 'red', -phi(x))

for side in (-1, 1):                               # eyes
    y = side*B*math.sqrt(1-(.34/A)**2 - (.05/C)**2)
    cyl(f'Eye{side}', .032, .004, (.34, y, .05), 'base', 'white')
    cyl(f'Pupil{side}', .018, .004, (.348, y+side*.003, .048), 'base', 'black')

# ---- moving case (modelled at x=0, bottom of the arc) holding all the carriage weight
z = arc_z(0)
for side in (-1, 1):
    box(f'CaseWall{side}', (.084, .0015, .052), (0, side*.018, z-.022), 'case', 'case')
    for x in (-.028, .028):                      # rollers riding on top of the rail
        rl = 'roll_f' if x > 0 else 'roll_r'
        cyl(f'Roller{x}_{side}', .004, .004, (x, side*.0045, z+.0055), rl, 'black')
        box(f'Spoke{x}_{side}', (.0065, .0005, .0014), (x, side*.0067, z+.0055), rl, 'white')   # shows the spin
        box(f'RollerArm{x}_{side}', (.006, .008, .006), (x, side*.0135, z+.0055), 'case', 'grey')
for x in (-.042, .042): box(f'CaseEnd{x}', (.0015, .036, .044), (x, 0, z-.026), 'case', 'case')
box('CaseFloor', (.084, .036, .0015), (0, 0, z-.048), 'case', 'case')
cyl('Pinion', .006, .006, (0, 0, z-.0094), 'pinion', 'white', seg=16)
box('PinionMark', (.008, .0005, .0016), (0, -.0033, z-.0094), 'pinion', 'black')
for k in range(16):
    a = k*math.tau/16
    box(f'PinionTooth{k}', (.0016, .006, .0016), (.0064*math.cos(a), 0, z-.0094+.0064*math.sin(a)), 'pinion', 'white')
box('TrackServo_360', (.023, .012, .022), (.006, .008, z-.014), 'case', 'blue')
box('TrackServoEars', (.032, .012, .0025), (.006, .008, z-.008), 'case', 'blue')
box('ESP32_C3', (.023, .018, .002), (-.027, 0, z-.031), 'case', 'green')
box('ESP32_shield', (.010, .010, .002), (-.030, 0, z-.029), 'case', 'metal')
box('USB_C', (.007, .009, .0032), (-.0385, 0, z-.0285), 'case', 'metal')
box('LiPo_1S_300mAh', (.040, .025, .007), (.004, -.002, z-.0435), 'case', 'silver')
cyl('Capacitor_470uF', .004, .011, (.033, -.008, z-.038), 'case', 'black', 'Z')
box('PowerSwitch', (.009, .004, .005), (.040, .010, z-.040), 'case', 'black')
for x in (-.0445, .0445): box(f'LimitSwitch{x}', (.005, .012, .006), (x, .006, z-.004), 'case', 'red')
wire('BattPlus', [(.024,-.006,z-.043),(.040,.010,z-.040),(.033,-.008,z-.033),(-.018,-.006,z-.031)], 'red', 'case')
wire('BattMinus', [(.024,.004,z-.043),(.030,-.008,z-.032),(-.018,.006,z-.031)], 'black', 'case')
wire('ServoSignal', [(-.02,.008,z-.031),(-.006,.012,z-.024),(.006,.012,z-.022)], 'white', 'case')
# tail servo cable: along the belly from the tail to the middle of the track
belly = [(x, .012, -C*math.sqrt(1-(x/A)**2)-.002) for x in (-.49,-.42,-.32,-.22,x_lo+.02)]
wire('TailCable', [(-.525,.006,-.012)] + belly, 'black')

# ---- export one STL per link and colour, in that link's frame
origin = {'base':Vector(), 'case':Vector((0, 0, ZC)), 'tail':TAIL_P, 'crank':CRANK_P,
          'rod':Vector((-.5305, -.008, -.012)),   # rod pivots on the servo-horn pin
          'pinion':Vector((0, 0, arc_z(0)-.0094)), 'roll_f':Vector((.028, 0, arc_z(0)+.0055)),
          'roll_r':Vector((-.028, 0, arc_z(0)+.0055))}
import importlib.util
spec = importlib.util.spec_from_file_location('linkage', f'{pkg}/air_swimmer/linkage.py')
linkage = importlib.util.module_from_spec(spec); spec.loader.exec_module(linkage)
# turns per radian of track motion (rack and rail radius / wheel radius)
SPIN = {'pinion': (R+.0024)/.0068, 'roll_f': -(R-.0015)/.004, 'roll_r': -(R-.0015)/.004}
visuals = {}
for (link, col), objs in parts.items():
    bpy.ops.object.select_all(action='DESELECT')
    tmp = []
    d = bpy.context.evaluated_depsgraph_get()
    for o in objs:
        me = bpy.data.meshes.new_from_object(o.evaluated_get(d), depsgraph=d)
        me.transform(Matrix.Translation(-origin[link]) @ o.matrix_world)
        t = bpy.data.objects.new('tmp', me); S.collection.objects.link(t); t.select_set(True); tmp.append(t)
    fn = f'{link}_{col}.obj'
    bpy.ops.wm.obj_export(filepath=f'{pkg}/meshes/{fn}', export_selected_objects=True, forward_axis='Y',
                          up_axis='Z', export_materials=True, export_triangulated_mesh=True)
    for t in tmp: bpy.data.objects.remove(t)
    visuals.setdefault(link, []).append((fn, col, COL[col]))

# ---- pitch at each end of travel (static equilibrium: CoM hangs below the buoyancy centre)
M = sum(v[0] for v in FIXED.values()) + TAIL[0] + CASE_M
def pitch(x):
    mx = sum(m*px for m, px, pz in FIXED.values()) + TAIL[0]*TAIL[1] + CASE_M*x
    mz = sum(m*pz for m, px, pz in FIXED.values()) + TAIL[0]*TAIL[2] + CASE_M*(arc_z(x)-.025)
    return math.degrees(math.atan2(mx, -mz))   # + = nose down
info = dict(R=R, ZC=ZC, X0=X0, TRAVEL=TRAVEL, M=M, visuals=visuals,
            pitch_front=pitch(X0+TRAVEL), pitch_back=pitch(X0-TRAVEL), pitch_trim=pitch(X0))
info.update(spin=SPIN, spin_origin={k: list(origin[k]) for k in SPIN})
json.dump(info, open(f'{pkg}/blender/model.json','w'), indent=1)
print('INFO', {k:v for k,v in info.items() if k!='visuals'})

# ---- animated .blend following the sequence in wish.svg
def empty(n, loc):
    e = bpy.data.objects.new(n, None); S.collection.objects.link(e); e.location = loc; return e
piv = {'tail':empty('tail_joint', TAIL_P), 'crank':empty('crank_joint', CRANK_P),
       'case':empty('track_joint', (0,0,ZC))}
bpy.context.view_layer.update()
for (link, col), objs in parts.items():
    if link in piv:
        for o in objs:
            o.parent = piv[link]; o.matrix_parent_inverse = piv[link].matrix_world.inverted()
for k in SPIN:
    piv[k] = empty(k+'_joint', origin[k])
    bpy.context.view_layer.update()
    for (link, col), objs in parts.items():
        if link == k:
            for o in objs:
                o.parent = piv[k]; o.matrix_parent_inverse = piv[k].matrix_world.inverted()
    piv[k].parent = piv['case']; piv[k].matrix_parent_inverse = piv['case'].matrix_world.inverted()
piv['rod'] = empty('rod_joint', origin['rod'])
bpy.context.view_layer.update()
for (link, col), objs in parts.items():
    if link == 'rod':
        for o in objs:
            o.parent = piv['rod']; o.matrix_parent_inverse = piv['rod'].matrix_world.inverted()
piv['rod'].parent = piv['crank']; piv['rod'].matrix_parent_inverse = piv['crank'].matrix_world.inverted()
S.render.fps = 24; S.frame_start, S.frame_end = 1, 432      # 18 s
#        start  end   bias(deg) case offset
SEQ = [(0,2.25,0,0), (2.25,4.5,18,0), (4.5,6.75,0,0), (6.75,9,-18,0), (9,11.25,0,0),
       (11.25,13.5,0,-TRAVEL), (13.5,15.75,0,0), (15.75,18,0,TRAVEL)]
for f in range(1, 433):
    t = (f-1)/24; _, _, bias, dx = next(s for s in SEQ if s[0] <= t < s[1])
    q = math.radians(bias*16/18 + 20*math.sin(math.tau*1.5*t))
    for k, v in zip(('tail','crank','rod'), (q, *linkage.solve(q))):
        piv[k].rotation_euler.z = v; piv[k].keyframe_insert('rotation_euler', frame=f)
    if f % 6 == 1:
        piv['case'].rotation_euler.y = -phi(X0+dx); piv['case'].keyframe_insert('rotation_euler', frame=f)
        for k in SPIN:
            piv[k].rotation_euler.y = SPIN[k] * (phi(X0) - phi(X0+dx)); piv[k].keyframe_insert('rotation_euler', frame=f)
cam = bpy.data.cameras.new('Cam'); cam.type = 'ORTHO'; cam.ortho_scale = 1.75
c = bpy.data.objects.new('Cam', cam); S.collection.objects.link(c); S.camera = c
c.location = (-.15, -4, -.02); c.rotation_euler = (math.pi/2, 0, 0)
sun = bpy.data.objects.new('Sun', bpy.data.lights.new('Sun', 'SUN')); S.collection.objects.link(sun)
sun.data.energy = 3; sun.rotation_euler = (.8, -.3, 0)
S.frame_set(1)
for e in piv.values(): e.hide_set(True)
for scr in bpy.data.screens:              # colours on, parent lines off
    for area in scr.areas:
        for sp in area.spaces:
            if sp.type == 'VIEW_3D':
                sp.shading.type = 'MATERIAL'
                sp.overlay.show_relationship_lines = False
bpy.ops.wm.save_as_mainfile(filepath=f'{pkg}/blender/air_swimmer_v2.blend', compress=True)
S.render.engine = 'CYCLES'; S.cycles.samples = 24
S.world.use_nodes = True; S.world.node_tree.nodes['Background'].inputs[0].default_value = (.7,.75,.8,1)
S.render.resolution_x, S.render.resolution_y = 1600, 800
S.render.filepath = f'{pkg}/blender/preview.png'; bpy.ops.render.render(write_still=True)
cam.ortho_scale = .2; c.location = (X0, -4, arc_z(X0)-.02); S.render.resolution_x = 1000; S.render.resolution_y = 700
S.render.filepath = f'{pkg}/blender/preview_case.png'; bpy.ops.render.render(write_still=True)
~~~

### `blender/view_fix.py`

Run inside Blender if the viewport looks wrong.

~~~python
# Open air_swimmer_v2.blend, then Scripting tab > Open this file > Run Script
import bpy
for o in bpy.data.objects:
    if o.type == 'EMPTY':
        o.hide_set(True)
for area in bpy.context.screen.areas:
    if area.type == 'VIEW_3D':
        sp = area.spaces.active
        sp.shading.type = 'MATERIAL'
        sp.overlay.show_relationship_lines = False
~~~

### Package files

### `package.xml`

Package name and dependencies.

~~~xml
<?xml version="1.0"?>
<package format="3">
  <name>air_swimmer</name><version>0.2.0</version>
  <description>Helium air swimmer with flapping tail and curved-track moving case</description>
  <maintainer email="YOUR_EMAIL@example.com">YOUR_NAME</maintainer><license>MIT</license>
  <exec_depend>rclpy</exec_depend><exec_depend>geometry_msgs</exec_depend><exec_depend>std_msgs</exec_depend>
  <exec_depend>ros_gz_sim</exec_depend><exec_depend>ros_gz_bridge</exec_depend>
  <exec_depend>robot_state_publisher</exec_depend><exec_depend>launch</exec_depend><exec_depend>launch_ros</exec_depend>
  <exec_depend>ament_index_python</exec_depend><exec_depend>nav_msgs</exec_depend><exec_depend>sensor_msgs</exec_depend>
  <exec_depend>rosgraph_msgs</exec_depend><exec_depend>rosbridge_server</exec_depend>
  <export><build_type>ament_python</build_type></export>
</package>
~~~

### `setup.py`

Installs the folders and defines `controller`, `demo` and `teleop`.

~~~python
from glob import glob
from setuptools import setup
name = 'air_swimmer'
data = [('share/ament_index/resource_index/packages', ['resource/' + name]), ('share/' + name, ['package.xml'])]
data += [(f'share/{name}/{d}', glob(f'{d}/*')) for d in ('meshes', 'urdf', 'worlds', 'launch', 'config', 'web')]
setup(name=name, version='0.2.0', packages=[name], data_files=data, install_requires=['setuptools'],
      entry_points={'console_scripts': ['controller = air_swimmer.controller:main', 'demo = air_swimmer.demo:main', 'teleop = air_swimmer.teleop:main']})
~~~

### `setup.cfg`

Puts the programs where `ros2 run` looks. `resource/air_swimmer` and `air_swimmer/__init__.py` are empty marker files.

~~~ini
[develop]
script_dir=$base/lib/air_swimmer
[install]
install_scripts=$base/lib/air_swimmer
~~~
