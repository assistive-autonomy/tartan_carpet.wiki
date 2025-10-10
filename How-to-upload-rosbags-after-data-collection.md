## Glossary
**Rosbag recording**: A folder that contains all `.mcap` rosbag split files along with a `metadata.yaml` file.

**Dataset**: A Segments.ai dataset consisting of multiple _sequences_, where each sequence maps directly to a single rosbag split from a rosbag recording

## Requirements
- Ensure the vehicle's server has SSH access to your user in the EIDF-VM.

  - Copy the contents of `~/.ssh/id_ed25519.pub` to your EIDF account via the portal
    - Follow the "Adding the new SSH Key to your account via the Portal" section in the EIDF's [documentation](https://docs.eidf.ac.uk/access/ssh/)
  - Define an SSH alias in `~/.ssh/config` to access the EIDF-VM, if you haven't. 
    Add these two aliases to the `config` file and make sure to `User` points to your EIDF-VM username
    ```bash
    Host eidf-gateway
      HostName eidf-gateway.epcc.ed.ac.uk
      User <your_eidf_username>
      IdentityFile ~/.ssh/id_ed25519
  
    Host eidf-vm
      HostName 10.24.7.130
      User <your_eidf_username>
      IdentityFile ~/.ssh/id_ed25519
      ProxyJump eidf-gateway
    ```
## 1. BEFORE YOU DO ANYTHING: Start the `data_manager`

- Log in to the **EIDF-VM**.
- Make sure tartan_forklift is cloned and cd into its directory.
- Ensure you have set up the `tartan_forklift` keys as described in the [Usage guide](https://github.com/ipab-rad/tartan_forklift/tree/new-sensors-configuration?tab=readme-ov-file#usage-guide).
- Use the **admin** S3 account keys and secret from the EIDF Project [dashboard](https://portal.eidf.ac.uk/project/view/eidf150).
- Set the following environment variables in your `dataset_keys.env` :
  ```bash
  AWS_BUCKET_NAME=exported-rosbag-data
  AWS_ROSBAG_BACKUP_BUCKET_NAME=rosbags-backup
  ```

Start the `data_manager`:
```bash
cd /your_path/tartan_forklift
./runtime.sh data_manager
```

---

## 2. Upload the rosbags

- Log in to the vehicle's server.
- Default upload sources:
  - `/mnt/sata_ssd_raid/edinburgh` (vehicle server)
  - `/mnt/vdb/data` (EIDF-VM)

If you need a different location, update `upload_rosbags/upload_config.yaml`.

Activate the Python environment:
```bash
source ~/python_default/bin/activate
```

Start the upload:
```bash
cd ~/tartan_forklift
python3 -m upload_rosbags.upload_rosbags   --config ./upload_rosbags/upload_config.yaml   --lftp-password <lxo_user_password>
```

---

## 3. What happens next

When a rosbag recording is fully uploaded, the `data_manager` (on the EIDF-VM) detects it and automatically:
- Creates a dataset in Segments.ai.
- Backs up the rosbag to S3.

---

## 4. Timings and monitoring

On average, uploading data takes around one hour per terabyte. After the upload completes, the dataset creation process in Segments.ai and the rosbag backup to S3 can take more than six hours per rosbag recording to finish. Once these steps are complete, a log file is saved in the `logs/` directory, and the `data_manager` returns to an idle state, waiting for the next recording to be detected.

After the dataset is created, the terminal will display a summary showing how many rosbag splits were successfully exported to Segments.ai.

It is recommended to monitor the process periodically to catch any non-recoverable errors early.

## 5. Do the checks

- Verify if a new dataset is available in Segments.ai.
  - Additionally, open the `<timestamap>_data_manager.log` inside the logs directory and search for these logs keywords:
    - `skipped sequences:` If found, there should be a list of the sequences there were not able to be converted to a Segments.ai sample
     - Take note of the issues for further debugging
- Open a new terminal and run `./runtime.sh aws s3 ls s3://exported-rosbag-data`. The name of the recording export should be listed. This should be consistent with the dataset name in Segments.ai.
- Open a new terminal and run `./runtime.sh aws s3 ls s3://rosbags-backup`. The name of the recording should be listed.

## Troubleshooting

### I accidentally killed `upload_rosbags` while an upload was in progress

Open the most recent `<timestamp>_rosbag_upload.log` file (or search through the terminal log history) and check which recordings were successfully uploaded to the EIDF. You can do this by finding the log entry `Processing directory:` and scrolling down until you see `INFO: Upload completed in N seconds at X Gbps`. If there is no completion log for a given recording, that recording was interrupted. Take note of the interrupted recording’s directory name and DELETE the partially uploaded directory from the EIDF-VM at `/mnt/vdb/exported_data`.

You also need to DELETE the `compressed_rosbags` directory inside the interrupted rosbag recording directory on the vehicle’s server.

Additionally, before re-running `upload_rosbags`, remove any successfully uploaded recordings from the vehicle’s SSD to avoid uploading duplicates that are already stored on the EIDF-VM.

For example, if you have two recordings on the vehicle SSD under `/mnt/sata_ssd_raid/edinburgh/`:

```bash
recording_A
    ├── recording_A_0.mcap
    ├── recording_A_1.mcap
    └── recording_A_2.mcap

recording_B
    ├── recording_B_0.mcap
    ├── recording_B_1.mcap
    ├── recording_B_2.mcap
    └── recording_B_3.mcap
```

If you accidentally killed the upload process and found in the latest `<timestamp>_rosbag_upload.log` that `recording_B` was interrupted, there will be a compressed directory inside it:

```bash
recording_B
    ├── recording_B_0.mcap
    ├── recording_B_1.mcap
    ├── recording_B_2.mcap
    ├── recording_B_3.mcap
    └── compressed_rosbags/
```

Delete the `compressed_rosbags` directory and then log in to the EIDF-VM to DELETE `recording_B` from `/mnt/vdb/data` (default directory where uploads are stored).

To resume, delete `recording_A` from the vehicle’s SSD (`/mnt/sata_ssd_raid/edinburgh`) and run `upload_rosbags` again.

While you are doing this, `dataset_creator` may still be running in the background, either creating a Segments.ai dataset from `recording_A`, performing its S3 backup, or processing a recording that has already finished.

### Data manager crashes midway

If the data manager crashes, you need to manually trigger each module in the data pipeline (`tartan_rosbag_exporter`, `create_dataset`, and `s3_backup_agent`) for every recording that was interrupted or not yet processed.

Check the latest `<timestamp>_data_manager.log` to find the point of failure.

Note: The following commands should be run inside the Docker container.

#### If the process crashes at Rosbag export

You will know this if the last `INFO` log is:

```
INFO: New recording found: <your_rosbag_recording_path>, extracting data...
```

Run `tartan_rosbag_exporter` manually:

```bash
ros2 run ros2_bag_exporter bag_exporter --ros-args \
  -p rosbags_directory:=./rosbags/<your_recording_directory> \
  -p output_directory:=./exported_data \
  -p config_file:=./config/av_sensor_export_config.yaml
```

Depending on the size of the recording, this process may take several hours.

When it finishes, the name of the directory where the rosbag was exported will be displayed. The format will be `<recording_name>-<timestamp>`.
For example:  
If the recording is `2025_12_03-13_10_05_recording_A`, the exported directory will be `recording_A_2025_12_03-13_10_05`.

Make a note of this path for the next steps.

#### If the process crashes at Dataset creation

Follow these steps:

- In Segments.ai, remove the created dataset. This will usually be at the top of the dashboard, but double-check.
- Delete the exported directory inside `/mnt/vdb/exported_data/`.

Then run `dataset_creator` manually:

```bash
dataset_creator --export_directory ./exported_data/<your_exported_directory>   --recording_directory ./rosbags/<your_recording_directory>   --dataset_attributes_file ./config/dataset_attributes.json
```

### Doing an S3 backup

Since `s3_backup_agent` runs in parallel while datasets from other recordings are being created, you will need to check the logs to see which recordings were not fully backed up.

Search for:

```
INFO: Enqueuing /opt/ros_ws/rosbags/<your_recording> for S3 backup
```

and check the upload progress:

```
[BackupAgent] Uploading <your_recording> [current/total] ...
```

For example, if `data_manager` enqueued the recording `2025_08_12-12_22_49_meadows`:

```bash
INFO: Enqueuing /opt/ros_ws/rosbags/2025_08_12-12_22_49_meadows for S3 backup
```

and the logs show the last upload was 6/32:

```bash
2025-08-12 22:20:25 DEBUG: [BackupAgent] 2025_08_12-12_22_49_meadows [5/32] uploaded in 100.83 s at 684.97 Mbps
2025-08-12 22:20:25 DEBUG: [BackupAgent] Uploading 2025_08_12-12_22_49_meadows  [6/32] ...
```

then this recording needs to be backed up again.

Run:

```bash
s3_backup_agent --recordings_list /opt/ros_ws/rosbags/2025_08_12-12_22_49_meadows
```

Since the script accepts a list of recordings, you can identify all remaining unbacked recordings and provide them at once. Always use absolute paths. It is best to run this command after completing both rosbag export and dataset creation.


## Create a Dataset manually (old way just for context and reference)

#### Export your ROS bags

The modules expect exported data before creating a sample. You can export your rosbags with the following command:

```bash
cd /opt/ros_ws

ros2 run ros2_bag_exporter bag_exporter --ros-args \
  -p rosbags_directory:=./rosbags/<my_recording_directory> \
  -p output_directory:=./exported_data \
  -p config_file:=./config/av_sensor_export_config.yaml
```

The [config/av_sensor_export_config.yaml](./config/av_sensor_export_config.yaml) is the default config file that tells `ros2_bag_exporter` which sensor topics and data formats to use.

The exporter will create a directory inside `exported_data/`. This directory will contain:

- Extracted point clouds (`.pcd`)
- Images (`.jpg`)
- `export_metadata.yaml`

We'll refer to this directory as `<data_directory>`.

#### Add a multi-sensor sequence sample

Create a new dataset on the Segments.ai platform if you haven't already. For consistency, name the dataset exactly the same as your exported `<data_directory>` directory. On Segments.ai, datasets follow the format `organisation_name/dataset_name`. Therefore, your full `dataset_name` should be `UniversityOfEdinburgh/<data_directory>_name`, where `UniversityOfEdinburgh` is the organisation name currently in use. This naming convention helps keep your exported data and Segments.ai datasets aligned.

1. **Extract the Ego Trajectory from the ROSbag**

    ```bash
    generate_ego_trajectory <my_path_to_rosbag.mcap> <data_directory>
    ```

    A `.tum` file with the same name as your rosbag should appear in `<data_directory>`.

2. **Upload Data to S3**

    To upload the extracted data to either EIDF or Segments.ai AWS S3, run:

    ```bash
    upload_data <dataset_name> <data_directory> eidf
    # Or
    upload_data <dataset_name> <data_directory> segments
    ```

    If no S3 organisation is specified, `eidf` is used by default.

    After the upload, you should see an `upload_metadata.json` file inside `<data_directory>`.

3. **Add a multi-sensor sample to Segments.ai**

    Run the script:

    ```bash
    add_segmentsai_sample <dataset_name> <sequence_name> <data_directory>
    ```

    where:

    - `<dataset_name>`: The full dataset name on Segments.ai
    - `<sequence_name>`: Desired sequence name for the multi-sensor sample
        - Ensure the sequence name is unique within your dataset; otherwise, the sample will not be uploaded
    - `<data_directory>`: Directory with the extracted rosbags and metadata files

If successful, you will see your new sequence listed in the _Samples_ tab on your dataset page.