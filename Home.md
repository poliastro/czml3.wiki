## How to release

Tag:

```
$ git tag -a v0.1.3 -m "Version 0.1.3"
$ git push --tags
```

Upload to test PyPI:

```
$ python setup.py sdist bdist_wheel
$ twine upload dist/* --repository-url https://test.pypi.org/legacy/
```

Check and upload to production PyPI:

```
$ twine upload dist/*
```