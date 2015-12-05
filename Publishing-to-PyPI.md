Ensure that master is working and passing all tests.

Increment the version number in las.py.

Review the changes, using git, since the last tagged version, and add a line to docs/source/index.rst describing the changes.

commit with the message "vmaj.min".

Tag with "vmajor.minor".

Create a universal wheel:

``python setup.py bdist_wheel --universal``

This will put a new wheel file in dist/

Upload to PyPI with:

``twine upload -u USERNAME -p PASSWORD dist/blah_vmajor.minor.wheel``

That's it.
