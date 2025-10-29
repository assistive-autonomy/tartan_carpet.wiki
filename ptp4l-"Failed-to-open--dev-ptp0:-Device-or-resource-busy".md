As per [this link](https://askubuntu.com/questions/1556840/linuxptp-on-ubuntu-desktop-failed-to-open-dev-ptp0-device-or-resource-busy/1557046#1557046), Kernel 6.14.0-33 has an issue stopping ptp4l working correctly.

Downgrading to 6.14.0-27 solved it.