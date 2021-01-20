## Steps to create a new version

1. Build the new package

    `python3 ./setup.py sdist bdist_wheel`

2. Upload to PYPI using twine

    `twine upload --skip-existing dist/*`
