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

Since the tools for Secure-C are implemented as Clang tools, this repository contains a clone of the entire LLVM and Clang repositories. `cmake` and `python` are required for building.  `bats` is required for testing.

## On Linux
```console
git clone http://rnd-github-us.huawei.com/se-tools/secure-c.git
cd secure-c
mkdir build
cd build
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Unix Makefiles" ../llvm
make secure-c securify
```

During development of checkers, we also need to build clang. Incremental builds of clang can take a significant amount of time. To help with this, change the above cmake command to use shared libraries and only target x86:

```
cmake -DLLVM_ENABLE_PROJECTS=clang -G "Unix Makefiles" -DBUILD_SHARED_LIBS=ON -DLLVM_TARGETS_TO_BUILD=X86 ../llvm
make -j8 clang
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

Secure-C Compiler:

  -check-redundant           - Report redundant null checks.
  -default-nullable          - Allow unannotated pointers and default to nullable.
  -dump-stats                - Collect statistics about the analysis.
  -extra-arg=<string>        - Additional argument to append to the compiler command line
  -extra-arg-before=<string> - Additional argument to prepend to the compiler command line
  -i                         - Inplace edit <file>s, if specified.
  -mode=<value>              - set the mode:
    =debug                     - Insert run-time checks instead of reporting illegal access or unsafe promotion errors
    =trust                     - Trust forced promotions (default)
    =strict                    - Disallow forced promotions
  -secure-buffer             - Check for proper use of secure buffers.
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
  -i                         - Inplace edit <file>s, if specified.
  -params-only               - Only annotate function parameters.
```

For example, to annotate `myfile.c`, adding `../include` to the compilers include path:
```bash
$ securify -overwrite myfile.c -- -I../include
```
When this command is run, the tool will insert nullability annotations directly into `myfile.c`.

## secure-cc

`secure-cc` is a drop-in replacement for a compiler, inserting a call to secure-c to check the code before calling the standard compiler. This tool can directly replace the compiler in your existing build process (e.g. by adding `CC=secure-cc` to your Makefile).

```
USAGE: secure-cc [options] [compiler options] <source0> [... <sourceN>]

OPTIONS:

  -secure-c-flags="<FLAGS>"    - Flags to be passed through to secure-c
  -cc=<COMPILER>               - Compiler to be used (default is clang)

REQUIREMENTS

secure-cc relies on the environment variable SECURE_C to be set to the path to the Secure-C repository.
```

## securify-cc

`securify-cc` is a drop-in replacement for a compiler, inserting a call to `securify` to insert annotations, followed by a call to `secure-c` in debug mode to insert run-time checks, and then calling the standard compiler. This tool can directly replace the compiler in your existing build process (e.g. by adding `CC=secure-cc` to your Makefile).

```
USAGE: securify-cc [options] [compiler options] <source0> [... <sourceN>]

OPTIONS:

  -secure-c-flags="<FLAGS>"    - Flags to be passed through to secure-c
  -securify-c-flags="<FLAGS>"  - Flags to be passed through to securify
  -cc=<COMPILER>               - Compiler to be used (default is clang)

REQUIREMENTS

securify-cc relies on the environment variable SECURE_C to be set to the path to the Secure-C repository.
```

## Integrating with Build Systems

For legacy code, it may be useful to integrate the `secure-c` (and optionally `securify`) process into the existing build system. The [`secure-cc`](#secure-cc) and [`securify-cc`](#securify-cc) tools have been created to solve this problem, acting as drop-in replacements for your compiler. See their documentation above.

These tools can be called in place of the compiler, for example using the `CC` makefile variable (`CC=securify-cc`). Both of these tools require the `SECURE_C` environment variable to be set to the path to the top-level of the Secure-C repo.

## Integrating with IDEs

When writing new code in Secure-C, it is useful to integrate `secure-c` into the IDE. Since `secure-c` utilized Clang's diagnostics system to report errors, it is handled perfectly with the existing IDE support. This means `secure-c` errors will be underlined in the source editor window with red squigly lines, just like other compiler errors.

[[/images/vscode_integration.png|VSCode Integration]]

This integration is enabled via [tasks](https://code.visualstudio.com/docs/editor/tasks). `secure-cc` can take the place of the compiler in a standard build task to automatically check the Secure-C features, then compile the code. To do this, add the following task to your project (`tasks.json`):

```
{
  // See https://go.microsoft.com/fwlink/?LinkId=733558
  // for the documentation about the tasks.json format
  "version": "2.0.0",
  "tasks": [
    {
      "type": "shell",
      "label": "build",
      "command": "secure-cc",
      "args": [
        "-c",
        "${file}"
      ],
      "problemMatcher": {
				"base": "$gcc",
				"fileLocation": "absolute"
      },
      "group": {
        "kind": "build",
        "isDefault": true
      }
    }
  ]
}
```

That task is setup to be the default build task, so it will be triggered with "Run Build Task" (Ctrl-Shift-B by default) or can be set to run automatically on every save.
