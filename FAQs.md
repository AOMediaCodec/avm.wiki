[[_TOC_]]

### \[1\] How can I add a command-line option for `aomenc`?

For any new command-line options, use the key-value API.

Pls refer to this example commit that adds a command-line option: https://gitlab.com/AOMediaCodec/avm/-/commit/02141605b23b47d21a3700197fb6fc7d7bfa3fd1

### \[2\] Why is the CI Pipeline for my MR stuck / not running?

The CI pipeline runs automatically only if you are a 'Developer' member of the project. If you are NOT, pls ask someone who is a 'Developer' to run the pipeline for you from the 'pipelines' tab of your MR.