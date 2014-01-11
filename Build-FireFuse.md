#### Prerequisites
1. [Build FirePiCam](../../FirePiCam/wiki/Build-FirePiCam)
1. [[Install Node.js]]
1. `git clone git://github.com/firepick1/FireFuse ~/FireFuse`
1. `cd ~/FireFuse` _FireFuse directory_
1. `sudo ./build` _build FireFuse_

1. `sudo apt-get update` _get latest information about packages_
1. `sudo apt-get install libfuse-dev` _install FUSE development package_
1. `sudo apt-get install libboost1.50-all` _install C++ BOOST libraries_
1. `sudo ex -s -c "g/#user_allow_other/s/#//" -c wq /etc/fuse.conf` _configure FUSE to allow user mounts_j
1. `sudo cp firefuse.conf /etc/ld.so.conf.d/; sudo ldconfig` _allow /usr/local/lib linkage_

#### Build
1. `sudo ./build` 
1. `cat /dev/firefuse/status` _test it!_

#### Install FireFuse 
1. `sudo ./postinst` _launch FireFuse on reboot_
1. `sudo reboot`
1. `cat /dev/firefuse/status` _test it!_

#### Uninstall FireFuse - *_Only if you would like to rebuild to a newer version_
1. `sudo ./postrm purge` _do not launch FireFuse on reboot_
1. `sudo reboot`
1. `cat /dev/firefuse/status` _should fail_