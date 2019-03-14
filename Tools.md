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

### Installation

Since the tools for Secure-C are implemented as Clang tools, this repository contains a clone of the entire LLVM and Clang repositories. To build, the following steps are recommended:

```bash
$ git clone git@rnd-github-us.huawei.com:se-tools/secure-c.git
$ cd secure-c
$ mkdir build
$ cd build
$ cmake -DLLVM_ENABLE_PROJECTS=clang -G "Unix Makefiles" ../llvm
$ make secure-c securify
```