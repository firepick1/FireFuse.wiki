### Context
This page is really just a collection of notes on the internals of FUSE and FireFUSE, that I started for my own purposes, that others may one day find useful.

### Links
* FUSE homepage http://fuse.sourceforge.net/
* API Reference http://fuse.sourceforge.net/doxygen/index.html
* How FUSE works (lib level): http://cinwell.wordpress.com/2012/02/07/how-fuse-works-lib-level/
* How FUSE works (kernel level): http://cinwell.wordpress.com/2012/02/07/how-fuse-works-kernel-level/
* doxygen: fuse_file_info struct: http://fuse.sourceforge.net/doxygen/structfuse__file__info.html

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
