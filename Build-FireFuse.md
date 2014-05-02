#### Build
1. [Build FirePiCam](../../FirePiCam/wiki/Build-FirePiCam)
1. `git clone git://github.com/firepick1/FireFuse ~/FireFuse`
1. `cd ~/FireFuse` _FireFuse directory_
1. `sudo ./build` _build FireFuse_
1. `sudo reboot` _mount FireFuse on reboot as /dev/firefuse_
1. `cat /dev/firefuse/status` _test it!_

#### Test New Version
1. `sudo fusermount -u /dev/firefuse`
1. `sudo target/firefuse -o allow_other /dev/firefuse`
1. `cat /dev/firefuse/status` _test it!_

#### RARE-USE-CASE: Uninstall FireFuse 
You only need this if you would like to build a radically different FireFuse.

1. `sudo ./postrm purge` _do not launch FireFuse on reboot_
1. `sudo reboot`
1. `cat /dev/firefuse/status` _should fail_