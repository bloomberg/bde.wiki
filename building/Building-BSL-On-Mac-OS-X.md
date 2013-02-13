# Building BSL On Solaris (SunOS) #

### Prerequisites ###

* A working C++ toolchain, including compiler, preprocessor, linker, and C++ standard library. As noted on the
[Supported Platforms](Supported-Platforms) page, BSL has only been tested with one version of Apple's Xcode development toolkit. Note that while Xcode provides two C++ compilers (GCC and Clang), BSL is only supported using the Clang-based compiler.
* Python 2.6.x - 2.7.x (required for `gyp`)

## Building BSL ##

The first step in building BSL is using `gyp` to generate a native build system; for Mac OS X, this can be an Xcode project file or GNU Make style makefiles. In the top-level directory of the BSL distribution, execute the following command:

```
python tools/bsl_gyp.py [-f make] [-D library=(static_library|shared_library)] [-D ABI_bits=(32|64)] [-D dbg_safe=(0|1)]
                                  [-D cflags_cc_extra=<flags>] [-D ldflags_extra=<flags>]
```

The optional parameters to the `bsl_gyp.py` script are:

* `-f make`

    If you wish to use GNU Make style Makefiles instead of an Xcode project file, use this parameter to
    tell gyp to generate Makefiles.

* `-D library`

    This controls whether the build system produces static libraries (.a files) or shared libraries (.so files).
    The default is static libraries.

* `-D ABI_bits`

    This controls whether the build system produces 32-bit x86 or 64-bit x86_64 object files and libraries.
    The default is to build "native" binaries for the system where the build is being performed, but this can
    be overridden if you wish to cross-build. Doing so will require that your system have a toolchain and C++
    standard library available for the target environment installed.

* `-D dbg_safe`

    This controls whether Safe mode is enabled in the libraries. The default is non-Safe mode.

* `cflags_cc_extra`

    This variable contains any additional compiler flags that should be provided to the C++ compiler while building BSL.

* `ldflags_extra`

    This variable contains any additional linker flags that should be provided to the linker when linking BSL's unit tests
    (and shared libraries, if they are being built).

Successful execution of this script will not produce any console output, but will create a `bsl.xcodeproj`
project file.

### Building with the Xcode 4.5 IDE ###

To actually build BSL, open the `bsl.xcodeproj` file in Xcode. There will be a long list of schemes in the Scheme drop-down list,
but the primary ones (the first four listed, which are for the 'bsl' top-level project) are:

* `all`: Build the BSL libraries, tests, and execute the tests.
* `all_libs`: Build the BSL libraries. This is the default target.
* `all_tests_build`: Build the BSL libraries if needed, then build the tests.
* `all_tests_run`: Execute the BSL tests. If the libraries or tests have not been built, this target may fail.

To select one of them, just choose it from the Scheme drop-down list.

To start the build with the default build configuration (see [Getting Started](Getting-Started)), choose 'Build' from the
'Product' menu. If you want to build a specific configuration, choose 'Build For' from the 'Product' menu, and then either 'Running'
for a Release build or 'Testing' for a Debug build.

For an `all` or `all_tests_run` build, the BSL tests will be executed. If any test fails, the error will be noted in the summary display
at the top of the Xcode window, and the specific test failures can be seen in the navigator by clicking on the 'Shell script invocation error'
message.

### Building from the command line with `xcodebuild` ###

With the build system produced, BSL can be built using the following command:

```
xcodebuild [-target (all|all_libs|all_tests_build|all_tests_run)] [-configuration (Debug|Release)]
```

The project targets available are:

* `all`: Build the BSL libraries, tests, and execute the tests.
* `all_libs`: Build the BSL libraries. This is the default target.
* `all_tests_build`: Build the BSL libraries if needed, then build the tests.
* `all_tests_run`: Execute the BSL tests. If the libraries or tests have not been built, this target may fail.

In addition, a build configuration (see [Getting Started](Getting-Started)) can be selected by specifying
the `-configuration` parameter. The default configuration is `Release`.

For an `all` or `all_tests_run` build, the BSL tests will be executed. If any test fails, the build process
will stop at that point. If the build runs to completion and `xcodebuild` returns without an error, that indicates
that all of the BSL tests passed.

### Building from the command line with `make` ###

With the build system produced, BSL can be built using the following commands:

```
cd build
make [(all|all_libs|all_tests_build|all_tests_run)] [BUILDTYPE=(Release|Debug)] [V=(1|2)] [CXX=g++] [HOST=VM] [TIMEOUT=n]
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
of any unit tests executed during the build process with '1' translated to 'verbose' and '2' translated to
'very verbose'.

By default, a Makefile driven build will use Clang to compile and link; if you wish to use GCC instead, specify ```CXX=g++```, and see the relevant notes at the bottom of this page.

For an `all` or `all_tests_run` build, the BSL tests will be executed. If any test fails, the build process
will stop at that point. If the build runs to completion and `make` returns without an error, that indicates
that all of the BSL tests passed.

If the build is being performed on a virtual machine that could experience unit test failures caused by the virtualization
platform in use, specifying ```HOST=VM``` will cause any unit tests known to be affected to be skipped (such tests are
listed in tools/test_filter.py).

In some unusual situations one or more unit tests may appear to 'hang' (in other words, they do not run to completion). If this
occurs on your system, you can force them to fail by including the ```TIMEOUT``` variable with a suitable timeout value (specified
as a positive integer, in seconds). If any single unit test case executes for the period of time specified by this variable, the test
will be killed and reported as a failure. Specifying a timeout of zero seconds has the same effect as not specifying a timeout;
tests are allowed to run until they exit on their own.

## Notes for specific configurations ##

### Xcode 4.5 ###

Builds produced using GCC provided with Xcode 4.5 have been seen to fail a number of BSL's tests. This is true for both 32-bit and 64-bit builds.
Builds produced using Clang (also provided with Xcode 4.5) do not exhibit these problems.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BSL or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bsl/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BSL Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
