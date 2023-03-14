# Pre-requisites

It's assumed you're working on a fork of this repository with git remotes upstream (this repository) and origin (the fork).

# Prior to tag

Create a release branch, e.g. release/3.x

```bash
export VERSION=v3.y.z
git checkout -b release/${VERSION:?}
```

Version bump the [tools.setuptools_scm] fallback_version to the new release version in
* ``biomedicus_client/pyproject.toml``
* ``pyproject.toml``

Pin the floating dependencies to current stable version
* "mtap" in ``biomedicus_client/pyproject.toml``
* "edu.umn.nlpie:mtap" in ``java/build.gradle``
* "biomedicus_client" in ``pyproject.toml``

Commit changes.

Tag commit with the release tag. Push both branch and tag to GitHub (This is necessary in order for the build to pick up the correct version #s for artifacts and for the pinned version of biomedicus_client in biomedicus to match the version that gets built).

```bash
git tag ${VERSION:?}
git push --atomic origin release/${VERSION:?} ${VERSION:?}
```

Pull request and merge this release branch.

# Tag

After switching back to main branch and syncing, create a signed tag and push this upstream.

```bash
git tag -a -s ${VERSION:?} -m "Release Message"
git push upstream ${VERSION:?}
```

# Push to PyPI

```bash
pip install build twine
rm -r build dist biomedicus_client/build
python -m build -s -w -o dist biomedicus_client/
python -m build -s -w .
twine check dist/*
twine upload dist/*
```

# Post-release

Create a pull request that re-floats (uses stable version as lower bound):
* "mtap" in ``biomedicus_client/pyproject.toml``
* "edu.umn.nlpie:mtap" in ``java/build.gradle``
* "biomedicus_client" in ``pyproject.toml``

Draft a GitHub release for the release tag which documents any relevant changes.