# Overview

In this wiki, we note some general guidelines for writing a good MR title and description.

**_Keep in mind: MR title and MR description will become the commit message after the MR is merged._**

# MR Title

Single line quick description of what is being added / changed / fixed.

## Good Examples:

1. `Bugfix for for feature foo in situation bar`
2. `CWG-Ennn: <proposal name>`
3. `Speed up function foo by adding AVX2 SIMD`

etc

## Bad Examples:

1. `Fix #nnn`
2. `Fix issue #nnn`

# MR Description

Multiple line description of what / why is being changed. Provide any relevant context and be descriptive, so that developers in future can read this to understand the MR.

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

## Keywords in MR Description

Some of the examples in MR description use some special keywords:

* Keywords in `fixes` can be used to automatically close the relevant issue after an MR is merged. See [gitlab doc](https://docs.gitlab.com/ee/user/project/issues/managing_issues.html#default-closing-pattern).
* Keyword `STATS_CHANGED` is required in **both** _commit message_ and _MR description_, when an MR is expected to change encoder output.