# Lidar-Lidar Synchronisation
Cobbled together from [here](https://static.ouster.dev/sensor-docs/image_route1/image_route2/appendix/ptp-quickstart.html#configuring-ptp4l-for-multiple-ports).

ptp4l and phc2sys have been automated as services that start up when the AV server boots.
Located in `/etc/systemd/system/ptp4l.service` and `/etc/systemd/system/phc2sys.service` respectively.

ptp4l starts first (after network configuration has been loaded and ethernet ports are available), then phc2sys.

### ptp4l.service
```
[Unit]
Description=Setup ptp4l service to synchronise all lidars
Wants=network-online.target
After=network-online.target
Before=phc2sys.service

[Service]
Restart=on-failure
RestartSec=10
ExecStart=/usr/sbin/ptp4l -f /etc/linuxptp/automotive-master-4-interfaces.cfg -i enp18s0f0 -i enp18s0f1 -i enp18s0f2 -i enp18s0f3 --step_threshold=1 -m
StartLimitBurst=10000

[Install]
WantedBy=multi-user.target
```

### phc2sys.service
```
[Unit]
Description=Synchronises the system master clock with the lidars
Wants=network-online.target
Requires=ptp4l.service
After=ptp4l.service network-online.target

[Service]
Restart=on-failure
RestartSec=10
ExecStart=/usr/sbin/phc2sys -w -s CLOCK_REALTIME -c enp18s0f0 -c enp18s0f1 -c enp18s0f2  -c enp18s0f3 -O 0 --transportSpecific=1 -m
StartLimitBurst=100000

[Install]
WantedBy=multi-user.target
```
