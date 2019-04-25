Use this page to document useful information to help developers.

# Debugging
To view the AST of a C file from the command line:
```
clang -Xclang -ast-dump -fsyntax-only <file>
```

To dump the AST from code (or in gdb), all nodes support the `dump` method:

```cpp
X->dump()
```

Or the pretty print method:

```cpp
X->printPretty(llvm::outs(), nullptr, Context.getPrintingPolicy())
```

# Coding with VSC

## Remove file executable permission at "git add" time in WSL environment.

Create a file named `ga` and put it into `~\bin` and add `~\bin` into `%PATH` 
```bash
#!/bin/bash
for var in "$@"
do
    #chmod -x $var
    find $var -type f -exec chmod -x {} \;
    git add $var
done
```
Later, you can replace `git add` with `ga` and correct the file permission when you check in code.

