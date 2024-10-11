This page describes the process to configure Ubuntu 24.04 to interface with the vehicle sensors and run docker containers


# Network configuration


In order to configure the network properly, we need to migrate the configuration files/settings that the previous CentOS 7 had to communcate with the sensors.

The sever neeeds two configurations: the network interface and the dhcp server