## Create a Map with Rosbags and LIO-SAM

Create a `workspace` directory and download the following repositories:

0. `mkdir ~/workspace && cd ~/workspace`
1. `git clone -b init-config https://github.com/ipab-rad/lio_sam.git`
2. `git clone https://github.com/ipab-rad/av_tools.git`
3. `git clone -b offline-test https://github.com/ipab-rad/av_car_description.git`

Each repository contains `dev.sh` and `runtime.sh` scripts for launching Docker containers with all the required code and dependencies, in development and runtime modes, respectively. On first run, the Docker container will be built automatically.

We use Cyclone DDS for our ROS RMW implementation. Create a `cyclone_dds.xml` file in your home directory (`~/`) with the following content:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<CycloneDDS xmlns="https://cdds.io/config">
    <Domain Id="any">
        <Internal>
            <SocketReceiveBufferSize min="15MB"/>
        </Internal>
    </Domain>
</CycloneDDS>
```

And increase the minimum receive buffer

```
sudo sysctl -w net.core.rmem_max=2147483647
```



You will need four terminals to run the full mapping pipeline.

### Terminal 1: Publish the Vehicle's TF Tree

```bash
cd ~/workspace/av_car_description

./runtime.sh -l ~/cyclone_dds.xml
# [INFO] [robot_state_publisher-1]: process started with pid [59]
# [INFO] [joint_state_publisher-2]: process started with pid [61]
# [robot_state_publisher-1] [INFO] ... got segment base_footprint
# [robot_state_publisher-1] [INFO] ... got segment base_link
# [robot_state_publisher-1] [INFO] ... got segment camera_fsp_l_mount
# [robot_state_publisher-1] [INFO] ... got segment camera_fsp_l_optical
# [robot_state_publisher-1] [INFO] ... got segment camera_fsp_l_sensor
```



### Terminal 2: Play the Rosbag

Ensure your rosbags are located inside the `~/rosbags` directory.

```bash
cd ~/workspace/av_tools

# Launch the Docker container
./dev.sh -l -p ~/rosbags

# Inside the container
ros2 bag play --clock 100 --read-ahead-queue-size 10000 -p ./rosbags/<your_rosbag.mcap> \
  --remap /tf:=/tf_null /tf_static:=/tf_static_null
```

The rosbag will start in paused mode. Press the spacebar to play it and let it run for about two seconds to ensure all required topics are active.

A machine with at least 32 GB of RAM should handle a `--read-ahead-queue-size` of 10000. Lower this value if you experience issues.

### Terminal 3: Run LIO-SAM

Launch the Docker container and build the ROS packages:

```bash
cd ~/workspace/lio_sam

./dev.sh
# If you do not have an NVIDIA GPU:
# ./dev.sh --no-nvidia
```

Once inside the Docker container, build the workspace:

```bash
colcon_build
```

### Terminal 4: Save the Map

Once the rosbag playback has completed, you can save the map using a ROS service call.

Open a new `lio_sam` Docker container:

```bash
cd ~/workspace/lio_sam
./dev.sh
```

Then call the map saving service:

```bash
ros2 service call /lio_sam/save_map lio_sam/srv/SaveMap \
  "{resolution: 0.2, destination: /maps/<desired_name>}"
```

The `.pcd` files will be saved inside the `maps` directory of the `lio_sam` repository, under the specified `<desired_name>` folder.

