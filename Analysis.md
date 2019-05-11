* [bzip2 Case Study](#bzip2-case-study)
* [SQLite3 Case Study](#sqlite3-case-study)
* [PostgreSQL Case Study](#postgresql11-case-study)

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

| File         | Errors Reported | Safe by Analysis | Safe by Auto-Annotation | Redundant Checks |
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
| compress.c | <s>165</s>* 18 | <s>0</s>* 147 |
| decompress.c | <s>338</s>* 61 | <s>42</s>* 319 |
| bzlib.c | <s>124</s>* 106 | <s>0</s>* 18 |
| bzip2.c | 19 | 0 |
| bzlib_private.h | 15 | 0 |
| **Total** | <s>703</s>* 234 | <s>42</s>* 484 |

`*` *The statistics tracker is currently not able to detect all identical run-time check insertions, so the number of actual run-time checks in the resulting code, 234, is much lower than the reported number, 703. Now the problem get solved and the numbers are accurate, please ignore the statement*

## Manual Modifications

We should be able to do better than `securify` + `secure-c` by manually inspecting the code to add annotations and null-checks where needed. This manual analysis can also be useful to identify areas for improvement in `secure-c` and `securify`.

During the manual analysis, we can identify some pointers that were marked nullable by `securify` can actually be marked non-null. This will potentially remove later checks on that pointer. The biggest gains typically come from creating temporary non-null pointers, and initializing them with a checked nullable pointer, then replacing future uses of the nullable pointer with the new non-null pointer. This allows us to replace a check at each use with a single check at the initialization of the temporary pointer. A simple example is shown below, re-writing `foo` to `improvedFoo`.

```c
void readIt(int * _Nonnull a);
int doSomething(int * _Nonnull x);

int foo(SomeStruct * _Nonnull a) {
  readIt(a->b);        // check required
  ...
  doSomething(a->b);   // check required
  ...
  return *(a->b) * x;  // check required
}

int improvedFoo(SomeStruct * _Nonnull a) {
  int * _Nonnull b = a->b; // check required

  readIt(b);
  ...
  doSomething(b);
  ...
  return *b * x;
}
```

This optimization could eventually be automated by `securify`. In some places, a pointer was inferred to be nullable only because it was not initialized when it was defined. By moving the definition and adding an initializer, it can be marked non-null, avoiding later checks.

Most of the remaining checks in the code are due to weaknesses in `secure-c`'s handling of structure fields, which are handled very conservatively now. We have several enhancements planned to improve this.

There is also an opportunity to remove more checks by analyzing across call-sites. In the `bzip` code, there is a library which is conservative in checking its parameters, and there is the main code for the `bzip2` tool, which uses the library. Since in this case, we know that this `bzip2` code is the only user of the library, we can check all uses of the library's functions and change some `_Nullable` parameter annotations to `_Nonnull` based on the call-sites. This, in turn, allows us to remove some null checks on those nullable parameters which are now known to be non-null. Doing this inter-procedural analysis allowed us to declare 45 additional pointers as non-null and remove 49 null checks.

The chart below shows a comparison of the number of checks in the automated version versus the manual versions (table values are *Existing checks* + *Inserted checks*):

| File | *Errors Originally Reported* | Automated | Manual Improvements (Local) | Manual Improvements (Inter-procedural) |
| ---- | -------------- | --------- | ------ | ------------------------- |
| blocksort.c | 255 | 0 + 15 | 0 + 7 | 0 + 7 |
| huffman.c | 19 | 0 + 0 | 0 + 0 | 0 + 0 |
| crctable.c | 0 | 0 + 0 | 0 + 0 | 0 + 0 |
| randtable.c | 0 | 0 + 0 | 0 + 0 | 0 + 0 |
| compress.c | 507 | 0 + 18 | 0 + 7 | 0 + 7 |
| decompress.c | 1327 | 3 + 61 | 3 + 12 | 3 + 12 |
| bzlib.c | 642 | 42 + 106 | 42 + 20 | 18 + 20 |
| bzip2.c | 51 | 15 + 19 | 15 + 11 | 15 + 11 |
| bzlib_private.h | 0 | 0 + 15 | 0 + 0 | 0 + 0 |
| **Total** | 2781 | 60 + 234 | 60 + 82 <span style="color:green">(-52%)</span> | 36 + 57 <span style="color:green">(-68%)</span> |

## Effect on Performance

To test the performance effects of the these checks, we use the various versions of bzip2 to zip a tarball of clang, which is 2.9GB unzipped, and 430MB zipped.

| Instance | Time (seconds) | Difference (vs. unmodified) |
| -------- | --- | ----- |
| Unmodified | 295.97s | - |
| Secure-C Checks | 302.41s | <span style="color:red">+2.18%</span> |
| Securify + Secure-C Checks | 295.49s | <span style="color:green">-0.16%</span> |
| Manual | 290.62s | <span style="color:green">-1.81%</span> |
| Manual (with inter-procedural) | 290.85s | <span style="color:green">-1.73%</span> |

*These tests were run on a machine with a 16-core Intel Westmere chip at 1.86GHz with 32GB RAM. Times were calculated using the average of 5 runs. When running, bzip2 is usually occupying 100% of one core.*

# SQLite3 Case Study

## `secure-c` Errors

First, we can run `secure-c` over the unmodified `sqlite3` code.

```
$ secure-cc "-secure-c-flags= -dump-stats  -default-nullable" -Wno-nullability-completeness -ferror-limit=0 -g -O2 -DSQLITE_OS_UNIX=1 -I. -I/home/albert/src/sql/sqlite3/sqlite/src -I/home/albert/src/sql/sqlite3/sqlite/ext/rtree -I/home/albert/src/sql/sqlite3/sqlite/ext/icu -I/home/albert/src/sql/sqlite3/sqlite/ext/fts3 -I/home/albert/src/sql/sqlite3/sqlite/ext/async -I/home/albert/src/sql/sqlite3/sqlite/ext/session -I/home/albert/src/sql/sqlite3/sqlite/ext/userauth -D_HAVE_SQLITE_CONFIG_H -DBUILD_sqlite -DNDEBUG -I/root/anaconda3/include -DSQLITE_THREADSAFE=1 -DSQLITE_HAVE_ZLIB=1 -DSQLITE_TEMP_STORE=1 -c sqlite3.c  -fPIC -DPIC -o .libs/sqlite3.o
```

| File | Subscripts | Derefs | Calls | Members | Casts | Total Uses |
| ---- | ---------- | ------ | ----- | ------- | ----- | ---------- |
| sqlite3.c | 3504| 1017      | 180     | 18470      | 1     | 23172        |

| File         | Errors Reported | Safe by Analysis | Safe by Annotation | Redundant Checks |
| ------------ | --------------- | ---------------- | ------------------ | ---------------- |
| sqlite3.c  | 22880| 2587                | 28                  | 5                |

## `securify` Errors
could not proceed until issue 143,144 resolved

## Check Insertion

Finally, we can enable debug mode to see what happens when we allow `secure-c` to insert run-time checks in the code for the remaining errors.

| File | Checks Inserted | Duplicate Checks Detected |
| ---- | --------------- | ---------- |
| sqlite3.c | 19642 | 884 |


`*` *The statistics tracker numbers are accurate now*

# PostgreSQL11 Case Study

## `secure-c` Errors

First, we can run `secure-c` over the unmodified `postgresql11` code.


secure-cc -secure-c-flags=" -dump-stats  -default-nullable"  -Wno-nullability-completeness -ferror-limit=0  -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -Wno-unused-command-line-argument -O2 -DFRONTEND -I../../src/include  -secure-c-flags=" -dump-stats  -default-nullable"  -Wno-nullability-completeness -ferror-limit=0 -D_GNU_SOURCE  -DVAL_CONFIGURE="\"'CC=clang'\"" -DVAL_CC="\"secure-cc\"" -DVAL_CPPFLAGS="\"-secure-c-flags=" -dump-stats -default-nullable" -Wno-nullability-completeness -ferror-limit=0 -D_GNU_SOURCE\"" -DVAL_CFLAGS="\"-secure-c-flags=" -dump-stats  -default-nullable"  -Wno-nullability-completeness -ferror-limit=0  -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -Wno-unused-command-line-argument -O2\"" -DVAL_CFLAGS_SL="\"-fPIC\"" -DVAL_LDFLAGS="\"-Wl,--as-needed -Wl,-rpath,'/usr/local/pgsql/lib',--enable-new-dtags\"" -DVAL_LDFLAGS_EX="\"\"" -DVAL_LDFLAGS_SL="\"\"" -DVAL_LIBS="\"-lpgcommon -lpgport -lpthread -lz -lreadline -lrt -lcrypt -ldl -lm \""  -c -o base64.o base64.c

and 


secure-cc -secure-c-flags=" -dump-stats  -default-nullable"  -Wno-nullability-completeness -ferror-limit=0  -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -Wno-unused-command-line-argument -O2 -DFRONTEND -I../../src/include  -secure-c-flags=" -dump-stats  -default-nullable"  -Wno-nullability-completeness -ferror-limit=0 -D_GNU_SOURCE  -DVAL_CONFIGURE="\"'CC=clang'\"" -DVAL_CC="\"secure-cc\"" -DVAL_CPPFLAGS="\"-secure-c-flags=" -dump-stats -default-nullable" -Wno-nullability-completeness -ferror-limit=0 -D_GNU_SOURCE\"" -DVAL_CFLAGS="\"-secure-c-flags=" -dump-stats  -default-nullable"  -Wno-nullability-completeness -ferror-limit=0  -Wall -Wmissing-prototypes -Wpointer-arith -Wdeclaration-after-statement -Wendif-labels -Wmissing-format-attribute -Wformat-security -fno-strict-aliasing -fwrapv -Wno-unused-command-line-argument -O2\"" -DVAL_CFLAGS_SL="\"-fPIC\"" -DVAL_LDFLAGS="\"-Wl,--as-needed -Wl,-rpath,'/usr/local/pgsql/lib',--enable-new-dtags\"" -DVAL_LDFLAGS_EX="\"\"" -DVAL_LDFLAGS_SL="\"\"" -DVAL_LIBS="\"-lpgcommon -lpgport -lpthread -lz -lreadline -lrt -lcrypt -ldl -lm \""  -c -o config_info.o config_info.c

| File | Subscripts | Derefs | Calls | Members | Casts | Total Uses |
| ---- | ---------- | ------ | ----- | ------- | ----- | ---------- |
| base64.c | 0| 13      | 0     | 0| 0     | 13|
| config_info.c | 38| 3      | 0     | 0       | 0     | 41         |
| **Total** | 38| 16| 0| 0| 0     | 54|

| File         | Errors Reported | Safe by Analysis | Safe by Annotation | Redundant Checks |
| ------------ | --------------- | ---------------- | ------------------ | ---------------- |
| base64.c  | 0| 0                | 13                  | 0                |
| config_info.c    | 113              |     0            | 0                  | 0                |
| **Total**    | 113| 0| 13                | 0|

## `securify` Errors
could not proceed until issue 143,144 resolved

## Check Insertion

Finally, we can enable debug mode to see what happens when we allow `secure-c` to insert run-time checks in the code for the remaining errors.

| File | Checks Inserted | Duplicate Checks Detected |
| ---- | --------------- | ---------- |
| base64.c | 0 | 0 |
| config_info.c | 0 | 0 |
| **Total** |  0 | 0 |

`*` *The statistics tracker numbers are accurate now*