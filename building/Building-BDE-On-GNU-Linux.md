# Building BDE on GNU/Linux #

### Prerequisites ###

* A working C++ toolchain, including compiler, preprocessor, linker, and C++ standard library. As noted on the
[Supported Platforms](Supported-Platforms) page, BDE has only been tested with the standard toolchain delivered
with each supported Linux distribution and version.
* Python 2.6.x - 2.7.x (required for `waf`)

In addition, some GNU/Linux distributions require specific packages to be installed or configuration changes in
order to build BDE; please see the Notes section at the bottom of this page to determine whether your distribution
has any special requirements.

### Building BDE ###

The first step in building BDE is to use waf to configure the source tree; this
will let waf determine the appropriate build flags by reading BDE's metadata
and cache them in the build output directory. In the top-level directory of the
BDE distribution, execute the following command:

```Shell
python waf configure [--build-type=(debug|release)] [--abi-bits=(32|64)] [--library-type=(static|shared)]
                     [--assert-level=(none|safe|safe2)] [--out=<output directory>] [--prefix=<install prefix>]
```

Optional parameters:

* `--build-type` or `-b`

    choices: `debug` (default), `release`

    Control whether the debug build configuration (`debug`, the default) or the
    release build configuration (`release`) will be used.  Debug builds are
    unoptimized and include debugging symbols in the resulting binaries.
    Release builds are optimized and do not include debugging symbols.

* `--abi-bits` or `-a`

    choices: `32` (default), `64`

    Control whether the build system produces 32-bit x86 (`32`) or 64-bit x86_64
    (`64`) object files and libraries.

* `--library-type`

    choices: `static` (default), `shared`

    Control whether the build system produces static libraries (`.a` files) or
    shared libraries (`.so` files).  Note that shared library builds are
    currently not supported on windows.


* `--assert-level`

    choices: `none` (default), `safe`, `safe2`

    Control the level of "Safe mode" builds. "Safe mode" enables additional
    debugging code in the libraries. See the component level documentation in
    `bsls_assert.h` for more details on Safe mode.

* `--out` or `-o`

    Specify the output directory that will contain the build artifacts and the
    configure cache. The default value is 'build'.

* `--prefix`

    Set the installation prefix.


Successful execution of this command creates a build output subdirectory, named 'build' by default, that will contain any future build artifacts.

With the source code configured, BDE can be built using the following command:

```Shell
python waf build [--targets=<list of targets>] [-j <number of jobs>] [--test=(none|build|run)]
                 [--test-v=<test driver verbosity level>] [--test-timeout=<test driver timeout>]
                 [--show-test-out]
```

Optional parameters:

* `--targets`

    Restrict the list of build targets. By default, the build command will
    build all targets. You can use `python waf list` to get a list of available
    targets. Multiple targets can be specified via a comma-delimited list.
    For example, ```python waf build --target bsls,bslstl``` builds
    only the 'bsls' and 'bslstl' packages (and their dependencies).

* `-j`

    Set the number of parallel jobs. By default, this is set to the number of
    cores available on the system.


* `--test`

    choices: `none` (default), `build`, `run`

    Control whether to build and run test drivers. Test drivers will not be
    built if the value is `none`; they will be only  built if the value is
    `build`; they will be built and run if the value is `run`.

* `--test-v`

    Set the verbosity level of the test output. The default value is 0.

* `--test-timeout`

    Set the timeout for running each test driver in seconds. The default value is 200 seconds.

* `--show-test-out`

    Shows the output of all test drivers. By default, only the output of failed
    tests is shown.

### Build Output ###

The build process will create a number of subdirectories under the build output directory:

* `build/c4che`: This directory contains the cached build settings used by waf.
* `build/groups`: This directory contains the built object files and library
                  files.  The relative path to the build output directory of
                  each output file (source file or library file) is the same as
                  the relative path of the source file or directory from
                  which the output file is built.
* `build/vc`: This directory contains a pkgconfig file for each package group library.


### Installing BDE ###

The following command installs the BDE libraries:

```
python waf install
```

The install command copies the library files and pkg-config files created by
the build command, along with relevant header files, into the install directory.
The install directory can be specified during the configuration phase by
setting the `PREFIX` environment variable or the `--prefix` option.
If both options are specified, `--prefix` takes precedence.

The following directory structure will be created in the install directory:
```
<destination dir>
 |
 |--include
      |
      |--<all header files>
 |--lib
      |
      |--<all package group libraries>
      |
      |--pkgconfig
          |
          |--<.pc files for each lib>
```

## Notes for specific GNU/Linux Distributions ##

### RHEL 5 ###

RHEL 5 includes Python 2.4.x, which is too old to be able to run `waf` to generate the BDE build system. Python 2.6 can be installed from the "Extra Packages for Enterprise Linux" (EPEL) repository to satisfy this requirement. In the command box above where ```waf``` is executed, the builder will need to execute the script using ```python26``` instead of just ```python```.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BDE or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bsl/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BDE Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
