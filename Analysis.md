It is interesting to collect some statistics about how well `securify` and `secure-c` work for real programs. The `-dump-stats` flag has been added to `secure-c` to print some statistics collected during analysis. The output from secure-c when this flag is enabled looks like the example below:

```
----------------------------------------
 Secure-C Statistics:
   Potentially dangerous pointer uses:
     Subscripts:      265
     Dereferences:    2
     Function calls:  0
     Member accesses: 342
     Casts:           105
   Total pointer uses: 714
   Analysis:
     Safe by annotation: 547
     Safe by analysis:   2
     Duplicates:         0
     Checks inserted:    165
   Redundant checks: 0
 ----------------------------------------
```

The tool counts all pointer accesses in the program and how they are determined to be safe (due to annotations, or analysis), or made safe (via run-time checks inserted). `Duplicates` indicates the number of pointer uses that are actually duplicates of each other (due to macro expansion). `Redundant checks` indicates the number of unnecessary null-checks found in the code. The `-check-redundant` will print warnings with location information for these redundant checks.

# `bzip2` Case Study

`bzip2` is a good case study because it is a real application with many pointer uses, but it is also relatively small, thus making manual analysis and modification possible in a reasonable amount of time.

## `secure-c` Errors

First, we can run `secure-c` over the unmodified `bzip2` code.

