1. Ensure you are on master: ``git checkout master``
2. Make sure there are no staged changes.
2. Ensure tests are passing (local and Travis CI): ``py.test``
4. Find changes since last version release: see [list of commits](https://github.com/kinverarity1/lasio/commits/master).
5. Summarise these changes in CHANGELOG.md
3. Increment ``__version__`` in ``__init__.py`` AND ``setup.py``
4. Commit with a message e.g. ``v1.3``
5. Tag with the same message e.g. ``git tag v1.3``
6. Push to github - first the commit: ``git push github master``
7. ..and then push the new tag: ``git push github tag v1.3``
6. Create a universal wheel:
   ``python setup.py bdist_wheel --universal``
7. This will put a new wheel file in ``dist/``
8. Upload to PyPI with:
   ``twine upload -u USERNAME -p PASSWORD dist/blah_vmajor.minor.wheel``
9. Create a new GitHub release - https://github.com/kinverarity1/lasio/releases/new - select the tag, and copy the CHANGELOG text in.
10. Copy the wheel file into the release page.
11. Publish the release.

That's it.