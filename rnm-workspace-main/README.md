# RNM ROS 2 Workspace

ROS 2 Humble workspace for the RNM lab robot-assisted needle workflow. The
project combines Franka Panda motion, Azure Kinect sensing, camera calibration,
point-cloud mapping, STL registration, target localization, needle entry
planning, and trajectory generation.

The main goal is to scan a physical target object with a robot-mounted camera,
register a known STL model to the scan, locate the insertion target in the
robot base frame, plan a feasible needle entry point, and feed that information
to the needle path and trajectory stack.

## Workflow

At a high level, the system is intended to run like this:

1. Calibrate the Azure Kinect RGB/depth cameras.
2. Calibrate or publish the camera transform relative to the robot end effector.
3. Move the robot-mounted camera through scan poses.
4. Stitch settled point clouds into one scan in `panda_link0`.
5. Register the STL model to the stitched scan.
6. Locate the target feature from the registered model.
7. Plan and rank needle entry candidates.
8. Publish entry and target poses for insertion planning.
9. Generate and execute robot trajectories.

## Packages

The workspace packages live under `ros2_ws/src`:

- `rnm_calibration`: Azure Kinect RGB/depth calibration, factory calibration
  extraction, `CameraInfo` publishing, and static RGB-depth TF.
- `rnm_handeye`: chessboard detection, sample collection, and hand-eye
  calibration.
- `rnm_scanning`: scan-pose sequencing and capture coordination.
- `rnm_mapping`: point-cloud stitching, STL registration, target localization,
  needle entry planning, and mapping pipeline launch files.
- `rnm_kinematics`: Panda forward and inverse kinematics.
- `rnm_trajectory`: joint trajectory generation and trajectory command
  publishing.
- `rnm_needle`: needle insertion path generation from target and entry files.
- `rnm_tools`: simulation, visualization, static camera TF, and utility nodes.

Detailed mapping documentation is in `ros2_ws/src/rnm_mapping/README.md`.
A deeper calibration and mapping concept report is in
`docs/rnm_calibration_mapping_report.md`.

## Repository Layout

```text
rnm-workspace-main/
|-- docker/                  # Lightweight ROS 2 container
|-- .devcontainer/           # Full VS Code devcontainer with Panda/MuJoCo stack
|-- ros2_ws/
|   `-- src/                 # RNM ROS 2 packages
|-- registration_output/     # Generated registration artifacts
|-- target_output/           # Generated target localization artifacts
|-- entry_point_output/      # Generated needle entry artifacts
|-- stitched_cloud.ply       # Generated stitched scan example/output
`-- README.md
```

## Requirements

Recommended development environment:

- Docker and Docker Compose v2.
- VS Code Dev Containers extension for the full simulation environment.

Native environment, if not using Docker:

- Ubuntu 22.04.
- ROS 2 Humble.
- `colcon`, `rosdep`, and Python ROS tooling.
- Package dependencies from each `package.xml`.

Runtime hardware/software depends on the workflow:

- Azure Kinect ROS driver publishing image and point cloud topics.
- Valid TF from `panda_link0` to the camera point cloud frame.
- Franka Panda robot or the included simulation stack.
- A known STL model matching the scanned object.

Several config files currently contain absolute paths. Update them before
running from a different checkout location:

- `ros2_ws/src/rnm_mapping/config/cloud_stitcher.yaml`
- `ros2_ws/src/rnm_mapping/config/model_target_entry_pipeline.yaml`
- `ros2_ws/src/rnm_mapping/config/needle_entry_planner.yaml`
- `ros2_ws/src/rnm_calibration/config/azure_kinect_calibration.yaml`

## Quick Install with Docker

The lightweight Docker setup is useful for building and running the Python ROS
packages without installing ROS on the host.

From the repository root:

```bash
docker compose -f docker/docker-compose.yml build
docker compose -f docker/docker-compose.yml run --rm ros2
```

Inside the container:

```bash
cd /ros2_ws/ros2_ws
rosdep install --from-paths src --ignore-src --rosdistro humble -r -y
colcon build --symlink-install
source install/setup.bash
```

Check that the RNM packages are visible:

```bash
ros2 pkg list | grep rnm_
```

Open a second shell in the same running container from the host:

```bash
docker compose -f docker/docker-compose.yml exec ros2 bash
cd /ros2_ws/ros2_ws
source install/setup.bash
```

## Full Devcontainer

Use the devcontainer for the full lab/simulation environment, including the
Panda/MuJoCo stack and visualizer dependencies.

In VS Code:

1. Open this repository folder.
2. Run `Dev Containers: Reopen in Container`.
3. Build the workspace inside the container:

```bash
cd /rnm-workspace/ros2_ws
rosdep install --from-paths src --ignore-src --rosdistro humble -r -y
colcon build --symlink-install
source install/setup.bash
```

Manual devcontainer start:

```bash
docker compose -f .devcontainer/docker-compose.yml run --rm --service-ports lab bash
```

Port `8080` is published for the visualizer when `--service-ports` is used.

## Native Build

If ROS 2 Humble is installed natively:

```bash
cd rnm-workspace-main/ros2_ws
source /opt/ros/humble/setup.bash
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro humble -r -y
colcon build --symlink-install
source install/setup.bash
```

After editing Python files, `--symlink-install` usually avoids a rebuild. Rebuild
after changing package metadata, launch files, or installed config files.

## Running Common Workflows

Always source the workspace first:

```bash
cd /path/to/rnm-workspace-main/ros2_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
```

### 1. Run Panda Simulation

Use the full devcontainer for this path.

```bash
ros2 launch rnm_tools rnm_panda_sim.launch.py
```

Start the visualizer in another terminal:

```bash
ros2 launch rnm_tools visualizer.launch.py
```

Then open:

```text
http://localhost:8080
```

### 2. Publish Camera Static TF

If you already have camera calibration and a hand-eye/static transform:

```bash
ros2 launch rnm_tools camera_static_tf.launch.py
```

Check TF:

```bash
ros2 run tf2_ros tf2_echo panda_link0 depth_camera_link
```

### 3. Calibrate Azure Kinect RGB and Depth/IR

Start the Azure Kinect driver first. The default calibration config expects:

```text
/k4a/rgb/image_raw
/k4a/ir/image_raw
```

Run live calibration:

```bash
ros2 launch rnm_calibration azure_kinect_calibrate.launch.py
```

Publish saved calibration:

```bash
ros2 launch rnm_calibration azure_kinect_calibration_publisher.launch.py
```

Extract Azure Kinect factory calibration through the k4a SDK:

```bash
ros2 run rnm_calibration k4a_extract_calibration --check-sdk
ros2 run rnm_calibration k4a_extract_calibration \
  --depth-mode NFOV_UNBINNED \
  --color-resolution 720P \
  --output ~/.ros/rnm_calibration/azure_kinect_factory_calibration.yaml
```

## Mapping Tutorial

The mapping pipeline turns a robot-mounted Azure Kinect point cloud into target
and needle-entry outputs.

Before running, verify:

- The Azure Kinect point cloud is publishing, usually on `/k4a/points2`.
- TF can transform from the cloud frame to `panda_link0`.
- `cloud_stitcher.yaml` writes `output_path` to a valid location.
- `model_target_entry_pipeline.yaml` points to the STL and output folders.

### 1. Stitch Point Clouds

Start the stitcher:

```bash
ros2 launch rnm_mapping cloud_stitcher.launch.py use_sim_time:=false
```

Move the camera through settled viewpoints. The stitcher accepts clouds only
after the camera pose is stable. Save the scan:

```bash
ros2 service call /save_scan std_srvs/srv/Trigger {}
```

This writes a PLY scan, usually `stitched_cloud.ply`.

Reset the accumulated scan when needed:

```bash
ros2 service call /reset_scan std_srvs/srv/Trigger {}
```

### 2. Register STL, Locate Target, Plan Entry

Run the configured mapping pipeline:

```bash
ros2 launch rnm_mapping model_target_entry_pipeline.launch.py
```

This runs:

1. `register_stl_to_scan`
2. `locate_stl_target`
3. `find_needle_entry`
4. Optional `publish_target_entry_pose_array`

Important outputs:

```text
registration_output/model_to_scan_transform.txt
registration_output/registration_overlay.ply
target_output/target_location.txt
target_output/target_overlay.ply
entry_point_output/needle_entry_point.txt
entry_point_output/needle_entry_overlay.ply
target_output/target_entry_overlay.ply
```

Inspect the overlay PLY files before trusting a new scan or configuration.

### 3. Run Individual Mapping Commands

Registration:

```bash
ros2 run rnm_mapping register_stl_to_scan \
  --scan stitched_cloud.ply \
  --model scanning_bag/Skeleton_Target.stl \
  --output-dir registration_output
```

Target localization:

```bash
ros2 run rnm_mapping locate_stl_target \
  --model scanning_bag/Skeleton_Target.stl \
  --model-to-scan-transform registration_output/model_to_scan_transform.txt \
  --scan stitched_cloud.ply \
  --output-dir target_output
```

Needle entry planning:

```bash
ros2 run rnm_mapping find_needle_entry \
  --config ros2_ws/src/rnm_mapping/config/needle_entry_planner.yaml
```

Publish entry and target as one `PoseArray`:

```bash
ros2 run rnm_mapping publish_target_entry_pose_array \
  --target-location target_output/target_location.txt \
  --entry-location entry_point_output/needle_entry_point.txt \
  --entry-candidate-index 0
```

## Automated Post-Handeye Workflow

After hand-eye calibration and scan configs are ready, the supervisor can run
the larger sequence:

```bash
ros2 launch rnm_mapping post_handeye_pipeline.launch.py
```

It starts IK, trajectory, cloud stitching, and scanning, waits for scan
completion, saves the scan, runs the mapping pipeline, waits for needle mounting
delay, then starts the `rnm_needle` insertion path planner.

## Needle Path and Trajectory

The `rnm_needle` path node can read the mapping output files:

```bash
ros2 launch rnm_needle insertion_path.launch.py input_source:=file
```

Trajectory node:

```bash
ros2 launch rnm_trajectory start_trajectory.launch.py
```

IK solver:

```bash
ros2 launch rnm_kinematics ik_solver.launch.py
```

FK solver:

```bash
ros2 launch rnm_kinematics fk_solver.launch.py
```

Use `use_sim:=true` on kinematics and trajectory launch files when running the
simulation-specific configuration.

## Troubleshooting

Check package visibility:

```bash
ros2 pkg list | grep rnm_
```

Check topic names:

```bash
ros2 topic list
ros2 topic echo --once /k4a/points2 --field header
```

Check TF:

```bash
ros2 run tf2_ros tf2_echo panda_link0 depth_camera_link
ros2 run tf2_tools view_frames
```

If mapping output is wrong, inspect these first:

- Is the point cloud frame correct?
- Is TF available at the cloud timestamp?
- Are there duplicate TF publishers for the same child frame?
- Is the STL scale correct?
- Are config paths valid for this machine?
- Does `registration_overlay.ply` show the STL aligned to the scan?

## Safety Notes

Treat mapping and entry-planning outputs as planning aids, not guarantees. Before
running on real hardware, verify:

- Robot workspace limits.
- Joint limits.
- Camera TF and hand-eye calibration.
- Registration overlay quality.
- Target validation in `target_location.txt`.
- Needle entry overlay and clearance values.
- Emergency stop and robot safety procedures.
