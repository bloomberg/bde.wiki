# Building BSL on GNU/Linux #

### Prerequisites ###

* A working C++ toolchain, including compiler, preprocessor, linker, and C++ standard library. As noted on the
[Supported Platforms](Supported-Platforms) page, BSL has only been tested with the standard toolchain delivered
with each supported Linux distribution and version.
* Python 2.6.x - 2.7.x (required for `gyp`)

In addition, some GNU/Linux distributions require specific packages to be installed or configuration changes in
order to build BSL; please see the Notes section at the bottom of this page to determine whether your distribution
has any special requirements.

## Building BSL ##

The first step in building BSL is using `gyp` to generate a native build system; for GNU/Linux, this will be a set of
GNU Make makefiles. In the top-level directory of the BSL distribution, execute the following command:

```
python tools/bde_gyp.py [-D library=(static_library|shared_library)] [-D ABI_bits=(32|64)] [-D dbg_safe=(0|1)]
```

The optional parameters to the `bde_gyp.py` script are:

* `library`

    This controls whether the build system produces static libraries (`.a` files) or shared libraries (`.so` files).
    The default is static libraries.

* `ABI_bits`

    This controls whether the build system produces 32-bit x86 or 64-bit x86_64 object files and libraries.
    The default is to build "native" binaries for the system where the build is being performed, but this can
    be overridden if you wish to cross-build. Doing so will require that your system have a toolchain and C++
    standard library available for the target environment installed.

* `dbg_safe`

    This controls whether "Safe Mode" is enabled in the libraries. The default is non-Safe mode.

Successful execution of this script will not produce any console output, but will create a `build` subdirectory
containing the generated build system.

With the build system produced, BSL can be built using using the following commands:

```
cd build
make [(all|all_libs|all_tests_build|all_tests_run)] [BUILDTYPE=(Release|Debug)] [V=(1|2)] [HOST=VM] [TIMEOUT=n]
```

The makefile targets available are:

* `all`: Build the BSL libraries, tests, and execute the tests.
* `all_libs`: Build the BSL libraries. This is the default target.
* `all_tests_build`: Build the BSL libraries if needed, then build the tests.
* `all_tests_run`: Execute the BSL tests. If the libraries or tests have not been built, this target may fail.

In addition, a build configuration (see [Getting Started](Getting-Started)) can be selected by specifying
the `BUILDTYPE` variable. The default configuration is `Release`.

The makefiles will normally suppress the display of the commands being executed during the build, but if you wish
to see them you can specify the ```V``` variable to do so. In addition, the ```V``` variable controls the verbosity
of any unit tests executed during the build process with, with '1' translated to 'verbose' and '2' translated to
'very verbose'.

For an `all` or `all_tests_run` build, the BSL tests will be executed. If any test fails, the build process
will stop at that point. If the build runs to completion and `make` returns without an error, that indicates
that all of the BSL tests passed.

If the build is being performed on a virtual machine that could experience unit test failures caused by the virtualization
platform in use, specifying ```HOST=VM``` will cause any unit tests known to be affected to be skipped (such tests are
listed in tools/test_filter.py).

In some unusual situations one or more unit tests may appear to 'hang' (in other words, they do not run to completion). If this
occurs on your system, you can force them to fail by including the ```TIMEOUT``` variable with a suitable timeout value (specified
as a positive integer, in seconds). If a any single unit test case executes for the period of time specified by this variable, the test
will be killed and reported as a failure. Specifying a timeout of zero seconds has the same effect as not specifying a timeout;
tests are allowed to run until they exit on their own.

### Build Output ###

The build process will create a number of subdirectories under `build` containing the build output:

* `build/include`: This contains the BSL header files used for compiling programs to use BSL.
* `build/Release`: For a `Release` configuration build, this directory contains the BSL tests (executable files with a `.t` suffix).
* `build/Release/lib`: For a Release configuration build, this directory contains the BSL libraries.
* `build/Debug`: For a `Debug` configuration build, this directory contains the BSL tests (executable files with a `.t` suffix).
* `build/Debug/lib`: For a `Debug` configuration build, this directory contains the BSL libraries.

## Notes for specific GNU/Linux Distributions ##

### RHEL 5 ###

RHEL 5 includes Python 2.4.x, which is too old to be able to run `gyp` to generate the BSL build system. Python 2.6 can be installed from the "Extra Packages for Enterprise Linux" (EPEL) repository to satisfy this requirement. In the command box above where ```bde_gyp.py``` is executed, the builder will need to execute the script using ```python26``` instead of just ```python```.

### Debian 5 ###

Debian 5 includes Python 2.5, which does not support the syntax used in the run_unit_tests.py script (used to run BSL's unit tests). Python 2.6 can
be installed by obtaining it from the Debian 6 repository, as follows (this process requires root privileges):

* Add a line similar to the one below to /etc/apt/sources.list to enable the 'squeeze' repository. You may select any Debian mirror site
  you wish in the URL.

  ```
  deb http://ftp.debian.org/debian squeeze main
  ```

* Update the ```apt``` package indexes to take into account the additional repository.

  ```
  apt-get update
  ```

* Create an /etc/apt/preferences file, which will be used to ensure that ```apt``` prefers packages from the Debian 5 repository and does not
  upgrade your system to Debian 6.

  ```
  Package: *
  Pin: release 5.0*
  Pin-Priority: 700

  Package: *
  Pin: release 6.0*
  Pin-Priority: 650
  ```

* Install the ```python2.6``` package, forcing it to be installed from the Debian 6 repository.

  ```
  apt-get install -t 6.0* python2.6
  ```

In the command box in the build instructions above where ```bde_gyp.py``` is executed, the builder will need to execute the script using ```python2.6```
instead of just ```python```.

### SUSE Linux Enterprise Server 11 and 12 ###

The C++ standard library on SLES 11 and 12 is installed into ```/usr/include/c++```, as it is on other GNU/Linux distributions.
It is stored in a subdirectory named with the major and minor version numbers of the toolchain (for the GCC 4.5.0 toolchain,
the directory is ```/usr/include/c++/4.5```). On most GNU/Linux distributions, there is also a symbolic link present that
allows the standard library to be found using the major, minor and patch version numbers of the toolchain, and the BSL
headers expect this to be present. On SLES 11 and 12, it is not present.

To rectify this, on SLES 11, execute this command (this will require `root` privileges):

```
ln -sf 4.5 /usr/include/c++/4.5.0
```

On SLES 12, execute this command (this will require `root` privileges):

```
ln -sf 4.7 /usr/include/c++/4.7.1
```

There is an [open issue](issues/3) in the BSL issue tracker to improve the BSL headers
to accommodate this distribution.

Question, Comments and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BSL or this wiki, feel free to open an issue
in the [issue tracker](issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BSL Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
