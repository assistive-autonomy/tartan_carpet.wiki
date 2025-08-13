# EDIF SSD storage

The 100 TB SSD is mounted at `/mnt/vdb` inside the EIDF virtual machine and contains the following directories:

```bash
$ ls -lah /mnt/vdb
total 56K
drwxrwsr-t  9 root    admin 4.0K Aug 12 14:52 .
drwxr-xr-x  3 root    root  4.0K Jun 28  2024 ..
drwxrws--- 23 hectorc admin  12K Aug 12 15:03 data
drwxrwsr-x  6 hectorc admin 4.0K Aug 12 14:52 exported_data
drwxrws---  2 root    admin  16K Jun 28  2024 lost+found
drwxrwsr-x  3 hectorc admin 4.0K Aug 10 22:29 rosbags_for_testing
drwxrwsr-x  3 hectorc admin 4.0K Aug 11 20:00 test_data
drwxrwsr-x  4 hectorc admin 4.0K Aug 11 18:45 test_exported_data
```

- `data`: Main storage location for rosbag recordings.
- `exported_data`: Stores data exported from rosbags.
- `lost+found`: Standard Linux directory for recovered files; see [[this explanation](https://unix.stackexchange.com/questions/18154/what-is-the-purpose-of-the-lostfound-folder-in-linux-and-unix)](https://unix.stackexchange.com/questions/18154/what-is-the-purpose-of-the-lostfound-folder-in-linux-and-unix).
- `rosbags_for_testing`: Contains sample rosbags used for testing `tartan_forklift` scripts (`data_manager` and `dataset_creator`).
- `test_data` / `test_exported_data`:  Dedicated testing directories. Use these instead of `data` and `exported_data` when developing new features on `tartan_forkift` to avoid playing with production data.

## EIDF S3 storage

To run the following commands (or any other `aws` CLI command), open a `tartan_forklift` Docker with `runtime.sh bash`

Run `aws s3 ls`, you will see the following S3 buckets:

```bash
2025-06-10 16:04:44 exported-rosbag-data
2025-05-02 16:03:30 rosbags-backup
2025-07-07 11:42:47 test-exported-rosbag-data
2025-07-01 16:17:11 test-rosbags-backup
```

- `exported-rosbag-data`: Bucket where the exported data of a recording is stored so Segments.ai can have access to images and point clouds. This should be an exact mirror of `/mnt/vdb/exported_data` on the EIDF's SSD. All files listed here map directly to a Dataset in Segments.ai

- `rosbags-backup`: Bucket for storing all rosbag recordings. This should be an exact mirror of `/mnt/vdb/data` on the EIDF's SSD

See this [guide](https://docs.eidf.ac.uk/services/s3/) from EIDF about S3 for further reference

### Search through an S3 bucket

Let's say you want to see what files are in `exported-rosbag-data`

Run `aws s3 ls s3://exported-rosbag-data`

```bash
aws s3 ls s3://exported-rosbag-data
                           PRE arthurs_seat_loop_2025_03_25-12_47_53/
                           PRE dean_village-st_andrew_sq_2025_04_03-13_28_34/
                           PRE leith-stockbridge_2025_07_29-12_46_24/
                           PRE meadows_2025_08_11-12_33_23/
                           PRE meadows_2025_08_12-12_22_49/
```


