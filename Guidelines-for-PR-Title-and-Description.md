# Overview

In this wiki, we note some general guidelines for writing a good PR title and description.

**_Keep in mind: PR title and PR description will become the commit message after the PR is merged._**

# PR Title

Single line quick description of what is being added / changed / fixed.

## Good Examples:

1. `Bugfix for for feature foo in situation bar`
2. `CWG-Ennn: <proposal name>`
3. `Speed up function foo by adding AVX2 SIMD`

etc

## Bad Examples:

1. `Fix #nnn`
2. `Fix issue #nnn`

# PR Description

Multiple line description of what / why is being changed. Provide any relevant context and be descriptive, so that developers in future can read this to understand the PR.

## Good Examples:

(1)

```
Earlier, the code was crashing in foo situation because of bar. We fix this by doing baz.

Fixes #nnn
```

(2)

```
This proposal introduces a new mode foo that improves bar.

STATS_CHANGED
```

(3)

```
Function foo was taking x% of the runtime. We speed it up by adding AVX2 SIMD
versions that speed up these functions by y%.
```

## Keywords in PR Description

Some of the examples in PR description use some special keywords:

* Keywords in `fixes` can be used to automatically close the relevant issue after an PR is merged. See [github doc](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests).
* Keyword `STATS_CHANGED` is required in **both** _commit message_ and _PR description_, when an PR is expected to change encoder output.
