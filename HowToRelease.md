# How To Release
1. Make a new branch: `git checkout -b version-0.8`
1. Update the date and change log notes for the release in `docs/source/changelog.rst`
1. Update CITATION.cff, modify "version" and "date-released" items
1. Create a commit with message, e.g., `git commit -m "RLS: 0.8"`, make a Pull Request and Merge if checks look good.
1. Do a local pull `git checkout main && git pull`
1. Tag a release and push `git tag 0.8`
1. Push tags to remote `git push --tags` then wait for docs to be made to copy [changelog entries](https://mwtoews.github.io/surface-water-network/changelog.html) to copy/paste
1. Create release on GitHub using tag with title, e.g., "Version 0.8" and description from a copy/paste from previous step
1. (TODO: remove this after publishing is OK). Create package for PyPI with:
```
pip install build twine
rm -rf build dist *.egg-info
python -m build
python -m twine check --strict dist/*
python -m twine upload dist/*
```