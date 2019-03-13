# Secure-C

This project covers the design and implementation of the secure-c language extensions, designed to provide additional safety guarantees to C code by enhancing the language with annotations and then providing tools to check and act on those annotations.

## Tools

There are currently two tools created to implement the secure-c functionality. `secure-c` is the tool that performs static analysis on secure-c code and detects incorrect usage, reports errors and warnings, and potentially performs source-to-source translation to generate C code with additional checks.

`securify` is a tool to help with the transition from existing C code to secure-c. It can analyze C code to identify assumptions currently made in the code, and then insert secure-c annotations into the code based on this analysis.

Both of these tools are implemented as Clang tools, using the Clang infrastructure and AST to provide these features.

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

## Project Management
### Issues
This project will utilize the [issues system](../../issues) to design and implement all features. Please keep all discussions documented in the appropriate issue to maximize discussion and retain all information.

### Assignments
The current task assignments are also tracked [here](assignments), as well as in the issues.

### Merge Requests
To maintain a high level of quality, this project will require merge requests to have at least one code review before being merged to the master branch.

### Coding Requirements
Code committed to the master branch must be:
* Free from errors and warnings during the build process
* Formatted with `clang-format` to avoid any style issues