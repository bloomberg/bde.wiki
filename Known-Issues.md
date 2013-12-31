# Known Issues #

In addition to any open http://github.com/bloomberg/bsl/issues in the [BSL issue
tracker](http://github.com/bloomberg/bsl/issues),
below are some additional http://github.com/bloomberg/bsl/issues that may experienced on some
platforms while building, testing or using BSL.

* 'bsl' fails to compile using Xcode 5

The 'bsl' package group will fail to compile when using Xcode 5. This issue is
currently being investigated. See the relevant open issues in the Issues page
for more details (in particular #92 and #102). For now, please use Xcode 4 instead.

* Virtualization causes bsls_atomic.t cases 7/8 to appear to hang

When these test cases are run in a virtual machine, they
run very slowly, to the point that they appear to be
hung. In fact they are progressing, but are proceeding so slowly
that they will take more than 24 hours to complete. This behavior
has been seen in both VirtualBox and VMware Player, on both
GNU/Linux and Microsoft Windows host platforms. For this reason, a filter
has been defined in tools/test_filter.py to skip these test cases when
executed on a virtual machine, which can be activated by specifying the
 ```HOST=VM``` environment variable to the build process.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BSL or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bsl/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BSL Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.
