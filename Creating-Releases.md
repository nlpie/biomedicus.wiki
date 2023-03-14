# Prior to tag

Create a release branch, e.g. release/3.x. 

Version bump the [tools.setuptools_scm] fallback_version to the new release version in
* ``biomedicus_client/pyproject.toml``
* ``pyproject.toml``

Pin the floating dependencies to current stable version
* "mtap" in ``biomedicus_client/pyproject.toml``
* "edu.umn.nlpie:mtap" in ``java/build.gradle``
* "biomedicus_client" in ``pyproject.toml``

Pull request and merge this release branch.

# Tag

After switching back to main branch and syncing (assumed you're working on a fork with origin and upstream remotes):

```bash
export VERSION=v3.0.0
git tag -a -s ${VERSION:?} -m "Release Message"
git push origin ${VERSION:?}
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