# Unitree Go2 Navigation Simulation Environment

## Overview

This is a Docker-based simulation environment for the Unitree Go2 robot dog with
ROS2 Humble + Gazebo Classic + Nav2 navigation stack, designed for developing and
testing navigation algorithms that can be deployed to a real Go2.

## Architecture

```
┌─────────────────────────────────────────────────┐
│              Docker Container                    │
│  Ubuntu 22.04 + ROS2 Humble                     │
│  ┌────────────┐  ┌──────────┐  ┌─────────────┐ │
│  │  Gazebo     │  │  Nav2    │  │ SLAM        │ │
│  │  Classic    │  │ Stack    │  │ Toolbox     │ │
│  │  (headless) │  │          │  │             │ │
│  └─────┬──────┘  └────┬─────┘  └──────┬──────┘ │
│        │              │               │         │
│  ┌─────┴──────────────┴───────────────┴──────┐  │
│  │           ROS2 Humble (CycloneDDS)         │  │
│  └─────────────────┬─────────────────────────┘  │
│                    │                             │
│  ┌─────────────────┴─────────────────────────┐  │
│  │  Go2 CHAMP Controller + go2_description    │  │
│  │  (Quadruped gait generation, odometry)     │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
          │ Same Nav2 config + launch files
          ▼
┌─────────────────────────────────────────────────┐
│              Real Go2 Robot                      │
│  ┌────────────┐  ┌──────────┐  ┌─────────────┐ │
│  │  Go2       │  │  Nav2    │  │ SLAM/       │ │
│  │  Firmware  │  │ Stack    │  │ Localization│ │
│  │  (SDK2)    │  │          │  │             │ │
│  └─────┬──────┘  └────┬─────┘  └──────┬──────┘ │
│  ┌─────┴──────────────┴───────────────┴──────┐  │
│  │      ROS2 Humble (CycloneDDS)              │  │
│  │      unitree_ros2 bridge                   │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

## Quick Start

### Build the Docker image
```bash
cd go2_simulation
docker compose build
```

### Run Gazebo simulation (headless)
```bash
docker exec -it go2_simulation bash -c "\
  source /opt/ros/humble/setup.bash && \
  source /ros2_ws/install/setup.bash && \
  ros2 launch champ_config gazebo.launch.py use_sim_time:=true"
```

### Run Nav2 navigation
```bash
docker exec -it go2_simulation bash -c "\
  source /opt/ros/humble/setup.bash && \
  source /ros2_ws/install/setup.bash && \
  ros2 launch champ_config navigate.launch.py use_sim_time:=true"
```

### Send navigation goal programmatically
```bash
docker exec -it go2_simulation bash -c "\
  source /opt/ros/humble/setup.bash && \
  source /ros2_ws/install/setup.bash && \
  ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
    '{pose: {header: {frame_id: map}, pose: {position: {x: 2.0, y: 1.0}, orientation: {w: 1.0}}}}'"
```

## Sim-to-Real Transfer

To deploy on a real Go2:

1. Connect to Go2 via Ethernet (192.168.123.x network)
2. Use `unitree_ros2` package for CycloneDDS communication
3. Replace the Gazebo simulation with real sensor data
4. Keep the same Nav2 configuration and launch files
5. Adjust navigation parameters for real-world conditions

## Version Matrix

| Component | Version | Purpose |
|-----------|---------|---------|
| Ubuntu | 22.04 (Jammy) | Base OS (in Docker) |
| ROS2 | Humble Hawksbill | Robot middleware |
| Gazebo | Classic 11 | Physics simulation |
| Nav2 | Humble release | Navigation stack |
| CHAMP | ROS2 port | Quadruped gait controller |
| CycloneDDS | 0.10.x | DDS implementation (matches Go2 firmware) |
| unitree_sdk2 | v0.3.0 | Real robot communication |
