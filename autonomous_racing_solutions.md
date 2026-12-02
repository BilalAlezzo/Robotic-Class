# Autonomous Racing Robot Challenge (ROS 2 Jazzy)

## 1. Overview & Selected Algorithm
This package implements a mapless, real-time autonomous racing controller in **ROS 2 Jazzy** capable of navigating Formula-style tracks at a target velocity of **5.0 m/s** using only 2D LiDAR measurements (`/scan`) and publishing velocity commands (`/cmd_vel`).

The navigation architecture combines two reactive algorithms:
1. **Follow-the-Gap (FTG):** Identifies the widest collision-free angular corridor in the forward field of view (±90 deg) and steers toward its depth-weighted center.
2. **Disparity Extender:** Detects sharp depth discontinuities between adjacent LiDAR rays (wall corners/apexes) and inflates the near obstacle boundary by half the robot physical width plus a safety margin (`robot_width/2 + safety_margin`) to prevent corner clipping.

---

## 2. Decision-Making Flowchart

```mermaid
flowchart TD
    A([Start: Receive 2D LiDAR /scan]) --> B[Preprocess Scan: Clip NaN/Inf, Crop FOV +-90 deg, Moving Average Filter]
    B --> C[Identify Closest Obstacle & Zero-Out Safety Bubble]
    C --> D[Disparity Extender: Inflate Sharp Depth Jumps by Robot Half-Width + Margin]
    D --> E[Find Longest Contiguous Free-Space Gap > Threshold]
    E --> F[Compute Depth-Weighted Target Steering Angle]
    F --> G[Dynamic Speed Controller: Scale Linear Velocity by Steering Angle & Front Clearance]
    G --> H([Publish Twist Command linear.x, angular.z to /cmd_vel])
    H --> A
```

---

## 3. Research Questions Analysis

1. **Distinguishing Occupied vs. Free Space:** Raw `LaserScan` readings are filtered for `NaN`/`Inf` values and thresholded against a minimum safe clearance (`> 0.6 m`). Rays below this threshold or inside inflated obstacle zones are marked as occupied (`0.0`), while contiguous rays above the threshold define navigable free space.
2. **Determining the Safest Travel Direction:** The algorithm locates the widest contiguous sequence of free-space rays (`find_max_gap`) and computes a depth-squared weighted average angle (`sum(r^2 * theta) / sum(r^2)`), guiding the robot down the centerline of the widest corridor.
3. **Why Driving Toward the Farthest Point Is Not Always Safe:** A single farthest ray often grazes the inside apex of a sharp turn or points down a narrow corridor where the robot chassis would clip the adjacent wall. Weighting across the widest gap combined with disparity extension prevents corner-clipping collisions.
4. **Accounting for Physical Width:** Whenever `|r[i+1] - r[i]| > disparity_threshold`, the angular span `arcsin((robot_width/2 + safety_margin) / near_dist)` is projected over adjacent rays to mask out narrow openings that cannot physically accommodate the robot.
5. **Velocity Adjustment on Sharp Turns:** Linear velocity `v_x` is dynamically bounded by both steering magnitude and forward clearance within +-20 deg. On straightaways (`front_dist >= 4.5 m`), the robot reaches **5.0 m/s**; approaching sharp turns, it smoothly decelerates down to **1.6 m/s**.
6. **Mapless Navigation Without SLAM/Nav2:** Because track walls form continuous lateral boundaries, purely reactive local perception evaluating instantaneous LiDAR geometry suffices to follow arbitrary closed circuits without global localization or pre-built maps.
7. **Continuous Real-Time Decision Updates:** An event-driven `scan_callback` executes upon every incoming `/scan` message (10-40 Hz), recalculating the safety bubble, disparity mask, target gap, and `/cmd_vel` output on every cycle.

---

## 4. Build & Run Instructions

```bash
cd ~/racing_ws
colcon build --packages-select autonomous_racer
source install/setup.bash
ros2 run autonomous_racer gap_follower_node
```
