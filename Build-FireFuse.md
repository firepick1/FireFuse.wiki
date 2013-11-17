#### Prerequisites
1. [Build and install FirePiCam](../../FirePiCam/wiki)
1. [[Install Node.js]]
1. `sudo apt-get install libfuse-dev` _install FUSE development package_
1. `sudo ex -s -c "g/#user_allow_other/s/#//" -c wq /etc/fuse.conf` _configure FUSE to allow user mounts_j
1. `cd ~` _home directory_
1. `git clone https://github.com/firepick1/FireFuse`
1. `sudo cp firefuse.conf /etc/ld.so.conf.d/; sudo ldconfig` _allow /usr/local/lib linkage_

#### Build
1. `cd ~/FireFuse/`
1. `sudo make install` _build and install firefuse_
1. `sudo mkdir /dev/firefuse` _create firefuse placeholder for user file system_
1. `sudo firefuse -o allow_other /dev/firefuse` _mount user mode driver_
1. `cat /dev/firefuse/status` _test it!_

#### Before rebuild
1. `sudo fusermount -u /dev/firefuse` _unmount any existing firefuse_  
1. `cd ~/FireFuse/`
1. `sudo rm -rf CMakeFiles CMakeFiles.txt` _remove generated make files_

#### Install FireFuse 
1. `sudo ./postinst` _launch FireFuse on reboot_
1. `sudo reboot`
1. `cat /dev/firefuse/status` _test it!_

#### Uninstall FireFuse
1. `sudo ./postrm purge` _do not launch FireFuse on reboot_
1. `sudo reboot`
1. `cat /dev/firefuse/status` _should fail_