# Known Issues #

In addition to any open issues in the [BDE issue
tracker](https://github.com/organizations/bloomberg/dashboard/issues),
below are some additional issues that may experienced on some
platforms while building, testing or using BDE.

* Virtualization causes bsls_atomic.t cases 7/8 to appear to hang

When these test cases are run in a virtual machine, these test
cases run very slowly, to the point that they appear to be
hung. In fact they are progressing, but are proceeding so slowly
that they will take more than 24 hours to complete. This behavior
has been seen in both VirtualBox and VMware Player, on both
GNU/Linux and Microsoft Windows host platforms. For this reason, a filter
has been defined in tools/test_filter.py to skip these test cases when
executed on a virtual machine, which can be activated by specifying the
 ```HOST=VM``` argument or environment variable to the build process.
