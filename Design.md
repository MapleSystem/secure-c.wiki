- [Introduction](#introduction)
- [Type Annotations](#type-annotations)
  - [Syntax](#syntax)
  - [Example](#example)
  - [Details](#details)
- [Temporal Annotations](#temporal-annotations)
  - [Syntax](#syntax-1)
  - [Example](#example-1)
  - [Details](#details-1)
- [Transient Annotation](#transient-annotation)
  - [Syntax](#syntax-2)
  - [Example](#example-2)
  - [Details](#details-2)
- [Secure-C Checks](#secure-c-checks)
  - [Nullability](#nullability)
    - [Motivation](#motivation)
    - [Annotations](#annotations)
      - [Syntax](#syntax-3)
      - [Semantics and Guarantees](#semantics-and-guarantees)
      - [Type Annotation](#type-annotation)
        - [Function Declaration](#function-declaration)
        - [Variable Declaration](#variable-declaration)
        - [Structure Field Declaration](#structure-field-declaration)
        - [Typedef Declaration](#typedef-declaration)
      - [Temporal Annotation](#temporal-annotation)
      - [Non-Null Promotion](#non-null-promotion)
        - [Statically Checked Non-Null Promotion](#statically-checked-non-null-promotion)
        - [Forced Non-Null Promotion](#forced-non-null-promotion)
      - [Checking and Bug Detection](#checking-and-bug-detection)
        - [Checking](#checking)
        - [Null-Dereference Bug Detection](#null-dereference-bug-detection)
        - [How to Fix Violations](#how-to-fix-violations)
  - [Value Ranges](#value-ranges)
    - [Motivation](#motivation-1)
    - [Annotation](#annotation)
      - [Syntax](#syntax-4)
      - [Semantics and Guarantees](#semantics-and-guarantees-1)
      - [Type Annotation](#type-annotation-1)
        - [Function Declaration](#function-declaration-1)
        - [Variable Declaration](#variable-declaration-1)
        - [Structure Field Declaration](#structure-field-declaration-1)
        - [Typedef Declaration](#typedef-declaration-1)
      - [Temporal Annotation](#temporal-annotation-1)
      - [Forced Ranging](#forced-ranging)
      - [Checking](#checking-1)
        - [How to Fix Violations](#how-to-fix-violations-1)
  - [Secure-Buffers](#secure-buffers)
    - [Motivation](#motivation-2)
    - [Annotation](#annotation-1)
      - [Syntax](#syntax-5)
      - [Semantics and Guarantees](#semantics-and-guarantees-2)
      - [Type Annotation](#type-annotation-2)
        - [Function Declaration](#function-declaration-2)
        - [Variable Declaration](#variable-declaration-2)
        - [Structure Field Declaration](#structure-field-declaration-2)
        - [Typedef Declaration](#typedef-declaration-2)
      - [Temporal Annotation](#temporal-annotation-2)
      - [Forced Buffer Length](#forced-buffer-length)
      - [Interaction with Nullability](#interaction-with-nullability)
      - [Checking and Bug Detection](#checking-and-bug-detection-1)
        - [Checking](#checking-2)
        - [Buffer Access Bug Detection](#buffer-access-bug-detection)
        - [How to Fix Violations](#how-to-fix-violations-2)
- [Slides](#slides)

# Introduction

Secure-C is an extension to the C language to enhance safety guarantees and detect and prevent common vulnerabilities. All of Secure-C's features are implemented via attributes in the code, so Secure-C code is fully backwards compatible with C (a standard C compiler will just ignore the unrecognized attributes). Secure-C's tool, `secure-c`, understands these attributes as annotations in the program and performs additional checks on the code based on them.

# Type Annotations

## Syntax

```
<type-annotation>      ::= <c-type> __attribute__((<annotation-list>))
<annotation-list>      ::= <annotation> | <annotation>, <annotation-list>
<annotation>           ::= <nullability> | <value-range> | <secure-buffer>
<nullability>          ::= "non_null" | "nullable"
<value-range>          ::= "value_range" "(" <min> "," <max> ")"
<secure-buffer>        ::= "secure_buffer" "(" <length> ")"
<min>                  ::= <const-int-expr>
<max>                  ::= <const-int-expr>
<length>               ::= <const-int-expr>
```

## Example

```c
int __attribute__((value_range(0, 9))) idx = 0;
```

## Details

An annotation on a type, as shown above, indicates a constraint on a variable that must hold true throughout its lifetime. This can be thought of as creating a more restrictive type, and then using the type system to enforce it. Because this constraint is not limited to any specific program point, any expressions used in type annotations must be constant expressions. For structures, constant fields within the same structure can be used in the expressions. For function parameters and return values, constant parameters of the same function can be used in the expressions.

# Temporal Annotations

## Syntax

```
<temporal-annotation>  ::= <func-decl> "__attribute__((" <sc-annotation-list> "))"
<sc-annotation-list>   ::= <secure-c-annotation> | <secure-c-annotation>, <sc-annotation-list>
<secure-c-annotation>  ::= <in-annotation> | <out-annotation>
<in-annotation>        ::= "secure_c_in" "(" <expr> ", " <annotation-list> ")"
<out-annotation>       ::= "secure_c_out" "(" <expr> ", " <annotation-list> ")"
<annotation-list>      ::= <annotation> | <annotation> ", " <annotation-list>
<annotation>           ::= <nullability> | <value-range> | <secure-buffer>
<nullability>          ::= "non_null" | "nullable"
<value-range>          ::= "value_range" "(" <min> "," <max> ")"
<secure-buffer>        ::= "secure_buffer" "(" <length> ")"
<min>                  ::= <int-expr>
<max>                  ::= <int-expr>
<length>               ::= <int-expr>
```

## Example

```c
int get_val(S s)
  __attribute__((
    secure_c_in(s.idx, value_range(0, 15)),
    secure_c_out(get_val, value_range(0, 99))
  )) {
  ...
}
```

## Details

A temporal annotation, as shown above, can be applied to a function declaration and indicates a property that is true of an expression at a specific program point, function entry (`secure_c_in`) or function exit (`secure_c_out`). This kind of annotation serves two purposes.

1. Provide information to help with analysis
2. Define a requirement to be checked

In the case of function entry annotations, the information is used in the analysis of the callee and the requirement is checked in the caller. In the case of function exit annotations, the information is used in the analysis of the caller and the requirement is checked in the callee. Because these requirements are checked at a specific program point, the expressions used in the annotations may be any valid expression, not limited to only compile-time constants as are the type annotations.

The target expression of an annotation, `<expr>`, may include references to the function's parameters and global variables. To refer to the return value from the function, use the function name (as shown in the example above). The annotation can be applied to all elements in an array using the special keyword, `_all_`, for the index (ex. `arr[_all_]`).

# Transient Annotation

## Syntax

```
<transient-annotation>      ::= <var-decl> "__attribute__((transient))"
```

## Example

```c
List *l __attribute__((transient));
```

## Details

During initialization of a structure, a field with an annotated type may temporarily violate its requirements.
```c
struct foo {
  int * __attribute__((non_null)) buf;
  unsigned length;
}

// Incorrect version
struct foo *createFoo(unsigned length) {
  struct foo *f;
  f = (struct foo *)malloc(sizeof(struct foo)); // error: field 'buf' must be non-null
  if (f == NULL) {
    return NULL;
  }
  f->buf = (int *)malloc(sizeof(int) * length);
  if (f->buf == NULL) {
    return NULL;
  }
  return f;
}
```

To resolve this issue, Secure-C defines an additional attribute, `transient`, which indicates that the annotated variable is in the process of being initialized and the type annotations may be relaxed. When this variable "escapes", the type annotations are verified. "Escaping" in this case includes assignment to another variable, passing to a function call, or returning from the function.

```c
// Fixed version
struct foo *createFoo(unsigned length) {
  struct foo *f __attribute__((transient));
  f = (struct foo *)malloc(sizeof(struct foo));
  if (f == NULL) {
    return NULL;
  }
  f->buf = (int *)malloc(sizeof(int) * length);
  if (f->buf == NULL) {
    return NULL;
  }
  return f;  // f->buf != NULL, so no error!
}
```

# Secure-C Checks
## Nullability

### Motivation

The core concept of the nullability feature is to enable the checker tool to guarantee that in checked code, a null pointer is never dereferenced. The idea is leveraging the assumption that the developer already knows whether or not `NULL` is an expected / valid value for any given pointer (especially for function parameters). This feature is simply providing a way for the developer to pass that information to the tools and then teaching the tools how to use that information to guarantee safety. This concept can be compared to to the similar "optional" value features of modern programming languages like [Swift](https://developer.apple.com/documentation/swift/optional) or [Kotlin](https://kotlinlang.org/docs/reference/null-safety.html).

### Annotations

The method of passing nullability information from the developer to the tool in Secure-C is through the `non_null` and `nullable` annotations. These annotations can be applied as a [type annotation](#type-annotations) to any pointer type or a [temporal annotation](#temporal-annotations) on any expression with a pointer type. Unannotated pointers (ex. `char *`) can either be disallowed, or set to default to either non-null or nullable. By default, unannotated pointers will be considered nullable.

#### Syntax

These annotations take no parameters:

```c
non_null
nullable
```

#### Semantics and Guarantees

A pointer with a `non_null` annotated type indicates that the pointer may not point to any null value throughout its lifetime. A temporal `non_null` annotation on an expression indicates that the expression must evaluate to a valid pointer at the specified program location. There are three modes to exploit this semantic property (selected with the command line flag `-mode=(debug|trust|strict)`).

| Checking Mode    | Behavior                                                                                      | Guarantee                                                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| debug            | unsafe promotion from nullable to non-null inserts a run-time check                           | This mode ensures all pointer accesses are provably safe at compile-time or detected at run-time                               |
| trust            | forced promotion from nullable to non-null considered trusted (implicit promotion disallowed) | This mode ensures all pointer accesses are provably safe at compile-time, under the assumption that forced promotions are safe |
| strict (default) | forced promotion from nullable to non-null disallowed                                         | This mode ensures all pointer accesses are provably safe at compile-time                                                       |

#### Type Annotation

A nullability type annotation can be applied to any pointer type.

##### Function Declaration

In the following example, the pointer `a` must always have a non-null value; pointer `b` however may have a null value.

```c
int foo(int * __attribute__((non_null)) a, int * __attribute__((nullable)) b) { ... }
```

The following example declares that the return pointer must be non-null.

```c
int * __attribute__((non_null)) bar() {
  ...
  return p;
}
```

##### Variable Declaration

Local and global pointer variables may be declared with the nullability type annotations. When annotated as non-null, a pointer variable must be initialized with a non-null value at declaration time:

```c
float * __attribute__((non_null)) x = &another_var;
```

The following declaration is incorrect

```c
float * __attribute__((non_null)) x; // error: x must be initialized
```

##### Structure Field Declaration

If a structure field is known to always be non-null, it can also be declared with a non-null type annotation. See [`transient` annotations](#transient-annotation) for special handling of structure initialization.

##### Typedef Declaration

It is also acceptable to declare a nullability type using `typedef`:

```c
typedef int * __attribute__((non_null)) NonNullIntPtr;
```

#### Temporal Annotation

A temporal nullability annotation can be used to ensure that an expression is non-null upon entry to or exit from a function.

```c
int increment(struct foo * __attribute__((non_null)) s)
  __attribute__((secure_c_in(s->p, non_null))) {
  return s->p->c++;
}
```

#### Non-Null Promotion

##### Statically Checked Non-Null Promotion

Sometimes a variable may be non-null along certain control-flow paths, but not throughout its entire live-range. To express temporal non-null properties, Secure-C supports promotion from a nullable pointer to a non-null pointer.

```c
void increment(aStruct *a, int val) {
  if (a != NULL) {
    aStruct * __attribute__((non_null)) nn_a = (aStruct * __attribute__((non_null))) a; // explicit promotion
    nn_a->field += val;
  }
  return;
}
```

In strict mode, promotion from nullable to non-null is only allowed when the tool can statically determine that the pointer must be non-null at the point of the promotion. For instance, in the previous example, the promotion to non-null is allowed because the tool can deduce that `a` is non-null due to the check, `a != NULL`.

To ease development overhead, implicit non-null promotion is also allowed.

```c
void increment(my_struct *a, int val) {
  if (a != NULL) {
    my_struct * __attribute__((non_null)) nn_a = a;  // implicit promotion
    nn_a->field += val;
  }
  return;
}

void foo(struct X* a) {
   if (a != NULL) {
       a->x = 1;  // implicit promotion
   }
}
```

Non-null promotion can only occur when a nullable pointer can be statically proven to be non-null while:

- being assigned to a non-null pointer
- being passed to a non-null parameter during function invocation
- being returned as a non-null return type
- being dereferenced (`*` operator)
- accessing fields of the pointed to object (`->` operator)
- being explicitly promoted via a cast

##### Forced Non-Null Promotion

Sometimes, the tool may not be able to determine statically that a pointer can safely be promoted to non-null, but the developer may be certain that it is safe. This scenario may cause false-positives in the nullability error checking, or require the developer to insert excessive checking in the code.

To improve this situation, Secure-C supports a forced non-null promotion, in which the developer uses an explicit cast to tell the tool that the promotion is safe.

```c
int foo(int * __attribute__((nullable)) a) {
  ...
  return *(int * __attribute__((non_null)) a);
}
```

In _debug_ mode, this forced promotion will insert a run-time check in the code, to ensure that the pointer is not null. In _trust_ mode, the tool trusts the developer that this is safe and the promotion becomes a no-op. In _strict_ mode, forced promotion is not allowed, requiring users to add their own run-time checks instead.

#### Checking and Bug Detection

##### Checking

A non-null compatible expression is one of:

- An expression whose type is a non-null pointer type
  - A pointer variable with a non-null pointer type
  - An expression explicitly promoted to a non-null pointer type
- The address of an lvalue (i.e. the address-of operator, &)
- A constant array (array to pointer decay)
- An expression annotated with a temporal non-null annotation
- An expression that can be implicitly promoted to a non-null pointer type (see above)
- An expression that has been force-promoted to non-null

The tool's type checker checks the following rules:

- Pointers declared with a non-null type annotation must be initialized with a non-null compatible expression
- Only non-null compatible expressions may be passed to function parameters annotated as non-null
- Only non-null compatible expressions may be returned as return value types annotated as non-null
- Only non-null compatible expressions may be assigned to a pointer annotated as non-null

Violation of any of these rules will result in a compile-time error.

##### Null-Dereference Bug Detection

Based on the nullability types, the tool provides a detector for identifying potential null-pointer dereferences. Specifically, any dereference (e.g., `*p` or `p->x`) of a nullable pointer is considered unsafe and will be reported as an error by the tool's null-pointer-dereference checker.

_deref-nullable.c:_

```c
int foo(int * __attribute__((nullable)) x) {
  return *x;
}
```

_Checker output:_

```
deref_nullable.c:7:10: error:
      illegal access of nullable pointer type 'int * __attribute__((nullable))'
  return *x;
         ^
1 error generated.
```

_field-nullable.c:_

```c
typedef struct {
  int count;
  int val;
} foo;

int get_count(foo * __attribute__((nullable)) f) {
  return f->count;
}
```

_Checker output:_

```
field_nullable.c:12:10: error:
      illegal access of nullable pointer type 'foo * __attribute__((nullable))'
  return f->count;
         ^~~
1 error generated.
```

##### How to Fix Violations

The nullability checker report two types of errors:

- Type checking errors are caused by assigning nullable pointers to non-null pointers
- Null-dereference errors are caused by dereferencing nullable pointers

The typical fix to both types of errors is to revise the nullability qualifier of declared variables and/or by introducing a null-check that would allow the tool to statically verify that the pointer is non-null. Alternatively, a forced promotion can be used if the overhead of inserting a check is unacceptable and the developer is sure that the pointer is non-null.

```c
int foo(int * __attribute__((non_null)) x);

// Original code
int bar(int *a) {
  return foo(a);   // checker reports error as a is Nullable
}

// Fix #1: Revise the parameter's nullability
int bar_fix1(int * __attribute__((non_null)) a) {
  return foo(a);
}

// Fix #2: Insert a check to enable implicit promotion
int bar_fix2(int *a) {
  if (a != NULL) {
    return foo(a); // implicit promotion
  } else {
    return 0;
  }
}

// Fix #3: Insert forced promotion
int bar_fix3(int *a1) {
  int* __attribute__((non_null)) a =
    (int* __attribute__((non_null))) a1; // forced promotion
  return foo(a);
}
```

Note that fix #1 is preferred if callers of this function will always pass non-null values. By annotating the parameter as non-null, it guarantees that the parameter is non-null throughout the entire function scope, ensuring that any accesses will be provably safe. If `NULL` is a valid, expected input, then fix #2 is preferred. Fix #3 is potentially unsafe and disallowed in _strict_ mode, but may sometimes be necessary.

## Value Ranges

### Motivation
In order to ensure safe access to buffers, detect potential arithmetic overflows, and prevent the usage of tainted data, it is useful to keep track of a range of possible values that any particular L-value may contain at any given point. We can use static analysis within a function to compute and propagate these value ranges, but it can become very expensive to compute the ranges across function calls. This feature builds from the assumption that the developer already has in mind what are valid ranges of values for parameters to any function.

### Annotation

The method of passing value range information from the developer to the tool in the Secure-C language is through the `value_range` annotation. This annotation can be applied as a [type annotation](#type-annotations) to any integer type or a [temporal annotation](#temporal-annotations) on any expression with an integer type. Unannotated integers will have a value range equal to the possible values of the type (e.g. [-32,768 to 32,768] for a `short`).

#### Syntax

This annotation takes two parameters:
1. The minimum value (inclusive) allowed for this integer (integer)
2. The maximum value (inclusive) allowed for this integer (integer)

```c
value_range(min, max)
```

#### Semantics and Guarantees

An integer with a `value_range` annotated type indicates that its value must always be within the specified range throughout its lifetime. A temporal `value_range` annotation on an expression indicates that the expression must evaluate to a value within the specified range at that program point. There are three modes to exploit this semantic property.

| Checking Mode    | Behavior                                                                                            | Guarantee                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| debug            | potentially out of range value inserts a runtime check                                              | This mode ensures that all value ranges are provably correct at compile-time or detected at run-time                      |
| trust            | [forced ranging](#forced-ranging) of a value is considered trusted (implicit ranging is disallowed) | This mode ensures all value ranges are provably correct at compile-time, under the assumption that forced ranges are safe |
| strict (default) | forced ranges disallowed                                                                            | This mode ensures that all value ranges are provably correct at compile-time                                              |

#### Type Annotation

A value range type annotation can be applied to any integer type.

##### Function Declaration

In the following example, the `value_range` annotation tells the tool that the parameter `month` is within the range [0, 11]:

```c
const char *printMonth(int __attribute__((value_range(0, 11))) month) {
  const char *months[12] = {"January", ..., "December"};
  printf("%s", months[month]);
}
```

In the next example, the `value_range` annotation tells the tool that the return value is in the range [0, 99]:

```c
int __attribute__((value_range(0, 99))) random100() {
  return rand() % 100;
}
```

##### Variable Declaration

Local and global integer variables may be declared with the value range type annotation. When annotated with a value range, a variable must be initialized with a valid value within the range:

```c
int __attribute__((value_range(-32, 31))) x = 0;
```

The following declaration is incorrect

```c
int __attribute__((value_range(-32, 31))) x; // error: x must be initialized
```

##### Structure Field Declaration

If a structure field is known to always be within some value range, it can also be declared with a value range type annotation. The expressions used to define the range may include constant fields from the same structure:

```c
struct Number {
  const int min;
  const int max;
  int __attribute__((value_range(min, max))) value;
}
```

See [`transient` annotations](#transient-annotation) for special handling of structure initialization.

##### Typedef Declaration

It is also acceptable to declare a value range type using `typedef`:

```c
typedef int __attribute__((value_range(0, 25))) LetterIdx;
```

#### Temporal Annotation

A temporal value range annotation can be used to ensure that an expression is within some range upon entry to or exit from a function.

```c
int increment(struct foo s)
  __attribute__((secure_c_in(s.idx, value_range(0, 9)))) {
  const int key[10] = {3, 15, 7, 23, 11, 8, 88, 9, 72, 64};
  return key[s.idx];
}
```

#### Forced Ranging

Sometimes, the tool may not be able to determine statically that a value is definitely within the range required by an annotation, but the developer may be certain that it is. This scenario may cause false-positives in the value range error checking, or require the developer to insert excessive checking in the code.

To improve this situation, Secure-C supports forced ranging, in which the developer uses an explicit cast to tell the tool that the range is safe.

```c
int __attribute__((value_range(0, 99))) foo(int a, int b) {
  int x;
  ...
  // Tool cannot statically determine range of x
  return (int __attribute__((value_range(0, 99))))x;
}
```

In _debug_ mode, this forced ranging will insert a run-time check in the code to ensure that the value is indeed within the specified range. In _trust_ mode, the tool trusts the developer that this range is correct and the forced ranging becomes a no-op. In _strict_ mode, forced ranging is not allowed, requiring users to add their own run-time checks instead.

#### Checking

For variables and structure fields with value range type annotations, at any assignment, the value range of the right-hand side expression is checked to verify that it can be statically proven to be within the required range. Similar checking is done at call-sites when binding arguments to function parameters with value range type annotations, and for temporal annotations on function entry and exit. This value range checking may result in one of three types of errors:

1. Value is outside of the valid range
2. Value may be outside of the valid range
3. Value range cannot be determined

```c
void printMonth(int __attribute__((value_range(0, 11))) month);
int qux();

void baz() {
  int z = qux();
  ...
  printMonth(10);  // Ok
  printMonth(12);  // error: 12 is not within the required value range
  printMonth(z);   // error: 'z' may not be within the required value range
}
```

##### How to Fix Violations

Value range errors are introduced when static analysis cannot determine if a value is within a required value range. The typical fix to a value range error is to add value range information to the source(s) of the value and/or by introducing a run-time check that the tool can analyze to ensure that the value is in the appropriate range. Alternatively, forced ranging can be used if the overhead of inserting a check is unacceptable and the developer is sure that the value is within the range.

```c
void printMonth(int __attribute__((value_range(0, 11))) month);
int qux();

void baz() {
  int z = qux();
  printMonth(z);  // checker reports an error here
}

// Fix #1: Annotate the source
int __attribute__((value_range(0, 11))) qux_fix1();

void baz() {
  int z = qux_fix1();
  printMonth(z);    // safe based on analysis
}


// Fix #2: Insert a check to enable static analysis
void baz() {
  int z = qux();
  if (z >= 0 && z < 12)
    printMonth(z);  // safe based on analysis
}

// Fix #3: Insert forced ranging
void baz() {
  int z = qux();
  printMonth((int __attribute__((value_range(0, 11)))z); // forced ranging
}
```

Note that fix #1 is preferred, since it provides value range information to all callers of `qux`, and may resolve multiple issues at once, with no additional run-time overhead. If the range of the return value from `qux` is not known to be within any range, then fix #2 is preferred. Fix #3 is potentially unsafe and disallowed in _strict_ mode, but may sometimes be necessary.

## Secure-Buffers

### Motivation
One of the leading causes of security problems in software is the buffer overflow, where a program writes beyond the boundaries of a buffer, overwriting adjacent memory, or reads beyond the boundaries of a buffer, potentially exposing sensitive data. When programming in C, it is standard practice to pass a pointer to a buffer into a function and assume that it will be used correctly. Huawei's secure coding guidelines require that a length be passed as an additional parameter whenever a buffer is passed into a function (Rule 1.3.1), but this information is unknown to the compiler, so no automatic checking can be performed.

### Annotation

The method of passing buffer length information from the developer to the tool in the Secure-C language is through the `secure_buffer` annotation. This annotation can be applied as a [type annotation](#type-annotations) to any pointer type or a [temporal annotation](#temporal-annotations) on any expression with a pointer type. Unannotated pointers will be assumed to point to a single element (length of 1).

#### Syntax

This annotation takes one parameter:
* The length (number of elements) of the buffer (integer)

```c
secure_buffer(length)
```

In the case of a `void *` type, the length is specified in bytes.

#### Semantics and Guarantees

A pointer with a `secure_buffer` annotated type indicates that it must always point to a buffer with the specified length. A `secure_buffer` annotation on an expression indicates that the expression must point to a buffer with the specified length at that program point. There are three modes to exploit this semantic property.

| Checking Mode    | Behavior                                                          | Guarantee                                                                                                                       |
| ---------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| debug            | potentially dangerous access inserts a runtime check              | This mode ensures that all buffer accesses are provably safe at compile-time or detected at run-time                            |
| trust            | [forced sizing](#forced-sizing) of a buffer is considered trusted | This mode ensures that all buffer accesses are provably safe at compile-time, under the assumption that forced sizings are safe |
| strict (default) | unsafe buffer accesses disallowed                                 | This mode ensures that all buffer accesses are provably safe at compile-time                                                    |

#### Type Annotation

A secure-buffer annotation can be applied to any pointer type.

##### Function Declaration

In the following example, the `secure_buffer` annotation tells the tool that the parameter `buf` points to a buffer with ten elements:

```c
int getElement(int * __attribute__((secure_buffer(10))) buf, int idx) {
  if (idx < 10) {
    return buf[idx];
  }
  return 0;
}
```

In the next example, the `secure_buffer` annotation tells the tool that the return value points to a buffer of size `len`:

```c
int * __attribute__((secure_buffer(len))) alloc_int_buf(const int len) {
  return malloc(sizeof(int) * len);
}
```

##### Variable Declaration

Local and global pointer variables may be declared with the secure-buffer type annotation.

```c
S sArr[256];
S * __attribute__((secure_buffer(256))) sList = sArr;
```

##### Structure Field Declaration

If a structure field is known to always point to a buffer with a specific length, it can also be declared with a secure-buffer annotation. The expression used to define the length may include constant fields from the same structure:

```c
struct S {
  const int length;
  int __attribute__((secure_buffer(length))) buf;
}
```

##### Typedef Declaration

It is also acceptable to declare a secure-buffer type using `typedef`:

```c
typedef int * __attribute__((secure_buffer(100))) IntBuf100;
```

#### Temporal Annotation

A temporal secure-buffer annotation can be used to ensure that an expression points to a range of a specific size upon entry to or exit from a function.

```c
int sum(foo *f, int len) __attribute__((secure_c_in(f->buf, secure_buffer(len)))) {
  int sum = 0;
  int i;

  for (i=0; i<len; i++) {
    sum += f->buf[i];
  }

  return sum;
}
```

#### Forced Buffer Length

Sometimes, the tool may not be able to determine statically what the length of a pointed-to buffer is, but the developer may know the correct length. This scenario may cause false-positives in the secure-buffer checking.

To improve this situation, Secure-C supports forced buffer length, in which the developer uses an explicit cast to tell the tool the length of the buffer.

```c
void some_func(char * __attribute__((secure_buffer(64))) strbuf);

void foo() {
  char *p;
  ...
  // Tool cannot statically track the length of the buffer pointed to by p
  some_func((__attribute__((secure_buffer(64))))p);
}
```

In _trust_ mode, the tool trusts the developer that this buffer length is correct and the forced buffer length is a no-op. In _strict_ mode, forced buffer length is not allowed, requiring users to insert more annotations or restructure the code in a way that allows the tool to track the length of all buffers. Since there is no way in C to check a buffer length, there is no check that can be automatically inserted in _debug_ mode, so _debug_ mode operates the same way as _trust_ mode.

#### Interaction with Nullability

The secure buffer functionality complements the nullability functionality of Secure-C and the two can be used together. A parameter which is annotated as non-null and has a secure buffer length specified indicates that only a valid buffer with the given length may be passed into that parameter. A parameter which is nullable, but also has a secure buffer length specified indicates that a valid value can be either `NULL`, or a pointer to a buffer with the given length.

```c
// `buf` must be a valid buffer with length `length`
int foo(int * __attribute__((non_null, secure_buffer(length))) buf,
        const unsigned int length);

// 'buf' may be NULL or a valid buffer with length `length`
int bar(int * __attribute__((secure_buffer(length))) buf,
        const unsigned int length);
```

#### Checking and Bug Detection

##### Checking

For variables and structure fields with secure-buffer annotations, at any assignment, the buffer length of the right-hand side expression is checked to verify that it can be used safely with the length specified in the annotation of the left-hand side. Similar checking is done at call-sites when binding arguments to function parameters with secure-buffer annotations, and for temporal annotations on function entry and exit. This checking may result in one of two types of errors:

1. Buffer length is invalid
2. Buffer length cannot be determined

Buffer lengths can be determined from one of three sources:

1. Pointing to a static array
   ```c
   int arr[256];
   int *buf = arr;        // length is 256
   int *part = &arr[192]; // length is 64 (256 - 192)
   ```
2. Annotations on called functions
   ```c
   char * __attribute__((secure_buffer(50))) create_buf();
   char *p = create_buf(); // length is 50
   ```
3. Uses of `secure_malloc` (special case of 2)
   ```c
   float *list = secure_malloc(float, 24); // length is 24
   ```

A buffer length is determined to be safe if the determined length is greater than or equal to the annotated length.

```c
int * __attribute__((secure_buffer(100))) a = ...;
int * __attribute__((secure_buffer(50))) b = a;  // ok:    50 <= 100
int * __attribute__((secure_buffer(200))) c = a; // error: 200 > 100
```

##### Buffer Access Bug Detection

Based on the secure-buffer length information, the tool provides a detector for identifying potential buffer overruns. At each access to a secure buffer, the tool must verify that the access is within the bounds of the buffer. If the address being accessed can be ensured to be within the buffer's boundaries, then the code will pass the check. If the accessed cannot be determined to be safe, the tool will report an error (or insert a run-time check in debug mode).

```c
int foo(int *x, unsigned int length, int a)
    __attribute__((secure_c_in(x, secure_buffer(length)))) {
  int xA = x[a];  // error: 'a' is not guaranteed to be within the boundaries of x
  ...
}
```

In the above example, the tool cannot statically guarantee that 0 <= `a` < `length`, so this is an error.

##### How to Fix Violations

We report two types of errors:
* Length specification errors are caused by assigning incompatible buffers to secure-buffer annotated pointers
* Buffer access errors are caused by accessing secure-buffer annotated pointers with possibly invalid offsets

The typical fix for a length specification error is add an annotation to the source(s) of the buffers/lengths and/or by introducing a run-time check that the tool can analyze to ensure that the length expression is valid for the associated buffer.

```c
void bar(int *buf, int length)
  __attribute__((secure_c_in(buf, secure_buffer(length))));
int qux();

// Original code
void baz() {
  int x[10] = ...
  int z = qux();
  ...
  bar(x, z);  // error: cannot determine if z is a safe length for buffer x
}

// Fix #1: Annotate the source
int __attribute__((value_range(0, 9))) qux_fix1();
void baz_fix1() {
  int x[10] = ...;
  int z = qux_fix1();
  ...
  bar(x, z);    // safe based on analysis
}

// Fix #2: Insert a check to enable static analysis
void baz() {
  int x[10] = ...;
  int z = qux();
  ...
  if (z > 0 && z <= 10)
    bar(x, z);  // safe based on analysis
}

// Fix #3: Insert a forced buffer length
void baz() {
  int x[10] = ...
  int z = qux();
  ...
  bar((__attribute__((secure_buffer(z))))x, z);  // forced buffer length
}
```

A buffer access error is typically resolved by ensuring that [value ranges](#value-ranges) have been properly annotated and tracked.

```c
// Original
int foo(int *x, unsigned int length, int a)
  __attribute__((secure_c_in(x, secure_buffer(length)))) {
  int xA = 0;
  xA = x[a];  // error: 'a' is not guaranteed to be within the range of 'x'
  ...
}

// Fix: Annotate value range
int foo_fix(int *x, unsigned int length, int a)
  __attribute__((secure_c_in(x, secure_buffer(length)),
                 secure_c_in(a, value_range(0, length-1)))) {
  int xA = 0;
  xA = x[a];  // ok
  ...
}
```

# Slides

- 4/30/2019: [Securify](attachments/Securify.pptx)
- 4/24/2019: [Secure-C Updates and Analysis](attachments/Secure-C_Updates.pptx)
- 3/25/2019: [Secure-C Nullability](attachments/Secure-C_Nullability.pptx)
- 3/12/2019: [Secure-C Proposal](attachments/Secure-C_Proposal.pptx)
- 2/26/2019: [Secure Coding Exploration](attachments/SecureCoding.pptx)
