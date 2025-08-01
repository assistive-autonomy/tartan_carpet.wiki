# Disconnect / Reconnect USB devices via console:
## Reference: https://unix.stackexchange.com/a/763713

* Find your usb devices via `lsusb -tv`
* Note which are your (camera) usb devices, e.g.:
```
/:  Bus 020.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/4p, 5000M`
    `ID 1d6b:0003 Linux Foundation 3.0 root hub`
    `|__ Port 004: Dev 005, If 0, Class=Miscellaneous Device, Driver=[none], 5000M`
        `ID 1e10:3300 Point Grey Research, Inc. 
```
* 
  * is **Bus 20**, **Port 4**
  * If you have a chain of USB hubs, refer to reference source to find your list of numbers
* Before disabling the usb, first cd into 
```
/sys/bus/usb/devices/20-4
``` 
* and check `pwd -P`
*  You should get the full path which will be needed to re-enable the usb. e.g.:
```
/sys/devices/pci0000:00/0000:00:02.0/0000:07:00.0/0000:08:08.0/0000:09:00.0/0000:0a:09.0/0000:0e:00.0/usb20/20-0:1.0/usb20-port4
```
### To disable:
```
echo 1 > /sys/bus/usb/devices/20-4/port/disable
```
### To enable:
```
echo 0 > '/sys/devices/pci0000:00/0000:00:02.0/0000:07:00.0/0000:08:08.0/0000:09:00.0/0000:0a:09.0/0000:0e:00.0/usb20/20-0:1.0/usb20-port4/disable'
```
### Notes:
When disabling the usb3 camera, ros driver node failed as camera was disconnected. However, when re-running the ros driver before re-enabling usb3, camera still connected but not as super-speed (i.e. USB2 not USB3).
