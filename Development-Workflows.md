Here we have a collection of gazelib development conventions and workflows. If the convention changes, please update to avoid conflicts.

## Use `git`

To develop, clone the repository from GitHub:

    $ git clone https://github.com/infant-cognition-tampere/gazelib

Make changes to files, add them to commit, and do commit:

    (edit README.rst)
    $ git add README.rst
    $ git commit -m "Improved documentation"

List files that are not added or not committed:

    $ git status

Push local commits to GitHub:

    $ git push

Ignore some files by editing `.gitignore`:

    $ nano .gitignore


## Use `conda`

Why? First, for compability testing i.e. to ensure that gazelib requires only the packages that are installed in the environment. Second, to conveniently prevent global installation of gazelib's requirements.

Create new conda environment

    $ conda create --name gazepy27 python=2 numpy scipy nose-cov

Activate environment

    $ source activate gazepy27
    (do testing, compile docs, etc)

Deactivate environment

    $ source deactivate

## Testing with `nose`

We test for both python 2 and python 3. Run:

    $ make testpy2
    $ make testpy3

The commands create a `conda` environment, install everything and run tests. The See `Makefile` for all available unit testing options, including faster but not so complete options.

<!---
## Use `pyenv`

Manage multiple Python versions by using [pyenv](https://github.com/yyuu/pyenv). The setup might take some time but it is totally worth it. After the setup you can have multiple Python versions installed e.g. `python2`, `python3.3`, and `python3.5.0`. You can set the version of the default `python` interpreter with `$ pyenv global 2.7.6` and install new versions with `$ pyenv install 3.5.0`.
--->

<!---
## Test with `tox`

To ensure that the code runs on multiple Python versions, we use [tox](https://tox.readthedocs.org/en/latest/). With `pyenv` it makes testing so easy (after correct setup). Just run:

    $ tox

For Tox + Travis CI + [Coveralls](https://coveralls.io/github/infant-cognition-tampere/gazelib) integration, see:

- https://www.rfk.id.au/blog/entry/testing-better-coverage-tox/
- http://coverage.readthedocs.org/en/latest/
- https://github.com/z4r/python-coveralls
- https://github.com/ryanhiebert/tox-travis
- http://jsatt.com/blog/using-tox-with-travis-ci-to-test-django-apps/
- http://agiliq.com/blog/2014/05/continuous-integration-with-travis-and-coverallsio/
- https://github.com/openwebinars-django/testango
--->

## Validate reStructuredText `.rst`

Validate README.rst at [rst.ninjs.org/](http://rst.ninjs.org/).


## Version release

1.  Create a release branch from `develop`: `$ git checkout -b release-1.2.3`.
1.  Change version string in `gazelib/package.py`. This is automatically used in `setup.py`.
1.  Change version string in `docs/source/conf.py`.
1.  Run tests. See *Testing*.
1.  Update documentation. See *Compile documentation*.
1.  Git commit: `$ git commit --all -m "v1.2.3 release"`
1.  Merge to master: `$ git checkout master` and `$ git merge --no-ff release-1.2.3 -m 'Merge release'`
1.  Create a signed tag: `$ git tag -a 1.2.3 -m "v1.2.3"`
1.  Push commits and tags: `$ git push && git push --tags`
1.  Publish to PyPI. See *Publishing to PyPI*.
1.  Switch back to develop to avoid accidentally committing to master: `$ git checkout develop`
1.  Merge to develop: `$ git merge --no-ff release-1.2.3 -m 'Merge release'`
1.  Remove the obsolete release branch: `$ git branch -d release-1.2.3`

See also [a successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/).


## Publishing to PyPI

Follow [python packaging instructions](https://python-packaging-user-guide.readthedocs.org/en/latest/distributing/):

1.  Clean your build to avoid obsolete files: `rm -rf build/ dist/`
2.  Create an unpacked sdist: `$ python setup.py sdist`
3.  Create a universal wheel: `$ python setup.py bdist_wheel --universal`
    - If you see `invalid command 'bdist_wheel'`, run `$ pip install wheel` and try again.
4.  If this is the **first** release, go to PyPI and [register the project by filling the package form](https://pypi.python.org/pypi?%3Aaction=submit_form>) by uploading `gazelib.egg-info/PKG_INFO` file. 
5.  Upload the package with twine:

    1. Sign the dist: `$ gpg --detach-sign -a dist/gazelib-1.2.3.tar.gz` and `$ gpg --detach-sign -a dist/gazelib-1.2.3-py2.py3-none-any.whl`
    2. Upload: `twine upload dist/gazelib-1.2.3*` (will ask your PyPI password)

6. Package published!

Updating the package takes same steps except the registration and uploading `PKG_INFO`.



Compile documentation
---------------------

ReadTheDocs.org builds the documentation automatically after push to GitHub. Manage ReadTheDocs build at [readthedocs.org/projects/gazelib](https://readthedocs.org/projects/gazelib/). However, automatic API documentation that we are using is not run automatically and therefore we have to update the documentation by hand. See *update documentation* below.

ReadTheDocs requires documents to be compatible with Sphinx. With the following you should be able to install it and setup all stuff needed.

    $ pip install sphinx
    $ mkdir docs
    $ cd docs
    $ sphinx-quickstart
    $ cd ..
    $ sphinx-apidoc -o docs/source gazelib
    $ cd docs
    $ nano index.rst
    $ pip freeze > requirements.txt
    $ make html

Update documentation:

    $ sphinx-apidoc --force -o docs/source gazelib

At ReadTheDocs, go to Advanced Settings and turn on virtualenv. Requirements file is available at `docs/requirements.txt`.

The command `sphinx-quickstart` asked your name. If your name contains non-ASCII letters e.g. `Akseli Palén`, edit `docs/conf.py` and turn all instances to unicode strings: `'Akseli Palén'` to `u'Akseli Palén'`. There is instances even near the end of the long file.