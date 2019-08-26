# Development Tasks

Run the tests locally:

```bash
./run_tests.py
```

Build package locally:

```bash
./build.sh
```

Build and deploy the API docs:

```bash
(cd docs && make clean html) && ghp-import -n -p docs/_build/html/
```
