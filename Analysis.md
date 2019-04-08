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
$ secure-c -dump-stats -default-nullable <filename> -- \
-Wno-nullability-completeness -ferror-limit=0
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

## `securify`

Next, we can run `securify` over the code to insert some annotations, then run `secure-c` again. `securify` inserts almost 300 annotations:

```bash
$ securify -i <filename> -- -Wno-nullability-completeness \
  -include $basedir/clang/tools/securify/known_symbols.h \
  -I $basedir/clang/tools/secure-c
```

| File         | `_Nonnull`s Inserted | `_Nullable`s Inserted |
| ------------ | -------------------- | --------------------- |
| blocksort.c | 24 | 5 |
| huffman.c | 8 | 0 |
| crctable.c | 0 | 0 |
| randtable.c | 0 | 0 |
| compress.c | 11 | 5 |
| decompress.c | 2 | 4 |
| bzlib.c | 14 | 81 |
| bzlib.h | 2 | 54 |
| bzlib_private.h | 13 | 0 |
| bzip2.c | 20 | 52 |
| **Total** | 94 | 201 |

Re-running `secure-c` again as before, we see these new statistics:

| File | Subscripts | Derefs | Calls | Members | Casts | Total Uses |
| ---- | ---------- | ------ | ----- | ------- | ----- | ---------- |
| blocksort.c | 237 | 4      | 0     | 14      | 31    | 286        |
| huffman.c | 19    | 0      | 0     | 0       | 0     | 19         |
| crctable.c | 0    | 0      | 0     | 0       | 0     | 0          |
| randtable.c | 0   | 0      | 0     | 0       | 0     | 0          |
| compress.c | 265  | 2      | 0     | 342     | 94    | 703        |
| decompress.c | 43 | 41     | 3     | 1240    | 1     | 1328       |
| bzlib.c | 46      | 73     | 17    | 862     | 24    | 1022       |
| bzip2.c | 23      | 17     | 0     | 70      | 10    | 120        |
| **Total** | 633   | 137    | 20    | 2528    | 160   | 3478       |

| File         | Errors Reported | Safe by Analysis | Safe by Annotation | Redundant Checks |
| ------------ | --------------- | ---------------- | ------------------ | ---------------- |
| blocksort.c  | 15 <span style="color:green">(-94%)</span> | 0                | 271                | 0                |
| huffman.c    | 0               | 0                | 19                 | 0                |
| crctable.c   | 0               | 0                | 0                  | 0                |
| randtable.c  | 0               | 0                | 0                  | 0                |
| compress.c   | 165 <span style="color:green">(-67%)</span> | 2                | 536                | 0                |
| decompress.c | 380 <span style="color:green">(-71%)</span> | 0                | 948                | 0                |
| bzlib.c      | 154 <span style="color:green">(-76%)</span> | 366              | 502                | 29               |
| bzip2.c      | 19 <span style="color:green">(-63%)</span> | 64               | 37                 | 6                |
| **Total**    | 733 <span style="color:green">(-74%)</span> | 432              | 2313               | 35               |

[[/images/bzip2-securify-analysis.png|Pointer Use Analysis (after securify)]]

As the table above shows, running `securify` over the code results in a **74%** reduction in the number of errors reported: originally 2781 down to 733.

## Check Insertion

Finally, we can enable debug mode to see what happens when we allow `secure-c` to insert run-time checks in the code for the remaining errors.

| File | Checks Inserted | Duplicate Checks Detected |
| ---- | --------------- | ---------- |
| blocksort.c | 15 | 0 |
| huffman.c | 0 | 0 |
| crctable.c | 0 | 0 |
| randtable.c | 0 | 0 |
| compress.c | 165 | 0 |
| decompress.c | 338 | 42 |
| bzlib.c | 124 | 0 |
| bzip2.c | 19 | 0 |
| **Total** | <s>703</s>* 234 | <s>42</s>* 511 |

`*` *The statistics tracker is currently not able to detect all identical run-time check insertions, so the number of actual run-time checks in the resulting code, 234, is much lower than the reported number, 703.*

## Manual Modifications

We should be able to do better than `securify` + `secure-c` by manually inspecting the code to add annotations and null-checks where needed. This manual analysis can also be useful to identify areas for improvement in `secure-c` and `securify`.

In `blocksort.c`, `securify` annotated 24 pointers with `_Nonnull` and 5 with `_Nullable`. After manual analysis and adding one initialization, we end up with 29 `_Nonnull` pointers and 0 `_Nullable`. This allows us to reduce the number of run-time checks in this file from 15 down to 7. These remaining checks are all related to structure fields which are only handled very conservatively now. Improvements for this are underway and may be able to reduce this number down to zero.



**TO BE CONTINUED**
