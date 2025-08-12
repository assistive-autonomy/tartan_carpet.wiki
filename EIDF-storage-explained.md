The 100TB SSD is mounted in `/mnt/vdb` inside the EIDF virtual machine and contains the following directories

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

- `data`: Main directory for saving rosbags recordings
- `exported_data`: Main directory to save exported data from rosbags
- `lost+found`: More info [here](https://unix.stackexchange.com/questions/18154/what-is-the-purpose-of-the-lostfound-folder-in-linux-and-unix)
- `rosbags_for_testing`: Random rosbags recording used for testing tartan_forklift `data_manager` and `dataset_creator` scripts
- `test_data` , `test_exported_data`: Analogs to `data` and `exported_data` directories used to test `tartan_forklift` 