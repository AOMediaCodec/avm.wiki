Author(s): Vibhoothi, Urvang Joshi, Krishna Rapaka, Leo Zhao

**Table of Content**

[TOC]

# Introduction
This wiki page explains how to reproduce failures seen on Gitlab CI locally.

# Prerequisites
The following tools are required.

- cmake
- git 
- perl
- nasm (yasm if x86)
- doxygen
- python
- cmakelang
- clang-12, clang-tools-12, clang-format-12
- gcc 11, g++ 11
- ninja-build

# Check Stage 

### Style check

This script checks code style of files included in an MR using `clang-format` and `cmake-format`.
Specifically, AVM uses
- `clang-format`: `12.0.0`
- `cmake-format`: `0.6.13`

Ideally, you should _automate the code-formatting_ using a [pre-commit workflow](https://gitlab.com/AOMediaCodec/avm/-/blob/main/README.md#coding-style).

But, if you need to format code manually, you can use the script below:

```
#!/usr/bin/bash
BRANCH_NAME=$1
CLANG_FORMAT_PATH=usr/lib/llvm-12.0/bin
TARGET_BRANCH="${2:-'upstream/main'}"
echo "Checking $BRANCH_NAME against $TARGET_BRANCH"
echo "Applying clang-format ..."
for file in $(git diff --diff-filter=ACMR --name-only $BRANCH_NAME $TARGET_BRANCH -- "*.[hc]pp" "*.cc" "*.[ch]") ; do
    ${CLANG_FORMAT_PATH}/clang-format -i --style=file ${file}
    git add ${file}
    echo "Formatted file: $file"
done
echo "Done."

CMAKE_FORMAT_PATH=${HOME}/.local/bin/
echo "Applying cmake-format ..."
for file in $(git diff --diff-filter=ACMR --name-only $BRANCH_NAME upstream/main -- '*.cmake' CMakeLists.txt) ; do
    ${CMAKE_FORMAT_PATH}/cmake-format -i ${file}
    git add ${file}
    echo "Formatted file: $file"
done
echo "Done."
```

Here:
- First argument is the branch/commit to format.
- Second argument (optional) is the target branch to compare against (default: upstream/main).

Examples:
1. `bash avm-stylecheck.sh research-erp`: Will format `research-erp` changes against `upstream/main`
1. `bash avm-stylecheck.sh 9dfe24c31b10d6b3295c51693878dd27115d51be` Will format `9dfe24c31b10d6b3295c51693878dd27115d51be` changes against `upstream/main`
1. `bash avm-stylecheck.sh 9dfe24c31b10d6b3295c51693878dd27115d51be upstream/research-erp` Will check changes of `9dfe24c31b10d6b3295c51693878dd27115d51be` against `upstream/research-erp`.
1. `bash avm-stylecheck.sh`, will check the HEAD changes against `upstream/main`.

## MR Check
This script performs two checks:
1. Commit message length check: Fails if the first line of any of the commit messages is too long (>65 chars). Read more about related best practices at [git-scm](https://www.git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project#_commit_guidelines)

2. Executable file check: Fails if any of the non-script files in the MR have executable bit set.

## Download Test Data 
Testdata is downloaded as follows, and used in later stages for unit tests and example tests.

```
export LIBAOM_TEST_DATA_PATH=/your/path/here
cmake -B aom_testdata -GNinja
cmake --build aom_testdata --target testdata
```

This will take sometime depending on your internet connection. 
`aom_testdata` is ~718MB.


# Build Stage

## CMAKE_FLAGS used in various configurations
Common: Flags to be used in all configurations below,
    ` -DENABLE_CCACHE=1 -DENABLE_WERROR=1 -DENABLE_DOCS=0`

Additional flags for specific targets builds are,
- shared: `-DBUILD_SHARED_LIBS=1`
- no-rtcd: `-DCONFIG_RUNTIME_CPU_DETECT=0`
- rtcd: `-DCONFIG_RUNTIME_CPU_DETECT=1`
- encode-only:  `-DCONFIG_AV1_DECODER=0`
- decode-only: `-DCONFIG_AV1_ENCODER=0`
- no-thread: `-DCONFIG_MULTITHREAD=0`
- no-webm: `-DCONFIG_WEBM_IO=0`
- inspection-accounting: `-DCONFIG_INSPECTION=1 -DCONFIG_ACCOUNTING=1`
- nasm: `-DENABLE_NASM=1`
- no-examples: `-DENABLE_EXAMPLES=0`

For building the encoder depending on the target we might require additional flags apart from the ones specified above. These flags combined with targets will be called `$CMAKE_FLAGS` from now.

Furthermore, depending on the target there are additional CMAKE Flags to be used they are, these will be referred as `EXTRA_CMAKE_FLAGS` from now, 
- generic: `-DAOM_TARGET_CPU=generic`
- x86-linux-gcc: `-DCMAKE_TOOLCHAIN_FILE=build/cmake/toolchains/x86-linux.cmake`
- x86-mingw-gcc: `-DCMAKE_TOOLCHAIN_FILE=build/cmake/toolchains/x86-mingw-gcc.cmake`
- x86_64-mingw-gcc: `-DCMAKE_TOOLCHAIN_FILE=build/cmake/toolchains/x86-mingw-gcc.cmake`
- aarch64-linux-gcc: `-DCMAKE_TOOLCHAIN_FILE=build/cmake/toolchains/arm64-linux-gcc.cmake`
- ppc-linux-gcc: `-DCMAKE_TOOLCHAIN_FILE=build/cmake/toolchains/ppc-linux-gcc.cmake`

## *Building AVM*
1. `cmake -B aom_build -S . -GNinja -DCMAKE_BUILD_TYPE=Release $CMAKE_FLAGS $EXTRA_CMAKE_FLAGS`
2. `cmake --build aom_build -j 2`
3. `cmake --build aom_build --target dist`

## *Building Documentation*
1. `cmake -B aom_docs_build -GNinja -DENABLE_DOCS=1 -DENABLE_EXAMPLES=0 -DBUILD_SHARED_LIBS=0 -DCMAKE_BUILD_TYPE=Debug`
2. `cmake --build aom_docs_build --target docs`

## *Building Examples*
1. `cmake -B aom_example_build -DCMAKE_BUILD_TYPE=RelWithDebInfo -DENABLE_EXAMPLES=1 -DBUILD_SHARED_LIBS=0`
2. `cmake --build aom_example_build`

## *Building Sanitzers*
In AVM CI, we currently have 4 types of sanitizers, ie. 
- `address` 
- `undefined` 
- `integer` 
- `thread`

Please set the desired sanitizer in current environment to `AOM_SANITIZER_TYPE` variable,

For building the santizers, make sure `clang-6.0` is installed in your development environment. As current CI uses [them](https://gitlab.com/AOMediaCodec/avm/-/blob/main/.gitlab-ci.yml#L444) for building and testing,
- Explictly set clang-6 for this current session: 
    - `export PATH="/usr/lib/llvm-12.0/bin:${PATH}`
- Set `SANITIZER_BLACKLIST_FLAG` to point to current sanitizer ignore file. 
    - Navigate to avm_root folder,
        -  `cd ${avm_root}`
    - `SANITIZER_BLACKLIST_FLAG="-fsanitize-blacklist=.gitlab/SanitizerIgnores.txt"`
- Set CMAKE flags and configure 
    - `CMAKE_FLAGS="$CMAKE_FLAGS -DSANITIZE=${AOM_SANITIZER_TYPE}"`
    - `CMAKE_FLAGS="$CMAKE_FLAGS -DAOM_EXTRA_C_FLAGS=${SANITIZER_BLACKLIST_FLAG}"`
    - `CMAKE_FLAGS="$CMAKE_FLAGS -DAOM_EXTRA_CXX_FLAGS=${SANITIZER_BLACKLIST_FLAG}"`
    - `cmake -B "aom_build/$AOM_SANITIZER_TYPE" -GNinja -DCMAKE_BUILD_TYPE=RelWithDebInfo $CMAKE_FLAGS`
- `cmake --build "aom_build/$AOM_SANITIZER_TYPE" --target test_libaom`

## Previous Encode Build
This is a simple stage where the CI checks out to Commit hash before the MR ie. upstream, and builds encoder alone for a single target which is reused for doing couple of tests and comparisions.

# Test Stage

## Example Test 
For this testing, both [Test Data](#Test-Data) and [Example Build](#Building-Examples).
- `cd aom_example_build`
- Export Test-data path 
    - `export LIBAOM_TEST_DATA_PATH=/your/path/here`
- Run the below script to have the tests locally,
```shell=
for t in $(../test/examples.sh --list-tests); do
        sh ../test/examples.sh \
          --bin-path examples \
          --verbose \
          --show-program-output \
          --filter "\b$t\b"
        # Only the last return value counts. Need to break early.
        if [ $? -ne 0 ]; then
          echo "Failure running '${t}' example test, see log above for details!"
          exit 1
        fi
      done
```

## Encoding Compare
This script compares MD5 of the encoded results between Previous Encode, and Current Encode, to ensure that an MR doesn't unintentionally change the encoding output.
If there is a `STATS_CHANGED` keyword in the commit message, then the script will assume that encoding output change is intentional, and will exit gracefully.

See the sub-sections below for details on current and previous encode runs.

### Current Encode Run
This stage encodes `Vertical_Bayshore_270x480_2997.y4m` clip is used, you can download them with the following commands,
- `curl -s -S -f -O https://gitlab.com/AOMediaCodec/aom-testing/-/raw/master/test-files/Vertical_Bayshore_270x480_2997.xz`
- `unxz Vertical_Bayshore_270x480_2997.y4m`

Encoding presets used at various stages
- *All-Intra* `${AOMENC} --debug --cpu-used=0 --passes=1 --end-usage=q --qp=128 --kf-min-dist=0 --kf-max-dist=0 --use-fixed-qp-offsets=1 --deltaq-mode=0 --enable-tpl-model=0 --enable-keyframe-filtering=0 --psnr --obu --limit=30 -o "${all-intra}.obu" Vertical_Bayshore_270x480_2997.y4m 2>&1 | tee "${all-intra}.psnr.log"`
- *Random-Access* `${AOMENC} --debug --cpu-used=0 --passes=1 --lag-in-frames=19 --auto-alt-ref=1 --min-gf-interval=16 --max-gf-interval=16 --gf-min-pyr-height=4 --gf-max-pyr-height=4 --kf-min-dist=65 --kf-max-dist=65 --use-fixed-qp-offsets=1 --deltaq-mode=0 --enable-tpl-model=0 --end-usage=q --qp=128 --enable-keyframe-filtering=0 --obu --limit=30 -o random-access.obu Vertical_Bayshore_270x480_2997.y4m 2>&1 | tee "random-access.psnr.log"`
- *Low-Delay* `${AOMENC}  --debug --cpu-used=0 --passes=1 --lag-in-frames=0 --min-gf-interval=16 --max-gf-interval=16 --gf-min-pyr-height=4 --gf-max-pyr-height=4 --kf-min-dist=9999 --kf-max-dist=9999 --use-fixed-qp-offsets=1 --deltaq-mode=0 --enable-tpl-model=0 --end-usage=q --qp=128 --subgop-config-str=ld --enable-keyframe-filtering=0 --obu --limit=${AOMENC_LIMIT} -o low-delay.obu Vertical_Bayshore_270x480_2997.y4m 2>&1 | tee low-delay.psnr.log"`

All of the encoded stage output's MD5 is buffered and stored.

### Previous Encode Run
At this stage, another encodes for all the 3 preset is done with the upstream. Along with storing the MD5 for each encodes

## Static Analyzer 
Static analysis is performed using the `scan-build` tool from LLVM . There analysis is performed in two modes: 
- shallow
- deep

This is a multi-step process, 
- Set the Analyzer mode to shallow/deep
    - `export ANALYZER_MODE=shallow` or 
    - `export ANALYZER_MODE=deep`
- Set the Path to LLVM to use `scan-build`
    - export PATH="/usr/lib/llvm-12/bin:${PATH}"`
- `mkdir output-${ANALYZER_MODE}`
- Export the below function which will be used for further commands,
    - `scan_build() { scan-build --exclude third_party -o output-${ANALYZER_MODE} -analyzer-config mode=${ANALYZER_MODE} $* }`
- `scan_build cmake -B aom_build -GNinja -DCMAKE_BUILD_TYPE=Debug`
- `scan_build --status-bugs cmake --build aom_build`


## Sanitizer Tests
These tests run unit tests under different sanitizers, to check for any issues.

First, set these common environment variables: 
- `export LIBAOM_TEST_DATA_PATH=/your/path/here`
- `SANITIZER_OPTIONS=handle_segv=1:handle_abort=1:handle_sigfpe=1:fast_unwind_on_fatal=1:allocator_may_return_null=1`
- `PATH="/usr/lib/llvm-12.0/bin:${PATH}"`
- `filter="-*Large*:*MD5Test*:*TestVectorTest*:*InvalidFile*:*ExternalFrameBuffer*"`

Next, depending on the sanitizer you want to run, set these additional environment variables:
- address,
    - `SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:detect_stack_use_after_return=1"`
    - `SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:max_uar_stack_size_log=17"` 
    - `export ASAN_OPTIONS="${SANITIZER_OPTIONS}"`
- memory:
    - `export MSAN_OPTIONS="${SANITIZER_OPTIONS}"`
- thread:
    - `TSAN_OPTIONS="handle_sigfpe=1"`
    - `TSAN_OPTIONS="$TSAN_OPTIONS handle_segv=1"`
    - `TSAN_OPTIONS="$TSAN_OPTIONS handle_abort=1"`
    - `export TSAN_OPTIONS`
    - `filter="*Thread*:${filter}"`
- undefined:
    - `SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:print_stacktrace=1:suppressions=.gitlab/UBSan.supp"`
    - `export UBSAN_OPTIONS="${SANITIZER_OPTIONS}`


Finally, run the unit tests under sanitizer as follows:
> `./aom_build/${AOM_SANITIZER_TYPE}/test_libaom --gtest_filter="${filter}" 2> >(tee sanitizer.log >&2)`

The errors/warnings will be found in the santizer.log, can use the below command to see them,
> `grep -q "\(ERROR\|WARNING\): \(Address\|Thread\|Memory\|Leak\)Sanitizer:" sanitizer.log`

For UBSan output use the command below,
> `grep -q ":[[:digit:]]\+:[[:digit:]]\+: runtime error:" sanitizer.log`
