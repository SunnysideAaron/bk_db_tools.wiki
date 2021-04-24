Some misc notes on how this was built. Since things change so fast...

## Releasing
1. Update setup.cfg with latest version #
2. Commit changes to develop
3. Merge branches into develop
4. Merge main into develop
5. Merge develop into main
6. Create a github release with new tag
7. Package to pypi
    * build distribution `py -m build`
    * upload to pypi `py -m twine upload dist/*`
    * Additional notes: https://packaging.python.org/tutorials/packaging-projects/
    * https://ao.gl/how-to-package-a-python-app-pip-for-pypi/
8. Update [[Changelog|Changelog]]

## Other
https://docs.python.org/3/tutorial/venv.html
