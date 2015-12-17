## Git maintenance

In general, the git workflow follows: https://www.kernel.org/pub/software/scm/git/docs/gitworkflows.html

Branches are:
* _maint_  - tracks commits that go in the next "maintenance release". Mainly bugfixes for last stable release.
* _master_ - tracks commits that go in the next release.
* _next_   - testing branch for topics. Once stable, these topics go in master.
