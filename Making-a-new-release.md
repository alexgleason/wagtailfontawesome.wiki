This document will walk you, a maintainer of this package, through releasing a new version of this package.

In this example, version `1.2.3` of `wagtailfontawesome` will be released.

Before you start, make sure your repository is clean, with no uncommitted files or staged changes:

```shell
$ git status
```

The version number of the package should be bumped upwards. Edit `wagtailfontawesome/__init__.py` and set the new version number:

```python
__version__ = '1.2.3'
```

Run all the `tox` tests to ensure this new version works. In a shell, but *not* in a virtual environment, run:

```shell
$ tox
# ... A whole bunch of output and test results
congratulations :)
$
```

If the tests do not pass, go and fix them before continuing.

Next, commit and tag the version bump:

```shell
$ export VERSION='1.2.3'
$ git add wagtailfontawesome/__init__.py
$ git commit -m "Version bump to $VERSION"
$ git tag "$VERSION"
$ git push origin master "$VERSION"
```

Finally, build and upload the package. This is done using [`twine`](https://pypi.python.org/pypi/twine), which you will need to install first:

```shell
$ rm -rf dist/
$ python3 setup.py sdist bdist_wheel
$ twine upload dist/*
```