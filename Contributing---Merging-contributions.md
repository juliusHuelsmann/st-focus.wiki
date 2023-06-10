
- Merge contributions to patch_focus. If contribution was performed to `st`, cherry-pick commit after adding remote `st`

```
git format-patch [versionst] --stdout >> st-focus-20230610-st-0.9.diff`
```

Example:
```
git format-patch 68d1ad9b54e952e3079356aeab8ab37e44c56c2c --stdout >> st-focus-20230610-68d1ad9.diff
```
- Ideally release to "main" version in st repo ("productive use").

- Release in st repo as a release

- Update this README: add contributer, add new release
- Push to st website