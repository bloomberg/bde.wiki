# Getting Started with BDE #

### Prerequisites ###

* BDE's build system from
  [BDE Tools repository](https://github.com/bloomberg/bde-tools), which has
  been set up following the instructions from
  [bde-tools documentation](https://bloomberg.github.io/bde-tools/).

* A supported C++ toolchain, including compiler, preprocessor, linker

#### Operating Systems and Compilers #####

See [Supported Platforms](Supported-Platforms)

### Build Requirements ###

The BDE library itself builds fairly quickly and does not consume a significant
amount of resources (CPU time or memory), but the BDE unit test drivers are
substantially larger. It is not unusual for an optimized build of one of the
BDE container test drivers to have a working set of more than 1GB of RAM. If a
parallel build is invoked, it is quite possible for the build process to
consume 4GB (or more) of RAM at its peak.

### Basic Build ###

BDE uses a build system based on [CMake](https://cmake.org/). Building
software with CMake works in two steps: First you configure the source code, and
then you build it. 

The CMake based build system is located in the
[BDE Tools](https://github.com/bloomberg/bde-tools/) repository, which must be
set up before the build system can be used:

1. Make sure that python 3.5 - 3.10 are installed on the system.
2. Download [BDE Tools](https://github.com/bloomberg/bde-tools/) and add the
   path `<bde_tools_repo_root>/bin` to the system `PATH` environment
   variable. 

Once the BDE build system has been set up. The following commands can be
used to configure and build the BDE repository:

1. From the root of this source repository, run:

   ```shell
   eval `bbs_build_env -u dbg_64_cpp17`
   bbs_build configure
   ```

2. To build the libraries, but not the test drivers, run:

   ```shell
   bbs_build build
   ```

   To also build the test drivers, run:

   ```shell
   bbs_build build --test build
   ```

   To build and run the test drivers, run:

   ```shell
   bbs_build build --test run
   ```

### Detailed Build Instructions ###

For detailed descriptions of commands and build options available for the
BDE build system, please see the relevant wiki page from the bde-tools
repository:
[CMake Build System](https://bloomberg.github.io/bde-tools/)

## Known Issues ##

See the [issue tracker](http://github.com/bloomberg/bde/issues) and the [Known Issues](Known-Issues) page for documentation of any known issues building, testing or using BDE on its supported platforms.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BDE or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bde/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BDE Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
