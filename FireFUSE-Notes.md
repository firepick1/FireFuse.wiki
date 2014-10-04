### Context
This page is really just a collection of notes on the internals of FUSE and FireFUSE, that I started for my own purposes, that others may one day find useful.

### Links About FUSE in General
* FUSE homepage http://fuse.sourceforge.net/
* API Reference http://fuse.sourceforge.net/doxygen/index.html
* http://www.cs.hmc.edu/~geoff/classes/hmc.cs135.201001/homework/fuse/fuse_doc.html
* doxygen: fuse_file_info struct: http://fuse.sourceforge.net/doxygen/structfuse__file__info.html
* Good FUSE examples: SSHFS (C with few comments), YoutubeFS (python), dedupfs, GlusterFS

### Useful commands while running, maintaining, and troubleshooting FireFUSE:
* `fire/config -d` stops fuse and restarts it
* `ps -ef | grep node` (show all node processes
* `sudo fusermount -u /dev/firefuse`
* `ls -l /dev/firefuse`
* `fire/web -s` Launch FireREST webserver in background for current user
* `fire/web -r` Restart FireREST webserver
* `fire/web -k` Kill FireREST webserver
* `fire/log -c` Continuously copy log entries to console (CTRL-C to quit)
* `fire/log -t` Log at TRACE level and show fully detailed information about FireFUSE activity
* `fire/log -d` Log at DEBUG level and show some detailed information about FireFUSE activity
* `fire/log -i` Log at INFO level (default):
* `fire/log -h` Show help for fire/log

### Errors used by FUSE and other important POSIX file/process functions:
* ENOSYS: Function not implemented errno.EROFS: Read-only file system
* EPERM: Operation not permitted
* EACCES: Permission denied
* ENOENT: No such file or directory
* EIO:** I/O error
* EEXIST: File exists
* ENOTDIR: Not a directory
* EISDIR: Is a directory
* ENOTEMPTY: Directory not empty
* ESRCH: No process or process group can be found corresponding to that specified by pid.
* EINVAL: The value of the sig argument is an invalid or unsupported signal number. 

### Important Directories and Files, Specific to FireFUSE
* `/dev/firefuse/config.json`
* `/dev/firefuse/echo`
* `/dev/firefuse/firelog`
* `/dev/firefuse/firestep`
* `/dev/firefuse/holes`
* `/dev/firefuse/status`
* `/var/firefuse/config.json` is the main config file for FireFUSE, FireREST, etc..
* `/var/firefuse/raspistill.PID` contains the process ID of Raspistill, which runs in the background
* `/var/log/firefuse.log` is the debug log for firefuse (see section below for details).

### Building
* When building, make sure to stop node.js and close any Samba windows on client PCs.  These will cause the build to fail, as it needs to unmount the fuse system.

### Debugging
FireFUSE will log debug info to: 
`/var/log/firefuse.log`

You can change the FireFUSE debug level when building it.  If you look at loginfo commands, if you want more info in debugging, change the debug level to a higher level.  At level 0, only errors get logged.  At level 4, everything gets logged.  Lines w/'i' after timestamp: the letter 'i' is the level of the logging

Excerpted from: [https://github.com/firepick1/FireSight/blob/master/FireLog.h](https://github.com/firepick1/FireSight/blob/master/FireLog.h)

`#define FIRELOG_ERROR 0`

`#define FIRELOG_WARN 1`

`#define FIRELOG_INFO 2`

`#define FIRELOG_DEBUG 3`

`#define FIRELOG_TRACE 4`
