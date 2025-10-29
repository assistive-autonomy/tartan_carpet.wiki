Before performing a data gathering run:

## Inside Garage
1. Connect the server to the 5 G router
1. **(Automated)** _Mount the SATA SSD sudo mount /dev/vg01/recorded_datasets /mnt/sata_ssd_raid_
1. Run `./scripts/av_session.sh` (Script which runs a tmux setup with everything pre-configured)
1. **(Automated)** _Open another two terminals and run ptp4l and phc2sys commands, wait 5-10 secs_
   - _sudo ptp4l -f /etc/linuxptp/automotive-master-4-interfaces.cfg -i enp18s0f0 -i enp18s0f1 -i enp18s0f2 -i enp18s0f3 --step_threshold=1 -m_
   - _sudo phc2sys -w -s CLOCK_REALTIME -c enp18s0f0 -c enp18s0f1 -c enp18s0f2  -c enp18s0f3 -O 0 --transportSpecific=1 -m_
1. Run `./run_sensors.sh` (Docker compose launching all sensor drivers)
   - **Note**: Sensors may have to be started twice since camera configuration may not be loaded correctly first time, which is essential for camera/lidar synchronisation.

## Before departure

1. DBW will complain about calibration if the main battery was disconnected, do a short "calibration lap" for a few minutes.
1. Ensure you have GPS signal and av_ntrip says it's all okay
1. Record a mock rosbag `record_rosbag.sh -n test_before_departure`
    - On the recorded bag do `ros2 bag info <name> | grep  -E  'points|camera/image_*|tf_static` and see if the count of messages +- match the duration of the rosbag
1. Approach the starting line, start recording and allow the car to be static for around 15 secs `record_rosbag.sh -n <from>-<to>`

