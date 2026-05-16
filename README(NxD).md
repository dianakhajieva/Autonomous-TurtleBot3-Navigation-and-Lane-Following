# TurtleBot3 AutoRace — Team NxD

Capstone Design CSE4020 — Project #2
Inha University in Tashkent, Spring 2026
Professor: Dr. Oybek Eraliev

A fork of the ROBOTIS [`turtlebot3_autorace_2020`](https://github.com/ROBOTIS-GIT/turtlebot3_autorace_2020) package, adapted for a custom physical track that uses **two yellow boundary lines** instead of the standard yellow + white pair

---

## Team

| Name                  | Student ID |
| --------------------- | ---------- |
| Nozima Khujaeva       | U2210252   |
| Sardorbek Saidov      | U2210202   |
| Akbar Sobirjonov      | U2210212   |
| Diana Khajieva        | U2210248   |
| Norjonoy Tayirova     | U2210219   |
| Muslima Anvarova      | U2210032   |
| Nozima To'ychiyeva    | U2210226   |
| Milana Tselishcheva   | U2210227   |

---

## What We Changed

The baseline package was kept where it worked and rewritten where the two-yellow-line track required different logic.

**`turtlebot3_autorace_detect/nodes/detect_lane`** — heavily modified.
White-line detection disabled. Added single-line anchor logic (left line by default, right-line fallback), EMA smoothing on lane width, an anti-jump filter to reject phantom center hops between the two edges of one yellow stripe, and four new event detectors that publish `Bool` topics for the red stop rectangle, perpendicular yellow line, parallel dashed white markers, and the final-turn yellow bar.

**`turtlebot3_autorace_driving/nodes/control_lane`** — heavily modified.
PD steering with an added non-linear curve-boost term (`Kcurve`), angular smoothing, deadband, pre-turn slowdown, one-shot post-turn distance correction, and a behavior state machine that handles the four event triggers above plus a lane-lost recovery state.

**`turtlebot3_autorace_driving/nodes/control_moving`** — rewritten.
Closed-loop heading control using wheel odometry for tight scripted turns.

**Parameter and calibration files** — all retuned for the physical track:
- `turtlebot3_autorace_detect/param/lane/lane.yaml` — full rewrite (HSL thresholds, lane geometry, event-detector parameters)
- `turtlebot3_autorace_camera/calibration/camera_calibration/camerav2_320x240_30fps.yaml` — recalibrated at 320×240
- `turtlebot3_autorace_camera/calibration/extrinsic_calibration/projection.yaml` — new trapezoid corners
- `turtlebot3_autorace_camera/calibration/extrinsic_calibration/compensation.yaml` — tuned

**Launch files** — `control_lane.launch` and `control_moving.launch` updated with our parameters.

## What We Did Not Touch

The following parts of the baseline are unmodified from the upstream ROBOTIS package:

- `image_compensation` and `image_projection` node code (we only re-tuned their YAML inputs)
- `turtlebot3_autorace_msgs` — message definitions used as-is
- Mission-specific detectors not used in this project (`detect_construction`, `detect_intersection`, `detect_parking`, `detect_level_crossing`, `detect_traffic_light`, `detect_tunnel`, and their sign variants)
- The `dynamic_reconfigure` `.cfg` files
- The `turtlebot3_autorace_core` launch infrastructure
- The package build system (`CMakeLists.txt`, `package.xml`)

---

## Build

Tested on Ubuntu 20.04 + ROS Noetic.

```bash
cd ~/catkin_ws/src
git clone <this-repo-url> turtlebot3_autorace_2020
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

Dependencies:

```bash
sudo apt install ros-noetic-image-transport ros-noetic-cv-bridge \
                 ros-noetic-vision-opencv python3-opencv libopencv-dev \
                 ros-noetic-image-proc
```

Set the TurtleBot3 model in your `~/.bashrc`:

```bash
export TURTLEBOT3_MODEL=burger
```

---

## Run

**On the robot (over SSH):**

```bash
# Terminal 1
roslaunch turtlebot3_bringup turtlebot3_robot.launch

# Terminal 2
roslaunch turtlebot3_autorace_camera raspberry_pi_camera_publish.launch

# Terminal 3 (camera compensation)
roslaunch turtlebot3_autorace_camera turtlebot3_autorace_intrinsic_camera_calibration.launch
```

**On the laptop (Remote PC):**

```bash
# Terminal 1 — camera pipeline (projection)
roslaunch turtlebot3_autorace_camera turtlebot3_autorace_extrinsic_camera_calibration.launch

# Terminal 2 — lane detection
roslaunch turtlebot3_autorace_detect turtlebot3_autorace_detect_lane.launch

# Terminal 3 — steering controller
roslaunch turtlebot3_autorace_driving turtlebot3_autorace_control_lane.launch
```

Open `rqt_image_view` on `/detect/image_yellow_lane_marker` and `/detect/image_lane` to verify detection before letting the robot drive.

---

## Tuning Notes

- HSL thresholds and trapezoid corners are lighting- and track-specific. Re-tune in `rqt_reconfigure` if the track or room lighting changes.
- `lane_anchor_side` (`left` or `right`) in `lane.yaml` decides which yellow line the robot follows.
- `max_vel` in `control_lane.launch` caps the linear speed. Default is 0.22 m/s; reduce when first testing a new track.
