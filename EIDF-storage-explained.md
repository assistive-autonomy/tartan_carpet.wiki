The 100TB SSD is mounted in `/mnt/vdb` inside the EIDF virtual machine

```bash

hectorc@eidf150-main:/mnt/vdb$ ls -lah
total 56K
drwxrwsr-t  9 root    admin 4.0K Aug 12 14:52 .
drwxr-xr-x  3 root    root  4.0K Jun 28  2024 ..
drwxrws--- 23 hectorc admin  12K Aug 12 15:03 data
drwxrwsr-x  6 hectorc admin 4.0K Aug 12 14:52 exported_data
drwxrws---  2 root    admin  16K Jun 28  2024 lost+found
drwxrwsr-x  3 hectorc admin 4.0K Aug 11 20:00 test_data
drwxrwsr-x  4 hectorc admin 4.0K Aug 11 18:45 test_exported_data
drwxrwsr-x  3 hectorc admin 4.0K Aug 10 22:29 test_rosbags

hectorc@eidf150-main:/mnt/vdb$ grep admin /etc/group
admin:x:118:hectorc,alex
```
