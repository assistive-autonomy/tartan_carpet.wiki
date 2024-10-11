```                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           
root@lxo:/mnt# sudo apt install lvm2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             
...
root@lxo:/mnt# lvs
  LV                VG   Attr       LSize    Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  data_ssd          vg00 -wi-------  446.74g                                                    
  docker            vg00 -wi------- <268.05g                                                    
  home              vg00 -wi-------   10.00g                                                    
  root              vg00 -wi-------   10.00g                                                    
  swap0             vg00 -wi-------    4.00g                                                    
  recorded_datasets vg01 -wi-------    4.19t                                                    
root@lxo:/mnt# sudo vgscan
  Found volume group "vg01" using metadata type lvm2
  Found volume group "vg00" using metadata type lvm2
root@lxo:/mnt# sudo vgchange -ay
  1 logical volume(s) in volume group "vg01" now active
  5 logical volume(s) in volume group "vg00" now active
root@lxo:/mnt# sudo lvdisplay
  --- Logical volume ---
  LV Path                /dev/vg01/recorded_datasets
  LV Name                recorded_datasets
  VG Name                vg01
  LV UUID                vSLXgK-dQLK-3QYu-hn0d-3hsx-zlCG-TqweyA
  LV Write Access        read/write
  LV Creation host, time core5.vp.five.ai, 2019-05-15 16:53:18 +0100
  LV Status              available
  # open                 0
  LV Size                4.19 TiB
  Current LE             1098849
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     768
  Block device           252:0
   
  --- Logical volume ---
  LV Path                /dev/vg00/swap0
  LV Name                swap0
  VG Name                vg00
  LV UUID                0xlIg4-FzdV-2Vum-yfeG-hsJE-wvyB-BwA8lh
  LV Write Access        read/write
  LV Creation host, time core5.vp.five.ai, 2019-05-15 15:26:35 +0100
  LV Status              available
  # open                 0
  LV Size                4.00 GiB
  Current LE             1024
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           252:1
   
  --- Logical volume ---
  LV Path                /dev/vg00/root
  LV Name                root
  VG Name                vg00
  LV UUID                m4XLa7-HRos-JPvb-0Fv6-2vOm-1aIX-6YKMcl
  LV Write Access        read/write
  LV Creation host, time core5.vp.five.ai, 2019-05-15 15:26:35 +0100
  LV Status              available
  # open                 0
  LV Size                10.00 GiB
  Current LE             2560
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           252:2
   
  --- Logical volume ---
  LV Path                /dev/vg00/docker
  LV Name                docker
  VG Name                vg00
  LV UUID                tFz3tl-ql7B-KkKA-72My-s8YX-EX67-jTsZGF
  LV Write Access        read/write
  LV Creation host, time core5.vp.five.ai, 2019-05-15 16:29:09 +0100
  LV Status              available
  # open                 0
  LV Size                <268.05 GiB
  Current LE             68620
  Segments               2
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     512
  Block device           252:3
   
  --- Logical volume ---
  LV Path                /dev/vg00/data_ssd
  LV Name                data_ssd
  VG Name                vg00
  LV UUID                e6SwtT-haHk-Mitj-dtB3-JPQp-D9Te-K7BwIe
  LV Write Access        read/write
  LV Creation host, time core5.vp.five.ai, 2019-05-15 16:35:53 +0100
  LV Status              available
  # open                 0
  LV Size                446.74 GiB
  Current LE             114366
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     512
  Block device           252:4
   
  --- Logical volume ---
  LV Path                /dev/vg00/home
  LV Name                home
  VG Name                vg00
  LV UUID                9XRTzV-vV4o-tIoc-SChP-oxct-eVm8-5kInIf
  LV Write Access        read/write
  LV Creation host, time core5.vp.five.ai, 2019-05-15 17:15:27 +0100
  LV Status              available
  # open                 0
  LV Size                10.00 GiB
  Current LE             2560
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           252:5
   
root@lxo:/mnt# sudo lvs
  LV                VG   Attr       LSize    Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  data_ssd          vg00 -wi-a-----  446.74g                                                    
  docker            vg00 -wi-a----- <268.05g                                                    
  home              vg00 -wi-a-----   10.00g                                                    
  root              vg00 -wi-a-----   10.00g                                                    
  swap0             vg00 -wi-a-----    4.00g                                                    
  recorded_datasets vg01 -wi-a-----    4.19t
root@lxo:/mnt# ls -l /dev/vg*
crw------- 1 root root 10, 127 Oct 11 14:09 /dev/vga_arbiter

/dev/vg00:
total 0
lrwxrwxrwx 1 root root 7 Oct 11 14:22 data_ssd -> ../dm-4
lrwxrwxrwx 1 root root 7 Oct 11 14:22 docker -> ../dm-3
lrwxrwxrwx 1 root root 7 Oct 11 14:22 home -> ../dm-5
lrwxrwxrwx 1 root root 7 Oct 11 14:22 root -> ../dm-2
lrwxrwxrwx 1 root root 7 Oct 11 14:22 swap0 -> ../dm-1

/dev/vg01:
total 0
lrwxrwxrwx 1 root root 7 Oct 11 14:22 recorded_datasets -> ../dm-0
root@lxo:/mnt# sudo mkdir -vp /mnt/centos/{recorded_datasets,docker,data_ssd}                                                                                                                               
mkdir: created directory '/mnt/centos'
mkdir: created directory '/mnt/centos/recorded_datasets'
mkdir: created directory '/mnt/centos/docker'
mkdir: created directory '/mnt/centos/data_ssd'
root@lxo:/mnt# sudo mount /dev/vg01/recorded_datasets /mnt/centos/recorded_datasets
root@lxo:/mnt# sudo mount /dev/vg00/docker /mnt/centos/docker                                                                                                                                                
root@lxo:/mnt# sudo mount /dev/vg00/data_ssd /mnt/centos/data_ssd                                                                                                                                           
root@lxo:/mnt# df -T
Filesystem                         Type      1K-blocks       Used  Available Use% Mounted on
tmpfs                              tmpfs      26398084       4020   26394064   1% /run
/dev/sda3                          ext4     1120004036    9144924 1053892356   1% /
tmpfs                              tmpfs     131990416          0  131990416   0% /dev/shm
tmpfs                              tmpfs          5120         36       5084   1% /run/lock
efivarfs                           efivarfs        256        122        130  49% /sys/firmware/efi/efivars
/dev/sda1                          vfat        1098628       6284    1092344   1% /boot/efi
tmpfs                              tmpfs      26398080        132   26397948   1% /run/user/1000
/dev/sdg                           vfat           2076          8       2068   1% /media/rad-group/NODE_F767ZI
tmpfs                              tmpfs      26398080         84   26397996   1% /run/user/1001
/dev/mapper/vg01-recorded_datasets xfs      4498796544 2222977080 2275819464  50% /mnt/centos/recorded_datasets
/dev/mapper/vg00-docker            xfs       281021776  239879684   41142092  86% /mnt/centos/docker
/dev/mapper/vg00-data_ssd          xfs       468213384  123408252  344805132  27% /mnt/centos/data_ssd
root@lxo:/mnt# nano /etc/fstab 
root@lxo:/mnt# cd centos/
root@lxo:/mnt/centos# ls
data_ssd  docker  recorded_datasets               
```