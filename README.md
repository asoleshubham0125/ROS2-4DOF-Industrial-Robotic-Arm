# 4-DOF Industrial Robotic Arm | ROS 2 Humble

A serial 4R robotic manipulator modeled in URDF and visualized in RViz2. It demonstrates revolute-joint modeling, interactive joint control, collision geometry, TF2 and forward-kinematics verification.

**Author:** [Shubham Asole](https://github.com/asoleshubham0125)  
**Project:** RoboAI ROS 2 mini-project | **Tested on:** Ubuntu 22.04.5 LTS / ROS 2 Humble

![4-DOF robotic arm in RViz](screenshots/02_RViz_Bent_Position.png)

## Features

- Five rigid links and four independently adjustable revolute joints (base, shoulder, elbow, wrist).
- Primitive visual and collision geometry with matching dimensions.
- Interactive joint sliders using `joint_state_publisher_gui`.
- Automatic RViz configuration, including RobotModel and TF displays.
- Live forward kinematics via `robot_state_publisher` and TF2.
- A single launch command to start the three ROS 2 nodes.

## Architecture

```mermaid
flowchart TD
  U[industrial_arm.urdf] --> R[robot_state_publisher]
  R -->|/robot_description| J[joint_state_publisher_gui]
  J -->|/joint_states| R
  R -->|/robot_description| V[RViz2]
  R -->|/tf| V
  C[industrial_arm.rviz] --> V
```

The GUI publishes angular joint positions in radians. Robot State Publisher uses the URDF and joint positions to calculate relative link poses. RViz displays the geometry at those poses. This is a **kinematic visualization**, not a physics or motor simulator.

## Kinematic design

```text
base_link
  └─ joint_1 (Z) → base_rotation_link
      └─ joint_2 (Y) → upper_arm_link
          └─ joint_3 (Y) → forearm_link
              └─ joint_4 (Y) → end_effector_link
```

| Link | Primitive | Dimensions (m) |
|---|---|---|
| base_link | Cylinder | radius 0.15; height 0.10 |
| base_rotation_link | Cylinder | radius 0.08; height 0.15 |
| upper_arm_link | Box | 0.08 × 0.08 × 0.35 |
| forearm_link | Box | 0.06 × 0.06 × 0.30 |
| end_effector_link | Box | 0.08 × 0.06 × 0.12 |

| Joint | Function | Local axis | Range (degrees) | Origin Z (m) | Effort (N·m) | Velocity (rad/s) |
|---|---|---|---:|---:|---:|---:|
| joint_1 | Base yaw | 0 0 1 | ±180 | 0.10 | 50 | 1.0 |
| joint_2 | Shoulder pitch | 0 1 0 | ±90 | 0.15 | 40 | 1.0 |
| joint_3 | Elbow pitch | 0 1 0 | ±135 | 0.35 | 30 | 1.5 |
| joint_4 | Wrist pitch | 0 1 0 | ±90 | 0.30 | 10 | 2.0 |

Effort and velocity values are assumed design limits, not measured actuator specifications.

## Installation

Prerequisite: [ROS 2 Humble on Ubuntu 22.04](https://docs.ros.org/en/humble/Installation.html), with ROS apt repositories configured.

```bash
sudo apt update
sudo apt install -y python3-colcon-common-extensions \
  ros-humble-robot-state-publisher ros-humble-joint-state-publisher \
  ros-humble-joint-state-publisher-gui ros-humble-rviz2 \
  ros-humble-xacro ros-humble-tf2-tools ros-humble-tf2-ros \
  liburdfdom-tools graphviz

git clone https://github.com/asoleshubham0125/ROS2-4DOF-Industrial-Robotic-Arm.git
cd ROS2-4DOF-Industrial-Robotic-Arm
source /opt/ros/humble/setup.bash
colcon build --packages-select industrial_arm_description
source install/setup.bash
```

## Run

```bash
ros2 launch industrial_arm_description display.launch.py
```

Use the four GUI sliders to change joint angles; **Center** resets the joints to zero. RViz loads the saved configuration with `base_link` as the Fixed Frame. To view collision geometry, enable **Collision Enabled** and disable **Visual Enabled** in RobotModel.

## Demonstration

| Centered pose | Bent pose |
|---|---|
| ![Centered arm](screenshots/01_RViz_Zero_Position.png) | ![Bent arm](screenshots/02_RViz_Bent_Position.png) |

| Joint control | TF visualization |
|---|---|
| ![Joint State Publisher GUI](screenshots/03_Joint_State_Publisher.png) | ![TF visualization](screenshots/04_RViz_TF_Visualization.png) |

Additional evidence: [TF tree PDF](screenshots/05_TF_Tree.pdf) · [Forward kinematics](screenshots/06_Forward_Kinematics.png) · [Collision geometry](screenshots/07_Collision_Geometry.png) · [Successful launch](screenshots/08_Final_Launch.png).

## Validation and results

Run the following in a second terminal with the launch running (source the overlay first):

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
check_urdf src/industrial_arm_description/urdf/industrial_arm.urdf
ros2 node list
ros2 topic echo /joint_states --once
ros2 topic info /tf -v
ros2 run tf2_tools view_frames
ros2 run tf2_ros tf2_echo base_link end_effector_link
```

| Test | Observed result |
|---|---|
| URDF validation | Successfully parsed; 5 links, 4 joints |
| GUI | Four sliders; joint positions update |
| RViz | RobotModel and TF status OK |
| TF tree | Five connected frames; four transforms |
| Average TF rate | 10.196 Hz (recorded using view_frames) |
| Centered end-effector frame | Translation [0.000, 0.000, 0.900] m |
| Centered orientation | Quaternion [0, 0, 0, 1] (xyzw) |

The theoretical wrist origin is 0.10 + 0.15 + 0.35 + 0.30 = **0.900 m**. The observed transform matches to the displayed precision. The physical end-effector box extends 0.12 m farther, giving a total centered model height of 1.02 m.

See [verification results](results/verification_results.txt) for the recorded joint readings and transform matrix.

## Repository layout

```text
.
├── README.md
├── .gitignore
├── src/
│   └── industrial_arm_description/
│       ├── CMakeLists.txt
│       ├── package.xml
│       ├── urdf/industrial_arm.urdf
│       ├── launch/display.launch.py
│       └── rviz/industrial_arm.rviz
├── documentation/
│   ├── Project_Report.pdf
│   └── Project_Report.tex
├── screenshots/
└── results/
    ├── TF_Tree.gv
    └── verification_results.txt
```

## Documentation

- [Full project report (PDF)](documentation/Project_Report.pdf)
- [Editable LaTeX report](documentation/Project_Report.tex)

To rebuild the report, install the LaTeX packages and run from the repository root:

```bash
cd documentation
pdflatex -interaction=nonstopmode -halt-on-error Project_Report.tex
pdflatex -interaction=nonstopmode -halt-on-error Project_Report.tex
```

## Troubleshooting

- **Package not found:** source both the ROS 2 underlay and the workspace overlay.
- **Empty Joint State Publisher GUI:** validate XML with Python as well as `check_urdf`. The XML declaration must be the first line. Rebuild after correcting source files so the installed URDF is refreshed.
- **RViz model missing:** verify Fixed Frame is `base_link`, RobotModel uses `/robot_description`, and the GUI publishes `/joint_states`.
- **Initial tf2_echo warning:** allow the listener time to receive dynamic TF. A persistent warning requires checking frame names and the /tf publisher.
- **Wayland/stereo notices:** were non-blocking on the tested system.

## Scope and future work

This project models robot geometry and kinematics only. Mass/inertia, motor dynamics, actual collision checking, trajectory planning, inverse kinematics, and hardware control are not implemented. These are possible future extensions.

## References

- [ROS 2 Humble documentation](https://docs.ros.org/en/humble/)
- [URDF tutorials](https://docs.ros.org/en/humble/Tutorials/Intermediate/URDF/URDF-Main.html)
- [TF2 tutorials](https://docs.ros.org/en/humble/Tutorials/Intermediate/Tf2/Tf2-Main.html)
- [robot_state_publisher](https://github.com/ros/robot_state_publisher)
- [joint_state_publisher](https://github.com/ros/joint_state_publisher)

