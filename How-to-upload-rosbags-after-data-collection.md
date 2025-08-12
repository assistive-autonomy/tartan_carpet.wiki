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
  - Open the `<timestamap>_data_manager.log` inside the logs directory and search for these keywords:
    - `skipped sequences:` If found, this means these 
  - This also means the exported data was uploaded successfully to the S3, in this case
    to `exported-rosbag-data` bucket
- Open a new terminal and run `./runtime.sh aws s3 ls s3://rosbags-backup` The name of the recording should be listed.
  Verify either in the terminal logs or in the `.log file` inside the `logs` directory


## Troubleshooting

### I've accidentally killed `upload_rosbags` while an upload was in process

Delete the `compressed_rosbags` directory inside each rosbag recording (if any) in `/mnt/sata_ssd_raid/edinburgh`

Open the most recent `<timestamp>_rosbag_upload.log` file (or search through the terminal logs history) and verify which recordings have been successfully uploaded to the EIDf. You can do this by finding the log `Processing directory:` and scrolling down until you find another log `INFO: Upload completed in N seconds at X Gbps`. If the completion log is not found, this recording was interrupted. Take note of this recording directory name and delete the partly uploaded directory inside eidf-vm.
  For example, let's say you have two recordings in the vehicle SSD in `/mnt/sata_ssd_raid/edinburgh/`:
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

  Then you accidentally killed the upload process, you searched in the latest `<timestamp>_rosbag_upload.log` file and found `recording_B` was interrupted. This means there will be a compressed directory inside `recording_B`

 ```bash
     .
     .
     .
    recording_B
     ├── recording_B_0.mcap
     ├── recording_B_1.mcap
     ├── recording_B_2.mcap
     ├── recording_B_3.mcap
     └── compressed_rosbags/
 ```
 Delete the `compressed_rosbags` directory and then log in inside EDIF-VM and remove `recording_B` from `/mnt/vdb/data` (default directory where uploads are stored).

 While all of this is happening, `dataset_creator` should be working in the background making `recording_A` a Segments.ai dataset or doing its S3 backup. 

 