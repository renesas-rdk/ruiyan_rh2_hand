# ruiyan_rh2_hand

ROS 2 Jazzy packages for the Ruiyan RH2 6-DOF dexterous hand, controlled over CAN through ros2_control.

## Packages

| Package | Description |
|---|---|
| [ruiyan_rh2_hand_ros2_control](ruiyan_rh2_hand_ros2_control/README.md) | ros2_control hardware interface for the hand CAN protocol |
| [ruiyan_rh2_hand_description](ruiyan_rh2_hand_description/README.md) | URDF (left and right), meshes, and RViz and Foxglove display launch files |
| [ruiyan_rh2_hand_bringup](ruiyan_rh2_hand_bringup/README.md) | Launch files, controller configurations, CAN setup script, and test scripts |

## Build

```bash
colcon build --packages-up-to ruiyan_rh2_hand_bringup
```

## Launch

Before you use a physical hand, configure the CAN interface with the setup script and follow its instructions. The CAN interface it configures must match the `can_interface` launch argument.

```bash
./install/ruiyan_rh2_hand_bringup/share/ruiyan_rh2_hand_bringup/setup/ruiyan_rh2_init.sh
```

```bash
# Joint position control
ros2 launch ruiyan_rh2_hand_bringup ruiyan_rh2_hand_joint_position_control.launch.py

# Joint trajectory control
ros2 launch ruiyan_rh2_hand_bringup ruiyan_rh2_hand_joint_trajectory_control.launch.py
```

Common launch arguments are `can_interface` (default `can2`), `hand_side` (default `left`), `hand_speed` (default `1500`), and `use_mock_hardware` (default `false`). See [ruiyan_rh2_hand_bringup](ruiyan_rh2_hand_bringup/README.md) for all launch modes and arguments.

## License

Apache-2.0
