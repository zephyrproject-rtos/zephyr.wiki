# Overview

This page documents the Release manager responsibilities so that it serves as a knowledge repository for Release managers.

# Milestones

The description of the different Milestones leading to a release can be found in the following Program Management sections:

* [Milestone definitions](https://github.com/zephyrproject-rtos/zephyr/wiki/Program-Management#milestone-definitions)
* [Planned Milestones](https://github.com/zephyrproject-rtos/zephyr/wiki/Program-Management#planned-milestone-dates)

# Tagging

Use annotated tags:

```
Edit VERSION file
git tag -a v1.11.0-rc1
git push upstream <tag name>
git shortlog v1.10.0..master 
```
