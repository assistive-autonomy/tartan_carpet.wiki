## 1. Start the `data_manager`

- Log in to the **EIDF-VM**.
- Ensure you have set up the `tartan_forklift` keys as described in the [Usage guide](https://github.com/ipab-rad/tartan_forklift?tab=readme-ov-file#usage-guide).
- Use the **admin** S3 account keys and secret from the EIDF Project [dashboard](https://portal.eidf.ac.uk/project/view/eidf150).
- Set the following environment variables:
  ```bash
  export AWS_BUCKET_NAME=exported-rosbag-data
  export AWS_ROSBAG_BACKUP_BUCKET_NAME=rosbags-backup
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

- Upload speed: ~**1 hour per TB**.
- Dataset creation + rosbag backup: **6+ hours**.
- On completion:
  - A log file is saved in the `logs/` directory.
  - The `data_manager` remains idle until the next recording is detected.
- Monitor periodically in case a non-recoverable error occurs.
- After each dataset creation, the terminal shows a summary of how many rosbag splits were successfully exported to Segments.ai.
