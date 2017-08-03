## Find release tag dates
From within a cloned zephyr git repo on your host computer:
```
git for-each-ref --sort=taggerdate --format '%(refname) %(taggerdate)' refs/tags \
   | grep "zephyr-v"
```
