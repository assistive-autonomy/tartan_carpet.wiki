This page describes different ways to run a simulation with Autoware

# Autoware + AWSIM_LABS walkthrough

This guide largely stems from [this official guide](https://autowarefoundation.github.io/AWSIM-Labs/main/GettingStarted/QuickStartDemo/)

#### DDS configuration

In order to run AWSIM Labs with the best performance and without hogging the network, please follow the steps below.

Add the following lines to `~/.bashrc`:
```bash
if [ ! -e /tmp/cycloneDDS_configured ]; then
    sudo sysctl -w net.core.rmem_max=2147483647
    sudo sysctl -w net.ipv4.ipfrag_time=3
    sudo sysctl -w net.ipv4.ipfrag_high_thresh=134217728     # (128 MB)
    sudo ip link set lo multicast on
    touch /tmp/cycloneDDS_configured
fi
```

Every time you restart your machine and open a new terminal, the above commands will be executed.

Until you restart the machine, they will not be executed again.

#### CycloneDDS configuration

Save the following as `cyclonedds.xml` whereever you find most appropriate:
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<CycloneDDS xmlns="https://cdds.io/config" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="https://cdds.io/config https://raw.githubusercontent.com/eclipse-cyclonedds/cyclonedds/master/etc/cyclonedds.xsd">
    <Domain Id="any">
        <General>
            <Interfaces>
                <NetworkInterface name="lo" priority="default" multicast="default" />
            </Interfaces>
            <AllowMulticast>default</AllowMulticast>
            <MaxMessageSize>65500B</MaxMessageSize>
        </General>
        <Internal>
            <SocketReceiveBufferSize min="10MB"/>
            <Watermarks>
                <WhcHigh>500kB</WhcHigh>
            </Watermarks>
        </Internal>
    </Domain>
</CycloneDDS>
```

Add the following lines to `~/.bashrc`:

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI=/path to your config file/cyclonedds.xml
```

>[!note]
>You should use the absolute path to the cyclonedds.xml file.

>[!warning]
>A system restart is required for these changes to work.

>[!warning]
>**DO NOT** set `export ROS_LOCALHOST_ONLY=1`, CycloneDDS configuration will be enough.


#### Downloading Autoware

1. Create a project directory somewhere if you don't want to clutter up your home directory, for example, `/home/<your user>/ipab`.
	```bash
	cd
	mkdir ipab
	cd ipab
	```
2. Create a maps directory
	```bash
	mkdir autoware_maps
	```
3. Download `map files (pcd, osm)` and unzip them into `autoware_map`. 
	- [map files (pcd, osm)](https://github.com/tier4/AWSIM/releases/download/v1.1.0/nishishinjuku_autoware_map.zip)
4. Clone [Autoware](https://github.com/autowarefoundation/autoware).
	```bash
	git clone https://github.com/autowarefoundation/autoware.git
	cd autoware
	```

#TODO Make sure that both steps are actually required, and that simply running the setup doesn't also give you the data folder

7. To configure the environment, run:
	```bash
	sudo ./setup-dev-env.sh -y docker
	```
	From my experience, if this fails it's because you already have the required dependencies, however if it doesn't work past this point then action any fail here.
	
	This seems to download the artifacts in a weird place, so run
	 ```bash
	./setup-dev-env.sh -y download_artifacts
	```
	To download them to `/home/<your user>/autoware_data`. Then, move `/home/<your user>/autoware_data` to `/home/<your user>/ipab/autoware_data`
8. To launch the docker container, run:
	```bash
	./docker/run.sh --devel
	```
9. Then, navigate to the workspace with
	```bash
	cd ..
	cd workspace
	```
10. Create the `src` directory and clone external dependent repositories into it.
	```bash
	mkdir src
	vcs import src < autoware.repos
	```
11. Install dependent ROS packages.
	```bash
	source /opt/ros/humble/setup.bash
	rosdep update
	rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO
	```
12. Build the workspace.
	```bash
	colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
	```

#### Downloading AWSIM_LABS

*This is currently untested, only copied*
1. Install Nvidia GPU driver (skip if already installed)
	- Add Nvidia driver to apt repository
		```bash
		sudo add-apt-repository ppa:graphics-drivers/ppa
		sudo apt update
		```
	- Install the recommended version of the driver
		```bash
		sudo ubuntu-drivers autoinstall
		
		# or install a specific version (following was tested)
		sudo apt install nvidia-driver-545
		```
	- Reboot your machine to allow your system to detect the installed driver
		```bash
		sudo reboot
		```
	- Open terminal and check if the nvidia-smi command is available and outputs summary similar to the one presented below:
		```bash
			$ nvidia-smi
			+---------------------------------------------------------------------------------------+
			| NVIDIA-SMI 545.23.08              Driver Version: 545.23.08    CUDA Version: 12.3     |
			|-----------------------------------------+----------------------+----------------------+
			| GPU  Name                 Persistence-M | Bus-Id        Disp.A | Volatile Uncorr. ECC |
			| Fan  Temp   Perf          Pwr:Usage/Cap |         Memory-Usage | GPU-Util  Compute M. |
			|                                         |                      |               MIG M. |
			|=========================================+======================+======================|
			|   0  NVIDIA GeForce RTX 4080        On  | 00000000:08:00.0  On |                  N/A |
			|  0%   36C    P8              12W / 320W |   5456MiB / 16376MiB |      2%      Default |
			|                                         |                      |                  N/A |
			+-----------------------------------------+----------------------+----------------------+
			...
		```

*This step also hasn't been tested, only copied*

2. Install Vulkan graphics library (skip if already installed)
	- Update the environment:
		```bash
		sudo apt update
		```
	- Install the library:
		```bash
		sudo apt install libvulkan1
		```

*All I did was this, as I already had nvidia drivers and vulkan*

3. Create a folder for AWSIM inside your project directory, e.g. `~/ipab/awsim`
	```bash
	cd ~/ipab
	mkdir awsim
	```
4. Download the AWSIM demo binary
	- Download the latest release from [here](https://github.com/autowarefoundation/AWSIM-Labs/releases) (*tested version is v1.6.0*)
	- Unzip the downloaded file into `~/ipab/awsim`
	- If the file is not executable, make it executable using the UI or by running
		```bash
		chmod +x <path to AWSIM folder>/awsim_labs.x86_64
		```

#### Final setup

1. Inside the `autoware/docker/run.sh` file, make the following change.
	- Initial file at the very bottom (at time of writing):
		```bash
		docker run -it --rm --net=host ${GPU_FLAG} ${USER_ID} ${MOUNT_X} \
        -e XAUTHORITY=${XAUTHORITY} -e XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR -e NVIDIA_DRIVER_CAPABILITIES=all \
        -e TZ="$(cat /etc/timezone)" \
        ${WORKSPACE} ${MAP} ${DATA} ${IMAGE} \
        ${LAUNCH_CMD}
		```
	- Edited file:
		```bash
		docker run -it --rm --net=host ${GPU_FLAG} ${USER_ID} ${MOUNT_X} \
        -e XAUTHORITY=${XAUTHORITY} \
        -e XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR \
        -e NVIDIA_DRIVER_CAPABILITIES=all \
		  --device=/dev/dri \
		  -v /home/<YOUR_USER>/ipab/awsim:/awsim:ro \
		  -e TZ="$(cat /etc/timezone)" \
        ${WORKSPACE} ${MAP} ${DATA} ${IMAGE} \
        ${LAUNCH_CMD}
		```
		Remember to change <YOUR_USER> appropriately
		
		Here, I needed to add `--device=/dev/dri` because rviz wasn't using my GPU, and `-v /home/<your username>/ipab/awsim:/awsim:ro` to copy the awsim folder into the container
2. Inside `~ipab/autoware`, add the following files.
	- `run_devel.sh` (runs the docker container in development mode)
	```bash
	./docker/run.sh --devel \
		--map-path ~/ipab/autoware_map \
		--data-path ~/ipab/autoware_data
	```
	- `run_nishishinjuku_awsim.sh` (essentially just a place to put the launch command)
	```bash
	source install/setup.bash

	ros2 launch autoware_launch e2e_simulator.launch.xml \
	    vehicle_model:=awsim_labs_vehicle \
	    sensor_model:=awsim_labs_sensor_kit \
	    map_path:=/autoware_map/nishishinjuku_autoware_map \
	    launch_vehicle_interface:=true \
	    use_sim_time:=true
	```

#### Launching the demo

1. Launch awsim_labs
	- Open a new terminal
	- Navigate to autoware within your project directory e.g. `~/ipab/autoware`
	- Run `./run_devel.sh` to launch the container
	- Use the command `cd ../awsim` to navigate to your awsim folder within the container
	- Execute `awsim_labs.x86_64`
	- It can take a while to launch, so please wait until you see a view similar to this:
	![[awsim_default_view.png.png]]
2. Launch autoware
	- Open a new terminal
	- Navigate to autoware within your project directory e.g. `~/ipab/autoware`
	- Run `./run_devel.sh` to launch the container
	- Use the command `cd ../workspace` to navigate to the workspace within the container
	- Run `./run_nishishinjuku_awsim.sh` to launch autoware with awsim 

# Autoware + scenario_simulator_v2 walkthrough

