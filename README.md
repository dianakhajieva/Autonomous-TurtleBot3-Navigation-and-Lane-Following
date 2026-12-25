# Autonomous TurtleBot3 Navigation and Lane Following

Capstone Design project built with TurtleBot3 in ROS Noetic and Gazebo, placing in the top 5 out of 36 teams. The repository is mirrored to preserve the original project packages, commits, and coursework structure without referencing a Bachelor's thesis.

## Overview

The system focuses on autonomous mobile robot navigation and perception across two stages:

1. **Multi-Point Maze Navigation (Capture the Flags):** Autonomous routing and checkpoint traversal in simulation, emphasizing waypoint sequencing and obstacle-aware movement.
2. **TurtleBot3 AutoRace (Lane-Following Speed Challenge):** Vision-based lane tracking, steering control, and speed optimization for competitive track runs.

## Repository Structure

- `turtlebot3_autorace_2020/` — Top-level AutoRace configuration and integration files
- `turtlebot3_autorace_camera/` — Camera stream handling and calibration utilities
- `turtlebot3_autorace_core/` — Core coordination and workflow control
- `turtlebot3_autorace_detect/` — Perception and lane/feature detection modules
- `turtlebot3_autorace_driving/` — Steering, velocity, and motion control logic
- `turtlebot3_autorace_msgs/` — Custom ROS message definitions
- `README(NxD).md` & `README(Robotis).md` — Additional setup and reference notes
- `.vscode/` — Workspace editor settings

## Tech Stack

- **Middleware & Simulation:** ROS Noetic, Gazebo
- **Robot Platform:** TurtleBot3 (AutoRace packages)
- **Workspace Tooling:** Git, VS Code

## Build & Run

Place the repository inside a ROS Noetic Catkin workspace and build with `catkin_make` (confirm exact launch names inside `turtlebot3_autorace_core` and the reference READMEs before running):

```bash
source /opt/ros/noetic/setup.bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/src
git clone [https://github.com/dianakhajieva/Autonomous-TurtleBot3-Navigation-and-Lane-Following.git](https://github.com/dianakhajieva/Autonomous-TurtleBot3-Navigation-and-Lane-Following.git)
cd ~/catkin_ws
catkin_make
source devel/setup.bash
