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

The tool counts all pointer accesses in the program and how they are determined to be safe (due to annotations, or analysis), or made safe (via run-time checks inserted). `Casts` indicates the number of casts from a nullable pointer to a non-null pointer. `Duplicates` indicates the number of pointer uses that are actually duplicates of each other (due to macro expansion). `Redundant checks` indicates the number of unnecessary null-checks found in the code. The `-check-redundant` flag can be used to print warnings with location information for each of these redundant checks.

# `bzip2` Case Study

`bzip2` is a good case study because it is a real application with many pointer uses, but it is also relatively small, thus making manual analysis and modification possible in a reasonable amount of time.

## `secure-c` Errors

First, we can run `secure-c` over the unmodified `bzip2` code.

```
$ secure-c -dump-stats -default-nullable <filename> -- -Wno-nullability-completeness -ferror-limit=0
```

| File | Subscripts | Derefs | Calls | Members | Casts | Total Uses |
| ---- | ---------- | ------ | ----- | ------- | ----- | ---------- |
| blocksort.c | 237 | 4      | 0     | 14      | 0     | 255        |
| huffman.c | 19    | 0      | 0     | 0       | 0     | 19         |
| crctable.c | 0    | 0      | 0     | 0       | 0     | 0          |
| randtable.c | 0   | 0      | 0     | 0       | 0     | 0          |
| compress.c | 265  | 2      | 0     | 342     | 0     | 609        |
| decompress.c | 43 | 41     | 3     | 1240    | 0     | 1327       |
| bzlib.c | 46      | 73     | 17    | 862     | 0     | 998        |
| bzip2.c | 23      | 17     | 0     | 70      | 0     | 110        |
| **Total** | 633   | 137    | 20    | 2528    | 0     | 3298       |

| File         | Errors Reported | Safe by Analysis | Safe by Annotation | Redundant Checks |
| ------------ | --------------- | ---------------- | ------------------ | ---------------- |
| blocksort.c  | 255             | 0                | 0                  | 0                |
| huffman.c    | 19              | 0                | 0                  | 0                |
| crctable.c   | 0               | 0                | 0                  | 0                |
| randtable.c  | 0               | 0                | 0                  | 0                |
| compress.c   | 507             | 102              | 0                  | 0                |
| decompress.c | 1327            | 0                | 0                  | 0                |
| bzlib.c      | 642             | 356              | 0                  | 29               |
| bzip2.c      | 51              | 59               | 0                  | 6                |
| **Total**    | 2781            | 517              | 0                  | 35               |


[[/images/bzip2-uses.png|Pointer Uses]]

[[/images/bzip2-analysis.png|Pointer Use Analysis]]
