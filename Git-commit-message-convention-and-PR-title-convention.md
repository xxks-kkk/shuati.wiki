We follow the following convention for:

- git commit message
- PR title

```
[Problem #][Language][Main Technique][version]
```

For example:

```
[LC784][Go][Backtracking][v1]
```

In specific, `[version]` corresponds to whether this version has improvement compared to the previous version. If so, pump the major version number (e.g., from `[v1]` to `[v2]`). If the code change doesn't improve the performance (e.g., comments typo, language-usage specific syntax rewrite), use minor version number (e.g., from `[v1]` to `[v1.1]`)