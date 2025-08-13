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

* **`data`** – Main storage location for rosbag recordings.
* **`exported_data`** – Stores data exported from rosbags.
* **`lost+found`** – Standard Linux directory for recovered files; see [[this explanation](https://unix.stackexchange.com/questions/18154/what-is-the-purpose-of-the-lostfound-folder-in-linux-and-unix)](https://unix.stackexchange.com/questions/18154/what-is-the-purpose-of-the-lostfound-folder-in-linux-and-unix).
* **`rosbags_for_testing`** – Contains sample rosbags used for testing `tartan_forklift` scripts (`data_manager` and `dataset_creator`).
* **`test_data`** / **`test_exported_data`** – Dedicated testing directories. Use these instead of `data` and `exported_data` when developing new features on `tartan_forkift` to avoid playing with production data.