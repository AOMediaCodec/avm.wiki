Author(s): Vibhoothi, Urvang Joshi, Krishna Rapaka, Leo Zhao

**Table of Content**

[TOC]

# Introduction
This wiki page explains how to reproduce failures seen on [Gitlab CI](https://gitlab.com/AOMediaCodec/avm/-/pipelines) locally.
Note that [gitlab-ci.yml](https://gitlab.com/AOMediaCodec/avm/-/blob/main/.gitlab-ci.yml) is the source of truth.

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

## Build AVM in Various Configurations

CI tests AVM codebase compilation in a number of different configurations.

To reproduce a particular compilation locally:

(1) Note the `CMake Flags` and `Extra CMake Flags` in the log of a particular job. Then set environment variables `CMAKE_FLAGS` and `EXTRA_CMAKE_FLAGS` accordingly.

For example, a log may have:
```
CMake Flags:       -DENABLE_CCACHE=1 -DENABLE_WERROR=1 -DENABLE_DOCS=0 -DCONFIG_INSPECTION=1 -DCONFIG_ACCOUNTING=1
Extra CMake Flags: -DAOM_TARGET_CPU=generic
```
In that case, we set:
```
```

(2) Compile as follows:
```
cmake -B aom_build -S . -GNinja -DCMAKE_BUILD_TYPE=Release $CMAKE_FLAGS $EXTRA_CMAKE_FLAGS
cmake --build aom_build -j 2
cmake --build aom_build --target dist
```

## Build Documentation
```
cmake -B aom_docs_build -GNinja -DENABLE_DOCS=1 -DENABLE_EXAMPLES=0 -DBUILD_SHARED_LIBS=0 -DCMAKE_BUILD_TYPE=Debug
cmake --build aom_docs_build --target docs
```

## Build Examples
```
cmake -B aom_example_build -DCMAKE_BUILD_TYPE=RelWithDebInfo -DENABLE_EXAMPLES=1 -DBUILD_SHARED_LIBS=0
cmake --build aom_example_build
```

## Build Unit Tests with Sanitizers
In AVM CI, build stage uses 5 types of sanitizers: 
- `address` 
- `undefined` 
- `integer` 
- `thread`

Build AVM using desired sanitizer as follows:

```
AOM_SANITIZER_TYPE=<one_of_the_types_above>
export PATH="/usr/lib/llvm-12.0/bin:${PATH}"
SANITIZER_BLACKLIST_FLAG="-fsanitize-blacklist=${PWD}/.gitlab/SanitizerIgnores.txt"

CMAKE_FLAGS="-DENABLE_CCACHE=1 -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++ -DENABLE_EXAMPLES=0"
CMAKE_FLAGS="$CMAKE_FLAGS -DSANITIZE=${AOM_SANITIZER_TYPE}"
CMAKE_FLAGS="$CMAKE_FLAGS -DAOM_EXTRA_C_FLAGS=${SANITIZER_BLACKLIST_FLAG}"
CMAKE_FLAGS="$CMAKE_FLAGS -DAOM_EXTRA_CXX_FLAGS=${SANITIZER_BLACKLIST_FLAG}"

cmake -B "aom_build/$AOM_SANITIZER_TYPE" -GNinja -DCMAKE_BUILD_TYPE=RelWithDebInfo $CMAKE_FLAGS
cmake --build "aom_build/$AOM_SANITIZER_TYPE" --target test_libaom
```

# Test Stage

## Run Unit Tests with Sanitizers
These tests run unit tests under different sanitizers, to check for any issues.

(1) Build using desired sanitizer as described in [Build Unit Tests with Sanitizers](#build-unit-tests-with-sanitizers)

(2) Set some environment variables, common to all sanitizers: 

```
export LIBAOM_TEST_DATA_PATH=/your/path/here
SANITIZER_OPTIONS=handle_segv=1:handle_abort=1:handle_sigfpe=1:fast_unwind_on_fatal=1:allocator_may_return_null=1
export PATH="/usr/lib/llvm-12.0/bin:${PATH}"
filter="-*Large*:*MD5Test*:*TestVectorTest*:*InvalidFile*:*ExternalFrameBuffer*"
```

(3) Set additional environment variables, depending on the desired sanitizer:
- **address sanitizer:**
```
SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:detect_stack_use_after_return=1"
SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:max_uar_stack_size_log=17"
export ASAN_OPTIONS="${SANITIZER_OPTIONS}"
```

- **memory sanitizer:**
```
export MSAN_OPTIONS="${SANITIZER_OPTIONS}"`
```

- **thread sanitizer:**
```
TSAN_OPTIONS="handle_sigfpe=1"
TSAN_OPTIONS="$TSAN_OPTIONS handle_segv=1"
TSAN_OPTIONS="$TSAN_OPTIONS handle_abort=1"
export $TSAN_OPTIONS
filter="*Thread*:${filter}"
```

- **undefined/integer sanitizer:**
```
SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:print_stacktrace=1"
SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:report_error_type=1"
SANITIZER_OPTIONS="${SANITIZER_OPTIONS}:suppressions=.gitlab/UBSan.supp"
export UBSAN_OPTIONS="${SANITIZER_OPTIONS}"
```

(4) Finally, run the unit tests under sanitizer as follows:
```
./aom_build/${AOM_SANITIZER_TYPE}/test_libaom --gtest_filter="${filter}" 2> >(tee sanitizer.log >&2)
```

The errors/warnings can be found in the `santizer.log` file.

## Example Tests
Unlike unit tests, this stage tests binaries (like `aomenc`, `aomdec` etc) directly with different command-line options.

To reproduce:

(1) Get testdata as described in [Download Test Data](#download-test-data) section.

(2) Build examples as described in [Build Examples](#build-examples) section.

(3) Run the tests as follows:

```
cd aom_example_build`
export LIBAOM_TEST_DATA_PATH=/your/path/here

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

## Encoding Comparison
This stage compares MD5 of the encoded results between:
* Previous Encode (base commit of the MR) and
* Current Encode (last commit of the current MR)

to ensure that an MR doesn't unintentionally change the encoding output.

If there is a `STATS_CHANGED` keyword in any of the commit messages of the MR, then the script will assume that encoding output change is intentional, and will exit gracefully.

The previous and current encodes are performed on the clip `Vertical_Bayshore_270x480_2997.y4m`, which can be downloaded as below:
```
curl -s -S -f -O https://gitlab.com/AOMediaCodec/aom-testing/-/raw/master/test-files/Vertical_Bayshore_270x480_2997.xz
unxz Vertical_Bayshore_270x480_2997.y4m
```

The clip is encoded in 3 configurations as noted below:

**1. All-Intra:** 
```
${AOMENC} --debug --cpu-used=0 --passes=1 --end-usage=q --qp=128 --kf-min-dist=0 --kf-max-dist=0 --use-fixed-qp-offsets=1 --deltaq-mode=0 --enable-tpl-model=0 --enable-keyframe-filtering=0 --psnr --obu --limit=30 -o "${all-intra}.obu" Vertical_Bayshore_270x480_2997.y4m 2>&1 | tee "${all-intra}.psnr.log"
```

**2. Random-Access:**
```
${AOMENC} --debug --cpu-used=0 --passes=1 --lag-in-frames=19 --auto-alt-ref=1 --min-gf-interval=16 --max-gf-interval=16 --gf-min-pyr-height=4 --gf-max-pyr-height=4 --kf-min-dist=65 --kf-max-dist=65 --use-fixed-qp-offsets=1 --deltaq-mode=0 --enable-tpl-model=0 --end-usage=q --qp=128 --enable-keyframe-filtering=0 --obu --limit=30 -o random-access.obu Vertical_Bayshore_270x480_2997.y4m 2>&1 | tee "random-access.psnr.log"
```

**3. Low-Delay:**
```
${AOMENC}  --debug --cpu-used=0 --passes=1 --lag-in-frames=0 --min-gf-interval=16 --max-gf-interval=16 --gf-min-pyr-height=4 --gf-max-pyr-height=4 --kf-min-dist=9999 --kf-max-dist=9999 --use-fixed-qp-offsets=1 --deltaq-mode=0 --enable-tpl-model=0 --end-usage=q --qp=128 --subgop-config-str=ld --enable-keyframe-filtering=0 --obu --limit=${AOMENC_LIMIT} -o low-delay.obu Vertical_Bayshore_270x480_2997.y4m 2>&1 | tee low-delay.psnr.log"
```


## Static Analysis
Static analysis is performed using the `scan-build` tool from LLVM , in `shallow` and `deep` modes, as follows:

```
export ANALYZER_MODE=shallow # OR export ANALYZER_MODE=deep
export PATH="/usr/lib/llvm-12/bin:${PATH}"`
mkdir output-${ANALYZER_MODE}
scan_build() { scan-build --exclude third_party -o output-${ANALYZER_MODE} -analyzer-config mode=${ANALYZER_MODE} $* }
scan_build cmake -B aom_build -GNinja -DCMAKE_BUILD_TYPE=Debug
scan_build --status-bugs cmake --build aom_build
```