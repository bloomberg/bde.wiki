# Getting Started with BSL #

### Obtaining the BSL source code ###

There are two mechanisms available to obtain the BSL source code from GitHub: cloning the repository, and downloading a GitHub-produced snapshot
(in a TAR or ZIP file).
* Cloning the repository requires a local Git installation on your computer, but is otherwise a straightforward process.

* Downloading a snapshot can be done from the GitHub web interface. The file will have a very long name as GitHub includes the full SHA-1
digest of the most recent commit included in the snapshot. When you unpack the file, the unpacking tool will probably create a subdirectory
with this long name; while this is useful for keeping track of the specific code version in that directory, it can cause the BSL build process
to fail (because the build system uses absolute paths and most operating systems have length limits on pathnames). If you choose this option,
after unpacking the file you should rename the directory to a shorter name to avoid this problem.

### Build System ###

BSL uses a meta build system called [Generate Your Projects](http://code.google.com/p/gyp), also known as `gyp`. This tool is used
to generate a native build system for the platform you choose to build on. It can generate GNU `make`-style Makefiles, Visual Studio project files,
Xcode project files and more.

### Build Configurations and Options ###

BSL can be built in two configurations, Debug and Release. Debug configuration builds are unoptimized and include debugging symbols
in the resulting binaries. Release configuration builds are optimized and do not include debugging symbols.

In addition, BSL has a build option called "Safe mode". Safe mode builds (which can be combined with either Debug or Release
configurations) enable additional debugging code in the libraries themselves. See [this] page for more details on Safe mode.

### Build Requirements ###

The BSL library itself builds fairly quickly and does not require a significant amount of resources (CPU time or memory), but the BSL unit test drivers are substantially larger. Due to the number of template instantiations created in some of the test drivers for BSL containers, it is not unusual for the C++ compiler to have a working set of more than 1GB of RAM during a build of these test drivers when the compiler's optimizer is enabled. If a parallel build is invoked, it is quite possible for the build process to consume 4GB (or more) of RAM at its peak.

## Building BSL ##

* To build BSL on a supported GNU/Linux distribution, follow [these](Building-BSL-On-GNU-Linux) instructions.

* To build BSL on Microsoft Windows, follow [these](Building-BSL-On-Microsoft-Windows) instructions.

* To build BSL on Apple Mac OS X, follow [these](Building-BSL-On-Mac-OS-X) instructions.

* To build BSL on Oracle Solaris, follow [these](Building-BSL-On-Oracle-Solaris) instructions.

* To build BSL on IBM AIX, follow [these](Building-BSL-On-IBM-AIX) instructions.

* To build BSL on FreeBSD, follow [these](Building-BSL-On-FreeBSD) instructions.

## Known Issues ##

See the [issue tracker](http://github.com/bloomberg/bsl/issues) and the [Known Issues](Known-Issues) page for documentation of any known issues building, testing or using BSL on its supported platforms.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BSL or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bsl/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BSL Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
