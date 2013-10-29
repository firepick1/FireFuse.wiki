### FireFuse - Linux userspace driver for [FirePick](../../FirePick/wiki)

[<img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Prototype-Status.png">](status)

### Function
FireFuse is the [FUSE driver](http://en.wikipedia.org/wiki/Filesystem_in_Userspace) for all FirePick machines. FireFuse maps all hardware input/output functions for FirePick to individual files in the _firefuse_ virtual file system. For example, the current camera view of the FirePick camera is presented as _firefuse/pnpcam.jpg_. Presenting the camera output this way simplifies and generalizes access to the camera, since "it's just a file."

* /dev/firefuse/[[status]] - JSON with FirePick status
* /dev/firefuse/[[cam.jpg]] - current frame of head camera
* /dev/firefuse/pid.tid - process and thread id's
* /dev/firefuse/result - status results (count.last)
* /dev/firefuse/seconds - time alive

### See Also
* [[Build FireFuse]]
* [FirePiCam](../FirePiCam/wiki)