### Welcome to the PyVM-Bhyve wiki!

This project was born out of necessity for fast VM deployments on a "not so modern" hardware, be it an old Dell Optiplex PC or a used Lenovo Thinkpad -- you don't always have the means to buy all new and powerful. With help of FreeBSD, ZFS, Bhyve and a small bit of Python code I was able to achieve that: VM is deployed from start to end (including SSH keys, IP address, hostname, and any custom deployment scripts) within 10 seconds or less depending on the hardware.

Today project is in use by many for it's portability, reliability and speed (it's a FreeBSD system after all :rocket:)

### Supported OSes
PyVM supports and number of Linux distros, FreeBSD, OpenBSD, and (even) Windows (with limited deployment options). Supported OS list:
* AlmaLinux 8
* RockyLinux 8
* Fedora 34
* Debian 10
* Debian 11
* Ubuntu 20.04
* FreeBSD 13
* OpenBSD 6
* Windows 10
> NOTE! ISO installations are not supported at the moment, but I can implement this feature if there is a need for it.