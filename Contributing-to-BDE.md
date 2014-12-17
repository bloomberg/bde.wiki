# Contributing to BDE #

If you'd like to help us improve and extend BDE and become a part of the BDE community,
then we welcome your contributions! Below you will find some simple steps required to be able to contribute to BDE. If you have
any questions about this process or any other aspect of contributing to a Bloomberg open source project, feel free to send an email to
[open-tech@bloomberg.net](mailto:open-tech@bloomberg.net) and we'll get your questions answered as quickly as we can.

### Contribution Licensing ###

Since BDE is distributed under the terms of the [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0.html), contributions that you make
to BDE are licensed under the same terms. In order for us to be able to accept your contributions, we will need explicit confirmation from you that you
are able and willing to provide them under these terms, and the mechanism we use to do this is called a Developer's Certificate of Origin [DCO](Developer-Certificate-of-Origin-1.1).
This is very similar to the process used by the Linux(R) kernel, Samba, and many other major open source projects.

To participate under these terms, all that you must do is include a line like the following as the last line of the commit message for each commit in your contribution:

```
Signed-Off-By: Random J. Developer <random@developer.example.org>
```

You must use your real name (sorry, no pseudonyms, and no anonymous contributions).

### Producing changes (patches) for BDE ###

We hope to enlist software developers who share our goals to extend the BDE libraries. One of the key goals of these libraries is to
maintain a high level of quality and a high degree of uniformity in documentation, testing, and implementation, so contributors should
read over the [style conventions](Introduction-to-BDE-Coding-Standards) used in the libraries, and in
addition should understand the rigorous testing required for all changes.

### Sending code contributions ###

Like other projects hosted on GitHub, you are of course free to fork our BDE repository as many times as you wish, create branches and work
on your contributions in your fork. To prepare a specific contribution for considering (and eventually merging), there are a few steps you need
to follow:

* Ensure that your contribution is in its own branch in your fork of the BDE repository (no other changes should be in the branch).
* Each commit in your branch that you are submitting must have *your* email address as the 'author'. If you are contributing on behalf of your employer (for example, if you are a Bloomberg employee) your commits must have your corporate email address in the 'author' field. If you need to configure this specifically for your clone of the BDE repository (because you also work on other projects using ```git```), use ```git config user.email <address>``` in that repository clone to set the address for that single clone.
* Each commit in your branch must include a Signed-Off-By line indicating your acceptance of the contribution terms outlined above. This can be added by Git itself, by including the ```-s``` command line argument when you run ```git commit```.
* Use ```git rebase``` to ensure that your contribution applies cleanly to the *current* HEAD of the ```master``` branch in the BDE repository. This also provides a good opportunity to 'squash' any commits in your branch that you'd rather not have live on in infamy!
* Create a GitHub 'pull request' for your branch, and select the ```submissions``` branch in the BDE repository as the target branch. We use
this branch as the target for pull requests to avoid mistaken merges into the ```master``` branch. If you submit a pull request targeted at
```master```, it will be closed and you'll have to resubmit it.

After your pull request has been created, one of the BDE team developers will review it, and may ask you questions and comment on your changes
in the GitHub issue associated with it. When they are satisfied that the code in the pull request is ready for further review and testing, it
will be pulled into the internal development systems at Bloomberg, where it will be thoroughly tested against a number of production platforms to
ensure it does not cause any regressions or unexpected behavior. When this process is complete, the contribution will be merged to ```master```
and your pull request will be closed. (Note that it will be closed, not merged, because it was intentionally targeted at the ```submissions``` branch).

### Code-Review Accounts ###
Code reviews for very simple submissions may be handled on github, but more complex code reviews will be performed on BDE's phabricator instance:  https://review.openbloomberg.com

https://review.openbloomberg.com is **read-only by default**. To update a review you need to be logged in.  To request an account, just ask on any issue or pull request.

The login page is here: https://review.openbloomberg.com/login

### How to Create a Phabricator Review ###

For complex submissions, we may ask you to create a Phabricator review yourself.

1. Install Arcanist.  Instructions are available on the [Arcanist website](https://secure.phabricator.com/book/phabricator/article/arcanist_quick_start/#install-arcanist).  Follow the instructions listed under: "Install Arcanist" and "Install Arcanist Credentials."  You will not need to configure your project, since BDE has already been configured to work with Arcanist.

2. Each time you want to submit or update a review, check out the branch that contains your work, and run the following Arcanist command:

```
    $ arc diff
```

For more details, see the [Arcanist User's Guide](https://secure.phabricator.com/diviner/find/?name=Arcanist_User_Guide%3A_arc_diff&type=article&jump=1).

### Final comments ###

Finally, note that the BDE libraries are in active use within
Bloomberg, and we are still working out a workflow and process that will allow us to
accept contributions without breaking internal software that depends
on these libraries. We gratefully accept contributions, though
integration into an official release may take some time as
contributions move through our processes.

Questions, Comments, and Feedback
===============================
If you have questions, comments, suggestions for improvement or any other inquiries regarding BDE or this wiki, feel free to open an issue
in the [issue tracker](http://github.com/bloomberg/bde/issues).

___
<a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-sa/3.0/80x15.png" /></a>&nbsp;&nbsp;<span xmlns:dct="http://purl.org/dc/terms/" href="http://purl.org/dc/dcmitype/Text" property="dct:title" rel="dct:type">BDE Wiki</span> by <a xmlns:cc="http://creativecommons.org/ns#" href="http://bloomberg.com/company" property="cc:attributionName" rel="cc:attributionURL">Bloomberg Finance L.P.</a> is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/3.0/deed.en_US">Creative Commons Attribution-ShareAlike 3.0 Unported License</a>.