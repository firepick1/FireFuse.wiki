## FireFuse - Linux userspace driver for [FirePick](../../FirePick/wiki)

[<img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Prototype-Status.png">](status)

### Function
FireFuse is the [FUSE driver](http://en.wikipedia.org/wiki/Filesystem_in_Userspace) for all FirePick machines. FireFuse maps all hardware input/output functions for FirePick to individual files in the _firefuse_ virtual file system. For example, the current camera view of the FirePick camera is presented as _firefuse/pnpcam.jpg_. Presenting the camera output this way simplifies and generalizes access to the camera, since "it's just a file."


* firefuse/[[status]] - JSON with FirePick status
* firefuse/[[pnpcam.jpg]] - current frame of head camera

### Build FireFuse

1. `sudo apt-get install libfuse-dev` _install FUSE development package_
1. `sudo chmod o+rw /dev/fuse` _allow general user (un-)mounting of FUSE devices_
1. `sudo chmod 4755 /bin/fusermount` _allow general user (un-)mounting of FUSE devices_
1. `mkdir /tmp/firefuse` _the real directory on top of which we mount the FUSE directory_
1. `gcc -Wall FireFuse.c $(pkg-config fuse --cflags --libs) -o firefuse` _compile the user mode driver_
1. `g++ -Wall FireFuse.cpp $(pkg-config fuse --cflags --libs) -o firefuse` _compile the user mode driver_
1. `fusermount -u /tmp/firefuse` _unmount any existing firefuse_  
1. `./firefuse /tmp/firefuse` _mount user mode driver_

### See Also
* [FirePiCam](../FirePiCam/wiki)