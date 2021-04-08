Some misc notes on how this was built. Since things change so fast...

## Releasing
1. Update setup.cfg with latest version #
2. Commit changes to develop
1. Merge branches into develop
2. Merge develop into main
3. Create a github release with new tag

## Packaging
https://packaging.python.org/tutorials/packaging-projects/

build distribution
`py -m build`

upload to testpypi
`py -m twine upload --repository testpypi dist/*`


https://ao.gl/how-to-package-a-python-app-pip-for-pypi/


## Other
https://docs.python.org/3/tutorial/venv.html
