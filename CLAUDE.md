# CLAUDE.md

## What this is

STEB-Planner (He et al., "A Real-Time Spatio-Temporal Trajectory Planner for Autonomous Vehicles With
Semantic Graph Optimization", RA-L 2025, DOI 10.1109/LRA.2024.3504239). A spatio-temporal elastic band
(TEB-style) trajectory planner for autonomous cars: the reference path from Autoware's behaviour planner
is turned into time-stamped via-points, and a g2o hyper-graph (vertices = (x, y, theta, t) poses; edges =
velocity, acceleration, kinematics, time-optimality, shortest path, via-point, static and dynamic
(predicted) obstacle edges) is optimised in real time. Output is an Autoware `Trajectory`.

ROS 2 Galactic, Ubuntu 20.04, C++14. Dependencies: Eigen3, OpenCV, SuiteSparse, g2o (`ros-galactic-libg2o`), Boost.

## Layout

- `steb_planner/` -- the method (ament_cmake package).
  - `src/steb_planner_node.cpp` -- `STEBPlannerNode`: subscribes `/localization/kinematic_state` (Odometry),
    `~/input/path` (autoware_auto_planning_msgs/Path, contains drivable-area OccupancyGrid),
    `~/input/objects` (PredictedObjects); on each path builds via-points, runs `STEBPlanner::plan()`,
    publishes `~/output/path` (Trajectory), debug markers, `~/debug/execute_time` (Float32 ms).
    Also has `main()` (executable `steb_planner_test`) and a component `STEBPlanner`.
  - `src/steb_planner/steb_optimal/` -- `steb_planner.cpp` (graph build + g2o optimisation),
    `saptio_temporal_elastic_band.cpp` (band of PoseST vertices), `steb_config.cpp` (parameters, all with defaults).
  - `include/steb_planner/g2o_types/` -- g2o edges/vertices; `steb_obstacle/` -- dynamic obstacles, corridor.
  - `launch/steb_planner_test.launch.xml` -- node + RViz.
- `code_utils/` -- vendored Autoware packages (autoware_cmake, msgs, motion_utils, tier4_autoware_utils, ...).
- `rosbags/` -- two bundled rosbag2 (sqlite3) recordings, 23 s and 37 s, with path/objects/odometry/tf.

## Build / run (native)

```bash
source /opt/ros/galactic/setup.bash
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
ros2 launch steb_planner steb_planner_test.launch.xml
ros2 bag play src/STEB-Planner/rosbags/rosbag2_2025_02_25-16_47_27/ --clock
```

## Docker (replication)

- `Dockerfile` (root): `FROM ros:galactic` (apt points to snapshots.ros.org/galactic/final, still live),
  apt deps + rosdep (`--include-eol-distros`), `colcon build --parallel-workers 3`.
- `docker/run_demo.sh` (default CMD): launches `docker/steb_headless.launch.xml` (the upstream launch
  without RViz), runs `docker/traj_monitor.py` (counts trajectories, length, points, execute time),
  plays the bag with `--clock`, prints a summary and `[demo] RESULT: PASS|FAIL`. `BAG=<name>` selects the bag.

```bash
docker build --progress=plain -t osrr/heshanchuan__steb-planner:demo .
docker run --rm --name osrr_steb -e ROS_DOMAIN_ID=186 osrr/heshanchuan__steb-planner:demo
docker run --rm --name osrr_steb -e ROS_DOMAIN_ID=186 -e BAG=rosbag2_2024_05_03-16_34_11 osrr/heshanchuan__steb-planner:demo
```

CPU only; no GPU needed.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/heshanchuan__steb-planner:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/heshanchuan__steb-planner:demo osrr/heshanchuan__steb-planner:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
