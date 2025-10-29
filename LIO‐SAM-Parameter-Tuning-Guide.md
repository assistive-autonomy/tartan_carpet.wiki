# LIO-SAM tuning
From Yingyu WANG:

> Attached is parameters explanation and tuning guidance of LIO-SAM. If you hope the published optimized poses are defined in ENU/UTM coordinates,  please read "Convert local pose (0,0,0) to real-world WGS84 (lat/lon) or UTM" part, and pay attention to the publish /datum topic when you collect datasets. Please tell me if you have any questions or need to explain more about these notes.
About ROS2 and the C++ version of my code, it is starting to be implemented now. While writing my thesis, I propose a new algorithm that has improved efficiency and keeps the same accuracy as my previous Occupancy-SLAM algorithm. Currently, this algorithm is written in MATLAB. I plan to implement this algorithm using C++ and ROS2, and then it can be integrated into your full pipeline to obtain high-accuracy local maps in point cloud, but it will take some time. I will keep you updated on the progress. Please tell me what you think about this part.

## LIO-SAM Parameters and Tuning Guide

Written by Yingyu WANG, 15 Sep, 2025

This document explains tunable parameters used by the LIO-SAM nodebase in this repository and provides concise tuning guidelines. It covers the parameters loaded by `ParamServer` (see `include/lio_sam/utility.hpp`) and the example configs in `config/params.yaml` and `config/tartan_params.yaml`. A brief addendum for `config/ekf_params.yaml` (navsat → EKF) is also included.

Where to edit parameters
- Core LIO-SAM parameters: edit `lio_sam/config/tartan_params.yaml` (default used by `launch/run.launch.py`). Alternatively, use `lio_sam/config/params.yaml` and pass it via launch arg `params_file`.
- GPS/Navsat + EKF parameters: edit `lio_sam/config/ekf_params.yaml` (used by `navsat_transform_node` and `ekf_node`).
- Launch override examples: `ros2 launch lio_sam run.launch.py params_file:=/absolute/path/to/params.yaml ekf_params_file:=/absolute/path/to/ekf_params.yaml`.

### Topics
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml` depending on your setting on launch file, the following is the same).
- **pointCloudTopic**: Input LiDAR point cloud topic.
  - Tuning: Must match your driver/bridge output.
- **imuTopic**: Input IMU topic (geometry per REP105).
  - Tuning: Prefer IMU in the LiDAR frame or provide correct extrinsics.
- **odomTopic**: IMU pre-integration odometry topic produced by LIO-SAM.
- **gpsTopic**: GPS odometry topic (if fusing GPS via navsat/EKF).

### Frames
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **lidarFrame**: Frame ID for the LiDAR sensor. Must be consistent with published clouds.
- **baselinkFrame**: Vehicle base frame (`base_link`/`base_footprint`).
- **odometryFrame**: Odometry frame (`odom`).
- **mapFrame**: Global map frame (`map`).
  - Tuning: Ensure your TF tree is consistent; wrong frames cause drift or TF errors.

### GPS Settings
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **useImuHeadingInitialization [bool]**: If true, initializes heading from IMU during GPS fusion.
  - Tuning: Set true when GPS is used and IMU yaw is reasonable; set false if IMU yaw is unreliable.
- **useGpsElevation [bool]**: Use GPS Z. Disable if GPS altitude is noisy/biased (urban canyons, poor RTK fix).
- **gpsCovThreshold [m^2]**: Max covariance to accept GPS observations.
  - Tuning: Start 2.0. Increase slightly if GPS is otherwise rejected; decrease to be stricter.
- **poseCovThreshold [m^2]**: Max pose covariance to accept fused pose.

### Export Settings
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **savePCD [bool]**: Save global map as PCDs.
- **savePCDDirectory [string]**: Output directory. The code may recreate the folder; use a dedicated path.
  - Also note: `launch/run.launch.py` composes `savePCDDirectory` as `/maps/<map_name>/` by default; override via launch arg `map_name` or by setting this key in your params file.

### Sensor Settings
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **sensor ['velodyne'|'ouster'|'livox']**: LiDAR type; affects projection model and assumptions.
- **N_SCAN [int]**: Vertical channel count. Examples: 16, 32, 64, 128; Livox Horizon: 6 (emulated rings).
  - Tuning: Must match your LiDAR; wrong value breaks feature extraction.
- **Horizon_SCAN [int]**: Horizontal resolution (points per revolution or scan line). Velodyne ≈ 1800; Ouster 512/1024/2048; Livox Horizon ~4000.
  - Tuning: Must match your driver output; mismatch causes distorted projections.
- **downsampleRate [int]**: Subsample factor for processing load (1 = no downsample).
  - Tuning: Increase to reduce CPU usage at cost of accuracy. Keep divisors aligned with `N_SCAN` where possible.
- **lidarMinRange [m], lidarMaxRange [m]**: Range gating.
  - Tuning: Increase `lidarMinRange` (e.g., 2–3 m) to remove close artifacts on large vehicles; reduce `lidarMaxRange` to ignore very far, sparse returns if needed.

### IMU Settings
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **imuAccNoise, imuGyrNoise**: Continuous-time noise densities for accelerometer and gyroscope.
  - Tuning: Use datasheet random-walk specs or Allan variance results. Start with provided defaults; increase if the filter is overconfident (divergence), decrease if underconfident (sluggish response).
- **imuAccBiasN, imuGyrBiasN**: Bias random walk (drift) standard deviations.
  - Tuning: Increase if your IMU exhibits fast bias drift; decrease if high-grade IMU with stable bias.
- **imuGravity**: Local gravity magnitude.
  - Tuning: Use 9.81 or local value if precise.
- **imuRPYWeight**: Weight for IMU orientation prior in optimization.
  - Tuning: Larger values trust IMU more; too large can inject bias when IMU is noisy. Typical 0.01–0.1.

### Extrinsics (IMU→LiDAR or LiDAR→Base)
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **extrinsicRot [3x3 row-major]**: Rotation used to rotate IMU measurements into LiDAR frame.
- **extrinsicRPY [3x3 row-major]**: Additional RPY rotation applied to IMU orientation.
- **extrinsicTrans [x,y,z]**: Translation vector.
  - Tuning: Prefer accurate calibration (e.g., Kalibr, target-based methods). Incorrect extrinsics cause rolling motion artifacts, map bending, and poor convergence. Keep `extrinsicRot` orthonormal.

### LOAM Feature Extraction
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **edgeThreshold, surfThreshold**: Curvature thresholds for selecting edge and planar features.
  - Tuning: Higher thresholds select fewer, sharper features; lower thresholds select more features. Outdoors: start edge=1.0, surf=0.1; Indoors: consider slightly lower thresholds to increase features.
- **edgeFeatureMinValidNum, surfFeatureMinValidNum**: Minimum features per scan for a valid update.
  - Tuning: Reduce if your environment is feature-poor; increase to be stricter when data is rich.

### Voxel Filters
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **odometrySurfLeafSize [m]**: Voxel size for odometry surf feature downsampling.
- **mappingCornerLeafSize [m]**: Voxel size for corner features in mapping.
- **mappingSurfLeafSize [m]**: Voxel size for surf features in mapping.
  - Tuning: Outdoor: 0.3–0.4 m; Indoor: 0.1–0.2 m. Larger voxel sizes reduce CPU/memory but lose detail; smaller values improve accuracy but increase runtime and risk overfitting to noise.

### Robot Motion Constraints (for 2D robots which means adding prior to 3D motion)
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **z_tollerance [m]**: Max allowed Z excursion.
- **rotation_tollerance [rad]**: Max allowed roll/pitch/yaw.
  - Tuning: Keep large for full 3D platforms; limit for planar robots (e.g., z≈0.5–2.0, rotation≈0.1–0.2 rad) to stabilize estimates.

### CPU and Mapping Cadence
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **numberOfCores [int]**: Cores used by mapping optimization.
  - Tuning: Set to available cores; hyperthreads help but memory bandwidth can bottleneck.
- **mappingProcessInterval [s]**: Minimum time between mapping updates.
  - Tuning: Smaller interval = higher update rate and CPU usage. Typical 0.1–0.2 s.

### Local Submap and Key Frames(Surroundings)
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **surroundingkeyframeAddingDistThreshold [m]**: Min translation for adding a new keyframe.
- **surroundingkeyframeAddingAngleThreshold [rad]**: Min rotation for adding a new keyframe.
- **surroundingKeyframeDensity [m]**: Downsampling of surrounding keyframe poses.
- **surroundingKeyframeSearchRadius [m]**: Radius for scan-to-map optimization when loop closure is disabled.
  - Tuning: Reduce thresholds for slow motion/indoors to get denser keyframes; increase for highways to limit growth.

### Loop Closure
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **loopClosureEnableFlag [bool]**: Enable loop closure constraints.
- **loopClosureFrequency [Hz]**: Frequency to attempt loop closure.
- **surroundingKeyframeSize [int]**: Submap size used during loop closure.
- **historyKeyframeSearchRadius [m]**: Spatial proximity threshold for loop candidates.
- **historyKeyframeSearchTimeDiff [s]**: Temporal separation from current frame for loop candidates.
- **historyKeyframeSearchNum [int]**: Number of historical keyframes to fuse into submap.
- **historyKeyframeFitnessScore [float]**: ICP fitness threshold; smaller is better.
  - Tuning: If false positives occur, decrease `historyKeyframeSearchRadius` and `historyKeyframeFitnessScore` (e.g., 0.2–0.25). If loops are missed, increase radius and search size; ensure viewpoint overlap.

### Visualization (Global Map)
- Edit in: `lio_sam/config/tartan_params.yaml` (or `config/params.yaml`).
- **globalMapVisualizationSearchRadius [m]**: How far from current pose to visualize map.
- **globalMapVisualizationPoseDensity [m]**: Keyframe pose downsampling for visualization.
- **globalMapVisualizationLeafSize [m]**: Voxel size for global visualization clouds.
  - Tuning: Increase leaf size/density to reduce RViz load on large maps.

---

## Convert local pose (0,0,0) to real-world WGS84 (lat/lon) or UTM

You can map LIO-SAM poses to geodetic coordinates using `robot_localization`'s `navsat_transform_node` (already launched in `launch/run.launch.py`).

Files to edit
- Edit `lio_sam/config/ekf_params.yaml` under `navsat:` and `ekf_gps:`.

Step 1 — Configure NavSat and UTM outputs
- In `navsat:` set these keys as needed:
  - `publish_filtered_gps: true`  # publishes `gps/filtered` (WGS84 lat/lon/alt)
  - `broadcast_utm_transform: true`  # publishes TF from `utm` to `odom`
  - `wait_for_datum: true`  # optional; use if you want to set a custom datum
  - `zero_altitude: true`  # optional; force Z=0 if GPS altitude is unreliable

Step 2 — Set the datum (the mapping between local ENU and Earth)
- If `wait_for_datum: false` (default), the first valid GNSS fix initializes the local origin automatically. Then (0,0,0) corresponds to that first fix.
- If `wait_for_datum: true`, publish a datum on `/datum` once GNSS is available: You need to publish this topic when you record/collect the dataset, or write a script to publish this topic by yourself. This topic will determine the start position.

Step 3 — Launch and consume outputs
- Launch normally (the launch file already starts `navsat_transform_node` and `ekf_node` with `ekf_params.yaml`).
- After startup, you will have:
  - `gps/filtered` (sensor_msgs/NavSatFix): WGS84 latitude, longitude, altitude.
  - `odometry/gps` (nav_msgs/Odometry): ENU meters in the local frame.
  - TF `utm → odom` (when `broadcast_utm_transform: true`).

Getting coordinates
- WGS84 lat/lon: subscribe to `gps/filtered`.
- UTM Easting/Northing: transform your pose into the `utm` frame via TF. For example, query TF from `utm` to your pose frame (`base_footprint` or `odom`) and apply it; resulting XY are meters in the current UTM zone.

Tips
- The ENU pose depends on the chosen datum. Changing the datum shifts absolute lat/lon/UTM but preserves local geometry.
- If you need CSV, `script_export_gps_odom.py` logs `odometry/gps` (ENU). You can later convert ENU→WGS84 using `pyproj` with the same datum.

## Tuning Workflow (Practical Checklist)
1) Set the correct LiDAR model: `sensor`, `N_SCAN`, `Horizon_SCAN`, topics, and frames. Verify range gating.
2) Provide accurate IMU→LiDAR extrinsics: `extrinsicRot`, `extrinsicRPY`, `extrinsicTrans`.
3) Start with default IMU noise/bias; refine using Allan variance if available.
4) Begin with outdoor voxel sizes (0.3–0.4 m) and LOAM thresholds (edge 1.0, surf 0.1). For indoor, reduce voxel sizes and possibly curvature thresholds.
5) Choose keyframe thresholds and mapping interval based on platform speed and CPU budget.
6) Enable loop closure; adjust search radius and fitness if loops are missed or false constraints appear.
7) Only after stable operation, tighten thresholds for accuracy or relax for speed.

Symptoms → Knobs
- Unstable/oscillating pose: increase IMU noises/bias, increase voxel sizes, reduce feature counts.
- Sluggish response: decrease IMU noises, reduce voxel sizes slightly, lower keyframe thresholds.
- Map bends or rolls: check extrinsics; reduce IMU trust (`imuRPYWeight`).
- Loop false positives: lower `historyKeyframeFitnessScore`, reduce `historyKeyframeSearchRadius`.
- High CPU: increase `downsampleRate`, voxel sizes, `mappingProces...