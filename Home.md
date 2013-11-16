[<img src="../../FirePick/wiki/prototype.png">](status)
https://github.com/firepick1/FirePick/wiki/prototype.png

### FireFuse - Linux userspace driver for [FirePick](../../FirePick/wiki)
FireFuse is the [FUSE driver](http://en.wikipedia.org/wiki/Filesystem_in_Userspace) for all FirePick machines. FireFuse maps all hardware input/output functions for FirePick to individual files in the _/dev/firefuse_ virtual file system. For example, the current camera view of the FirePick camera is presented as _/dev/firefuse/cam.jpg_. Presenting the camera output this way simplifies and generalizes access to the camera, since "it's just a file."

#### /dev/firefuse readable files
<table>
<tr><th>[[status]]</th><td>JSON with FirePick status</td></tr>
<tr><th>[[cam.jpg]]</th><td>current image from pnp head camera</td></tr>
<tr><th>pid.tid</th><td>process and thread id's</td></tr>
<tr><th>result</th><td>status results (count.last)</td></tr>
<tr><th>seconds</th><td>time alive</td></tr>
</table>

### See Also
* [[Build FireFuse]]
* [FirePiCam](../FirePiCam/wiki)