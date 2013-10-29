### Prerequisites
1. [Build and install FirePiCam](../../FirePiCam/wiki)
1. `sudo apt-get install libfuse-dev` _install FUSE development package_
1. `sudo mkdir /dev/firefuse` _the real directory on top of which we mount the FUSE directory_
1. As superuser (_sudo_), edit **/etc/fuse.conf** and make sure there is an uncommented line
`user_allow_other`
1. `cd ~` _home directory_
1. `git clone https://github.com/firepick1/FireFuse`
1. `echo "/usr/local/lib" > firefuse.conf; sudo mv firefuse.conf /etc/ld.so.conf.d/; sudo ldconfig` _allow /usr/local/lib linkage_

### Build
1. `cd ~/FireFuse/`
1. `sudo fusermount -u /dev/firefuse` _unmount any existing firefuse_  
1. `sudo mkdir /dev/firefuse` _create firefuse placeholder for user file system_
1. ` rm -rf CMakeFiles CMakeFiles.txt; cmake .` _create makefiles_
1. `sudo make install` _build and install firefuse_
1. `sudo firefuse -o allow_other /dev/firefuse` _mount user mode driver_

### Install FireFuse 
The following will launch firefuse automatically on reboot:

1. `sudo cp mountfirefuse.sh /etc/init.d` _install reboot script to mount /dev/firefuse on system start_
1. `sudo ./postinst` _make it active_