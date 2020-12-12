## Steps to create a new version

1. Build the new package\
  `python3 ./setup.py sdist bdist_wheel`

2. Remove all python cache files\
  `find . | grep -E "(__pycache__|\.pyc|\.pyo$)" | xargs rm -rf`

3. Upload to PYPI using twine\
  `twine upload --skip-existing dist/*`
