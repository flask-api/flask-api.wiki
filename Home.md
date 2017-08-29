# Release Instructions

1. Create branch `release/v<m.n.p>`

2. Update version in `__init__.py`

3. Update `docs/about/release_notes.md`

4. Commit as "Bump version to \<m.n.p\>"

5. Create PR into `master`

6. After CI passes:

    ```
    make upload
    pipenv run mkdocs gh-deploy
    ```
7. Merge the PR
8. Add the release to GitHub releases @ `master`
9. Merge `master` into `develop`