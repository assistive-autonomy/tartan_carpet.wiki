Centos7 `ethtool` and `ifconfig` output for `enp129s0f1`

```shell
[seb_adm@core5 ~]$ sudo ethtool enp129s0f1
Settings for enp129s0f1:
        Supported ports: [ TP ]
        Supported link modes:   100baseT/Full 
                                1000baseT/Full 
                                10000baseT/Full 
        Supported pause frame use: Symmetric
        Supports auto-negotiation: Yes
        Supported FEC modes: Not reported
        Advertised link modes:  100baseT/Full 
                                1000baseT/Full 
                                10000baseT/Full 
        Advertised pause frame use: No
        Advertised auto-negotiation: Yes
        Advertised FEC modes: Not reported
        Speed: 1000Mb/s
        Duplex: Full
        Port: Twisted Pair
        PHYAD: 0
        Transceiver: internal
        Auto-negotiation: on
        MDI-X: Unknown
        Supports Wake-on: umbg
        Wake-on: g
        Current message level: 0x00000007 (7)
                               drv probe link
        Link detected: yes
[seb_adm@core5 ~]$ ifconfig enp129s0f1
enp129s0f1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.31.0.1  netmask 255.255.0.0  broadcast 172.31.255.255
        inet6 fe80::ae1f:6bff:fe8a:5219  prefixlen 64  scopeid 0x20<link>
        ether ac:1f:6b:8a:52:19  txqueuelen 1000  (Ethernet)
        RX packets 380812674  bytes 506625747397 (471.8 GiB)
        RX errors 3  dropped 1860  overruns 0  frame 3
        TX packets 56690544  bytes 84152309668 (78.3 GiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

The interface reports RX errors and the lidar visualisation looks bad:
![Screenshot from 2024-10-18 17-04-50](https://github.com/user-attachments/assets/bfcdaaa6-0103-4c54-982a-906c56563f6f)

And ouster UI also reports an `ETHERNET_LINK_BAD` warnning:
![Screenshot from 2024-10-18 17-33-17](https://github.com/user-attachments/assets/4826fc5d-1b92-408e-a947-ae04cb1b274e)

 
