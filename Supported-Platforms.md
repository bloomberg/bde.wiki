Supported Platforms
===================

GNU/Linux
---------

BSL has been [built](Building-BSL-On-GNU-Linux) and tested on the Linux distributions/versions listed below. In some cases, special steps are required to build on a
particular distribution or version; in those cases, they are noted along with that entry. Except where noted, BSL was built using the
distribution's standard toolchain (compiler, linker, C++ standard library, etc.).

All distributions supported using **32-bit x86** or **64-bit x86_64** processors:

* **Debian 6.0.6**
* **Fedora 17**
* **Fedora 18**
* **SUSE Linux Enterprise Server 11.4**
  * Note: openSUSE 11.4 should also support BSL since it is nearly identical to SLES 11.4.
* **SUSE Linux Enterprise Server 12.2**
  * Note: openSUSE 12.2 should also support BSL since it is nearly identical to SLES 12.2.
* **Red Hat Enterprise Linux 5.9**
  * Note: CentOS 5.9 and Oracle Linux 5.9 should also support BSL since they are nearly identical to RHEL 5.9.
  * Note: RHEL 5.9 includes Python 2.4.x, which is not compatible with the build system that BSL uses. Python 
    2.6 can be installed from the EPEL repository to solve this problem.
* **Red Hat Enterprise Linux 6.4**
  * Note: CentOS 6.4 and Oracle Linux 6.4 should also support BSL since they are nearly identical to RHEL 6.4.
* **Ubuntu 12.04.1**

Microsoft Windows
-----------------

BSL has been [built](Building-BSL-On-Microsoft-Windows) and tested on various versions of Microsoft Windows. BSL requires Visual Studio 2010 or 
Visual Studio Express for C++ 2010. BSL supports both 32-bit x86 and 64-bit x86_64 operating systems, however
Visual Studio Express has only been tested for 32-bit x86 builds.

* **Microsoft Windows XP** with Service Pack 2 or later
* **Microsoft Windows Vista**
* **Microsoft Windows 7**
* **Microsoft Windows Server 2003**
* **Microsoft Windows Server 2008**

Unix
----

BSL has been built and tested on a number of Unix and Unix-derived platforms.

* **[Apple Mac OS X](Building-BSL-On-Mac-OS-X)** 10.6 64-bit x86_64 with Xcode 4.4 (deprecated), 10.8 64-bit x64_64 with Xcode 4.5 (current, and using Clang-based compiler only)

* **[FreeBSD](Building-BSL-On-FreeBSD)** 8.3 and 9.0

* **[Solaris 10 (SunOS 5.10)](Building-BSL-On-Oracle-Solaris)** on 64-bit SPARC with either Sun Studio 12 or GCC 4.3.x

* **[IBM AIX 6.1](Building-BSL-On-IBM-AIX)** 64-bit POWER with IBM XL C++ 10.1

    Note: Building `bslstl_list.t` on IBM AIX currently requires `pmr21426`.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BSL or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bsl/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BSL Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
