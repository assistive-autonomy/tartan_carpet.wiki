# How to trigger the Data pipeline

1. Run the data_manager
- Log in to the EIDF-VM.
- Ensure you have set up the `tartan_forklift` keys as described in the Usage guide.
- Use the admin S3 account keys and secret from the EIDF Project dashboard.
- Set the following environment variables:

AWS_BUCKET_NAME=exported-rosbag-data
AWS_ROSBAG_BACKUP_BUCKET_NAME=rosbags-backup

- Start the data_manager:
cd /your_path/tartan_forklift
./runtime.sh data_manager


2. Upload the rosbags
- Log in to the vehicle's server.
- Default upload directories:
  - /mnt/sata_ssd_raid/edinburgh (vehicle server)
  - /mnt/vdb/data (EIDF-VM)

If you need a different location, update upload_rosbags/upload_config.yaml.

- Activate the Python environment:
source ~/python_default/bin/activate

- Start the upload:
cd ~/tartan_forklift
python3 -m upload_rosbags.upload_rosbags \
    --config ./upload_rosbags/upload_config.yaml \
    --lftp-password <lxo_user_password>


3. After upload
- Once a rosbag is fully uploaded, the data_manager will detect it and automatically:
  - Create a dataset in Segments.ai
  - Backup the rosbag to S3


4. Timings and monitoring
- Upload speed: ~1 hour per TB
- Dataset creation + backup: 6+ hours
- Logs saved in logs directory when complete
- Monitor periodically in case of errors
- After each dataset creation, the terminal will display a summary of successfully exported rosbag splits
"""

# Save to file
file_path = "/mnt/data/data_pipeline_usage.txt"
with open(file_path, "w") as f:
    f.write(readme_content)

file_path
