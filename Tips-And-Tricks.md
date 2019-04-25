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