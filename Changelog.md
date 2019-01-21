## Introduction

Each repository in the BHoM organisation keeps a `changelog.md` file. This file will be updated for every release. 

Any notable change being made in any of the repositories should be logged in its changelog, following the [guidance outlined here](https://keepachangelog.com/en/1.0.0/). The changes should be sorted into the following categories:

- `Added` for new features.
- `Changed` for changes in existing functionality.
- `Deprecated` for soon-to-be removed features.
- `Removed` for now removed features.
- `Fixed` for any bug fixes.
- `Security` in case of vulnerabilities.


## Pull requests

To simplify the managing of the changelog it is best practice to note what has changed at the time of a pull request. To avoid having any merge conflicts for the `changelog.md` file itself, this will be done in the  body of the pull request using the [PULL_REQUEST_TEMPLATE.md](https://github.com/BHoM/BHoM/blob/master/docs/PULL_REQUEST_TEMPLATE.md). 
In Changelog section, describe the changes in a bulleted list, under the correct category - use level four heading (`####`) to identify the category.

For example:

```
### Changelog

#### Added:
- `Query.Tangent()` Query method added in the `Structure_Engine` for `Bar` class
```

The entries made here will be mined for the next release and added to the changelog.md in one go.
