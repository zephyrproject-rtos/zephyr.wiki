Zephyr uses a continuous integration service to verify pull requests and the health of various project tree on a continuous bases. On every pull request submitted to enabled projects, we run a number of tests and report status that helps administrators and members with merge permissions decide whether to merge the pull request into the tree. 


## Pull Requests

At the moment we run the following tests:

* Check commit message style using **gitlint**
* Check patches for style using **checkpatch**
* Check for new documentation warnings and errors
* We run basic sanitycheck using a pre-defined set of boards and configurations

The above tests are executed to completion, meaning that the tests continue to run even if one or many fail. The results of tests are reported with all logs and errors message on the CI status page.

## Daily Checks

On a daily basis we run the following set of tests:

* sanitycheck with the following options: _--all --enable-slow --inline-logs_
* sanitycheck with the following options: _--all --enable-slow --inline-logs_ -R

Additionally we generate the documentation for the master branch on a daily basis and post the newly generated HTML output to the [website](https://www.zephyrproject.org/doc/).
