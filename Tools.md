There are currently two tools created to implement the secure-c functionality. Both of these tools are implemented as Clang tools, using the Clang infrastructure and AST to provide these features.

# secure-c
`secure-c` is the tool that performs static analysis on secure-c code and detects incorrect usage, reports errors and warnings, and potentially performs source-to-source translation to generate C code with additional checks.

# securify
`securify` is a tool to help with the transition from existing C code to secure-c. It can analyze C code to identify assumptions currently made in the code, and then insert secure-c annotations into the code based on this analysis.

For nullability, the following rules are used to determine if the developer assumes the pointer is non-null or nullable:
* If there is an if test checking a pointer for null, that pointer is assumed nullable
* If there is an assert that the pointer is non-null, that pointer is assumed non-null
* If the pointer is accessed outside of any null-check, that pointer is assumed non-null
* If the pointer is passed to any function parameter which requires a non-null without any null-check, that pointer is assumed non-null
* If the pointer is assigned to a non-null pointer without any null-check, that pointer is assumed non-null
* If the pointer is initialized with or assigned `NULL`, that pointer is assumed nullable
* If the pointer is uninitialized, that pointer is assumed nullable

# Installation

Since the tools for Secure-C are implemented as Clang tools, this repository contains a clone of the entire LLVM and Clang repositories. `cmake` and `python` are required for building.

## On Linux
```console
git clone http://rnd-github-us.huawei.com/se-tools/secure-c.git
cd secure-c
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Unix Makefiles" ../llvm
make secure-c securify
```

## On Windows (with MSVC)

* Download [Visual Studio community edition](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)
* Install, and make sure that the component, "Visual C++", is selected during the installation

```console
git clone http://rnd-github-us.huawei.com/se-tools/secure-c.git
cd secure-c
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Visual Studio 15 2017" ../llvm  (it takes several minutes to finish)
```
Now use Visual Studio to open "build/LLVM.sln". Right click on project `secure-c` or `securify` under `Clang Executables`, and then click `build`. This will build all dependent Clang/LLVM projects and finally `secure-c` or `securify`.

# Running Unit Tests

Both `secure-c` and `securify` have unit tests to validate their functionality. To run the unit tests:
```bash
# secure-c unit tests
cd $REPO_BASE/clang/tools/secure-c/tests
./test.sh

# securify unit tests
cd $REPO_BASE/clang/tools/securify/tests
./test.sh
```
The `test.sh` script will find all tests in the directory and run them. A successful run of the test suite should have 0 failures.

# Usage
Both `securify` and `secure-c` are standalone tools based on [LibTooling](https://clang.llvm.org/docs/LibTooling.html). These types of tools use a standard format for specifying command line arguments:

```bash
$ tool [tool-args] <source-file>... -- [compiler-flags]
```

## secure-c
```
USAGE: secure-c [options] <source0> [... <sourceN>] -- [compiler-flags]

OPTIONS:

Generic Options:

  -help                      - Display available options (-help-hidden for more)
  -help-list                 - Display list of available options (-help-list-hidden for more)
  -version                   - Display the version of this program
```
For example, to analyze `myfile.c`, adding `../include` to the compilers include path:
```bash
$ secure-c myfile.c -- -I../include
```
When this command is run, the tool will report any errors detected in `myfile.c`.

## securify

```
USAGE: securify [options] <source0> [... <sourceN>] -- [compiler-options]

OPTIONS:

Generic Options:

  -help                      - Display available options (-help-hidden for more)
  -help-list                 - Display list of available options (-help-list-hidden for more)
  -version                   - Display the version of this program

Secure-C Annotation Insertion Tool:

  -default-nonnull           - When nullability cannot be determined, default to non-null.
  -default-nullable          - When nullability cannot be determined, default to nullable (default).
  -overwrite                 - Overwrite the source file with the changes.
  -params-only               - Only annotate function parameters.
```

For example, to annotate `myfile.c`, adding `../include` to the compilers include path:
```bash
$ securify -overwrite myfile.c -- -I../include
```
When this command is run, the tool will insert nullability annotations directly into `myfile.c`.