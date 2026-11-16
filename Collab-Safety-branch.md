# Disclaimer

This is all work-in-progress, mostly still in review code and documentation that is pending submission into the relevant trees/projects. So please look at this as a proof of concept and not as the final things. Everything here, including requirements and tooling is subject to change at any time.


# Published documents from the collab-safety branch

[collab-safety branch
](https://testing.zephyrproject.org/true-traceability/index.html)

[Documentation / Requirements](https://testing.zephyrproject.org/doc/safety/build/requirements/traceability/index.html)

# Instructions

To get the true traceability app running:

1. Checkout collab-safety branch
2. west update
3. Build tests with coverage collection per test enabled

```
scripts/twister -p mps2/an385 -T tests/arch -T tests/kernel/  --coverage --coverage-tool lcov --coverage-per-test -v
```

4. Build documentation with mlx enabled

```
pip install -r scripts/requirements.txt
pip install -r doc/requirements.txt
make -C doc html-fast
```

5. Run the traceability app

```
python3 doc/_scripts/traceability_app.py  --host 0.0.0.0 --no-browser --twister twister-out/twister.json --matrix twister-out/coverage/test_matrix.json
```


Open browser and point to the announced port.


<img width="1200" alt="image" src="https://github.com/user-attachments/assets/88197ab6-d900-4db6-ad64-82c9f7c57f84" />
