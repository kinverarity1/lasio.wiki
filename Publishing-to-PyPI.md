1. Ensure that ``master`` is working and passing all tests
2. Make sure there are no significant staged changes.
3. Make these changes:
 - Increment ``__version__`` in las.py
 - Review the changes since the last tagged version (using git), and add a summary line to docs/source/index.rst
4. Commit these changes with the message "major.minor"
5. Tag with "major.minor"
6. Create a universal wheel:
   ``python setup.py bdist_wheel --universal``
7. This will put a new wheel file in ``dist/``
8. Upload to PyPI with:
   ``twine upload -u USERNAME -p PASSWORD dist/blah_vmajor.minor.wheel``

That's it.