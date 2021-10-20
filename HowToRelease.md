# How To Release
1. Create a branch:
```
git branch prep-x.y
git checkout prep-x.y
```
2. Update `swn/_version.py` to set `word = ""`
3. Update the date and change log notes for the release in `docs/source/changelog.rst`
4. Commit: `git commit -m "Prepare version x.y"`, create PR, check status and logs
5. Create tag:
```
git tag x.y
git push origin --tags
```
6. Create release on GitHub using tag
7. Create package for PyPI with:
```
rm -rf build
python -m build
python -m twine upload dist/*
```
6. ... TODO ...