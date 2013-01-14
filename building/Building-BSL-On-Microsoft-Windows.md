# Building BSL On Microsoft Windows #

### Prerequisites ###

* Visual Studio 2010 or Visual Studio Express for C++ 2010
* Python 2.6.x - 2.7.x (required for `gyp`)

## Building BSL ##

The first step in building BSL is using `gyp` to generate a native build system; for Microsoft Windows, this will be a set of Visual
Studio solution and project files. In the top-level directory of the BSL distribution, execute the following commands:

```
python tools\bsl_gyp.py -G msvs_version=(2010|2012) [-D library=(static_library|shared_library)] [-D dbg_safe=(0|1)]
                        [-D cflags_cc_extra=<flags>] [-D ldflags_extra=<flags>]
```

The -G parameter to the `bsl_gyp.py` script tells it to generate Visual Studio project/solution files for a specific Visual Studio release.

The optional parameters to the `bsl_gyp.py` script are:

* `library`

    This controls whether the build system produces static libraries (`.lib` files) or shared libraries (`.dll` files).
    The default is static libraries.

    Note: The BSL build system is not currently capable of producing functional shared libraries.

* `dbg_safe`

    This controls whether Safe mode is enabled in the libraries. The default is non-Safe mode.

* `cflags_cc_extra`

    This variable contains any additional compiler flags that should be provided to the C++ compiler while building BSL.

* `ldflags_extra`

    This variable contains any additional linker flags that should be provided to the linker when linking BSL's unit tests
    (and shared libraries, if they are being built).

Successful execution of this script will not produce any console output, but will create a Visual Studio solution file named
`bsl.sln` and some Visual Studio project files in the top-level directory of the BSL distribution.

### Building with the Visual Studio IDE ###

To actually build BSL, open the `bsl.sln` file in Visual Studio. Once it is open, in the Solution Explorer, collapse the `groups` folder
in order to reduce the number of projects displayed. This will make four projects visible at the end of the tree in the Solution Explorer:

* `all`: Build the BSL libraries, tests, and execute the tests.
* `all_libs`: Build the BSL libraries.
* `all_tests_build`: Build the BSL libraries if needed, then build the tests.
* `all_tests_run`: Execute the BSL tests. If the libraries or tests have not been built, this target may fail.

To select a build configuration (see [Getting Started](Getting-Started)), use the drop-down menu in the Visual Studio toolbar.

To build any of the listed projects, right-click on it and choose ```Build``` from the context menu.

For an `all` or `all_tests_run` build, the BSL tests will be executed. If any test fails, it will be noted in the Visual Studio `Output` window.

### Building from the command line ###

```
msbuild [/target:(all|all_libs|all_tests_build|all_tests_run)] [/p:Configuration=(Release|Debug)] bsl.sln
```

The build targets available are:

* `all`: Build the BSL libraries, tests, and execute the tests.
* `all_libs`: Build the BSL libraries. This is the default target.
* `all_tests_build`: Build the BSL libraries if needed, then build the tests.
* `all_tests_run`: Execute the BSL tests. If the libraries or tests have not been built, this target may fail.

In addition, a build configuration (see [Getting Started](Getting-Started)) can be selected by specifying
the Configuration property. The default configuration is `Release`.

For an `all` or `all_tests_run` build, the BSL tests will be executed. If any test fails, it will be noted in the console output.

### Build Output ###

The build process will create a number of subdirectories under `build` containing the build output:

* `build/include`: This contains the BSL header files used for compiling programs to use BSL.
* `build/Release`: For a `Release` configuration build, this directory contains the BSL tests (executable files with a `.t.exe` suffix).
* `build/Release/lib`: For a `Release` configuration build, this directory contains the BSL libraries.
* `build/Debug`: For a `Debug` configuration build, this directory contains the BSL tests (executable files with a `.t.exe` suffix).
* `build/Debug/lib`: For a `Debug` configuration build, this directory contains the BSL libraries.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BSL or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bsl/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BSL Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
