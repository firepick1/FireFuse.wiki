### Prerequisites
1. `sudo apt-get install libfuse-dev` _install FUSE development package_
1. `sudo mkdir /dev/firefuse` _the real directory on top of which we mount the FUSE directory_
1. [Build and install FirePiCam](../../FirePiCam/wiki/FirePiCam)
### After each reboot
1. `sudo chmod o+rw /dev/fuse` _allow general user (un-)mounting of FUSE devices_
1. `sudo chmod 4755 /bin/fusermount` _allow general user (un-)mounting of FUSE devices_

### Build
1. `gcc -Wall FireFuse.c $(pkg-config fuse --cflags --libs) -o firefuse` _compile the user mode driver_
1. `g++ -Wall FirePick.cpp $(pkg-config fuse --cflags --libs) -o firefuse` _compile the user mode driver_
1. `sudo fusermount -u /dev/firefuse` _unmount any existing firefuse_  
1. `sydi ./firefuse /dev/firefuse` _mount user mode driver_
