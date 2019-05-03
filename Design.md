- [Introduction](#introduction)
- [Type Annotations](#type-annotations)
  - [Syntax](#syntax)
  - [Example](#example)
  - [Details](#details)
  - [Usage](#usage)
- [Assertion Annotations](#assertion-annotations)
  - [Syntax](#syntax-1)
  - [Example](#example-1)
  - [Details](#details-1)
- [Initialization Attribute](#initialization-attribute)
  - [Syntax](#syntax-2)
  - [Example](#example-2)
  - [Details](#details-2)
- [Secure-C Checks](#secure-c-checks)
  - [Nullability](#nullability)
    - [Motivation](#motivation)
    - [Nullability Annotations](#nullability-annotations)
      - [Nullability Semantics & Guarantees](#nullability-semantics--guarantees)
      - [Nullability Type Annotation](#nullability-type-annotation)
        - [Function Declaration](#function-declaration)
        - [Variable Declaration](#variable-declaration)
        - [Member Declaration](#member-declaration)
        - [Typedef Declaration](#typedef-declaration)
      - [Nullability Assertion](#nullability-assertion)
      - [Non-Null Promotion](#non-null-promotion)
        - [Statically Checked Non-Null Promotion](#statically-checked-non-null-promotion)
        - [Forced Non-Null Promotion](#forced-non-null-promotion)
      - [Non-Null Type Checking and Bug Detection](#non-null-type-checking-and-bug-detection)
        - [Non-Null Type Checking](#non-null-type-checking)
        - [Null-Dereference Bug Detection](#null-dereference-bug-detection)
        - [How to Fix Violations](#how-to-fix-violations)
  - [Secure-Buffers](#secure-buffers)
  - [Value Ranges](#value-ranges)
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
<value-range>          ::= "value_range" "(" <const-expr> "," <const-expr> ")"
<secure-buffer>        ::= "secure_buffer" "(" <const-expr> ")"
```

## Example

```c
int __attribute__((value_range(0, 10))) idx = 0;
```

## Details

An annotation on a type, as shown above, indicates a constraint on a variable that must hold true throughout its lifetime. This can be thought of as creating a more restrictive type, and then using the type system to enforce it. Because this constraint is not limited to any specific program point, the expressions used in the annotations must be compile-time constants. With the above declaration of `idx`, any assignment to `idx` must also maintain the value range [0, 10). There is a guarantee, enforced by `secure-c`'s analysis, that any use of `idx` will always have a value in that range.

## Usage

```c
typedef struct {
  int arr[10];
  int __attribute__((value_range(0, 10))) current;
} List;

int update(List *l, int a, int b) {
  l->arr[current] = a;
  l->current = b;  // error: 'b' may not be in range [0, 10)
}

int fixed_update(List *l, int a, int __attribute__((value_range(0, 10))) b) {
  l->arr[current] = a;
  l->current = b;  // ok
}
```

# Assertion Annotations

## Syntax

```
<assertion-annotation> ::= <func-decl> "__attribute__((" <assertion-list> "))"
<assertion-list>       ::= <secure-c-annotation> | <secure-c-annotation>, <annotation-list>
<assertion>            ::= <in-assertion> | <out-assertion>
<in-assertion>         ::= "secure_c_in" "(" <expr> ", " <annotation-list> ")"
<out-assertion>        ::= "secure_c_out" "(" <expr> ", " <annotation-list> ")"
<annotation-list>      ::= <annotation> | <annotation> ", " <annotation-list>
<annotation>           ::= <nullability> | <value-range> | <secure-buffer>
<nullability>          ::= "non_null" | "nullable"
<value-range>          ::= "value_range" "(" <expr> "," <expr> ")"
<secure-buffer>        ::= "secure_buffer" "(" <expr> ")"
```

## Example

```c
int get_val(int idx)
  __attribute__((
    secure_c_in(idx, value_range(0, 16)),
    secure_c_out(get_val, value_range(0, 100))
  )) {
  ...
}
```

## Details

An assertion annotation, as shown above, can be applied to a function declaration and indicates a property that is true of an expression at a specific program point, function entry (`secure_c_in`) or function exit (`secure_c_out`). This kind of annotation serves two purposes.

1. Provide information to help with analysis
2. Define a requirement to be checked

In the case of function entry assertions, the information is used in the analysis of the callee and the requirement is checked in the caller. In the case of function exit assertions, the information is used in the analysis of the caller and the requirement is checked in the callee. Because these requirements are checked at a specific program point, the expressions used in the annotations may be any valid expression, not limited to only compile-time constants as are the type annotations.

# Initialization Attribute

## Syntax

```
<init-annotation>      ::= <var-decl> "__attribute__((initing))"
```

## Example

```c
List *l __attribute__((initing));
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

To resolve this issue, Secure-C defines an additional attribute, `initing`, which indicates that the annotated variable is in the process of being initialized and the type annotations may be relaxed. When this variable "escapes", the type annotations are verified. "Escaping" in this case includes assignment to another variable, passing to a function call, or returning from the function.

```c
// Fixed version
struct foo *createFoo(unsigned length) {
  struct foo *f __attribute__((initing));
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

### Nullability Annotations

The method of passing nullability information from the developer to the compiler in Secure-C is through the `non_null` and `nullable` annotations. These annotations and can be applied as a [type annotation](#type-annotations) to any pointer type or an [assertion annotation](#assertion-annotations) on any expression with a pointer type. Unannotated pointers (ex. `char *`) can either be disallowed, or set to default to either non-null or nullable. By default, unannotated pointers will be considered nullable.

#### Nullability Semantics & Guarantees

A pointer with a `non_null` annotated type indicates that the pointer may not point to any null value throughout its lifetime. A `non_null` assertion on an expression indicates that the expression must evaluate to a valid pointer at the specified program location. There are three modes to exploit this semantic property (selected with the command line flag `-mode=(debug|trust|strict)`).

| Checking Mode    | Behavior                                                                                      | Guarantee                                                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| debug            | unsafe promotion from nullable to non-null inserts a run-time assertion                       | This mode ensures all pointer accesses are provably safe at compile-time or detected at run-time                               |
| trust            | forced promotion from nullable to non-null considered trusted (implicit promotion disallowed) | This mode ensures all pointer accesses are provably safe at compile-time, under the assumption that forced promotions are safe |
| strict (default) | forced promotion from nullable to non-null disallowed                                         | This mode ensures all pointer accesses are provably safe at compile-time                                                       |

#### Nullability Type Annotation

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

Local and global pointer variables may be declared with the nullability qualifiers. When annotated as non-null, a pointer variable must be initialized with a non-null value at declaration time:

```c
float * __attribute__((non_null)) x = &another_var;
```

The following declaration is incorrect

```c
float * __attribute__((non_null)) x; // incorrect because x is not initialized to non-null
```

##### Member Declaration

If a structure member is known to always be non-null, it can also be declared with a non-null type annotation. See [`initing` annotations](#initing-annotation) for special handling of structure initialization.

##### Typedef Declaration

It is also acceptable to declare a nullability type using `typedef`:

```c
typedef int * __attribute__((non_null)) NonNullIntPtr
```

#### Nullability Assertion

A nullability assertion can be used to ensure that an expression is non-null upon entry to or exit from a function.

```c
int increment(struct foo *s)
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

In strict mode, promotion from nullable to non-null is only allowed when the compiler can statically determine that the pointer must be non-null at the point of the promotion. For instance, in the previous example, the promotion to non-null is allowed because the compiler can deduce that `a` is non-null due to the check, `a != NULL`.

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

Sometimes, the compiler may not be able to determine statically that a pointer can safely be promoted to non-null, but the developer may be certain that it is safe. This scenario may cause false-positives in the nullability error reporting, or require the developer to insert excessive checking in the code.

To improve this situation, Secure-C supports a forced non-null promotion, in which the developer uses an explicit cast to tell the compiler that the promotion is safe.

```c
int foo(int * __attribute__((nullable)) a) {
  ...
  return *(int * __attribute__((non_null)) a);
}
```

In _debug_ mode, this forced promotion will insert a run-time assertion in the code, to ensure that the pointer is not null. In _trust_ mode, the tool trusts the developer that this is safe and the promotion becomes a no-op. In _strict_ mode, forced promotion is not allowed, requiring users to add their own run-time checks instead.

#### Non-Null Type Checking and Bug Detection

##### Non-Null Type Checking

A non-null compatible expression is one of:

- An expression whose type is a non-null pointer type
  - A pointer variable with a non-null pointer type
  - An expression explicitly promoted to a non-null pointer type
- The address of an lvalue (i.e. the address-of operator, &)
- A constant array (array to pointer decay)
- An expression annotated with a non-null assertion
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

_member-nullable.c:_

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
member_nullable.c:12:10: error:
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
int bar(int * __attribute__((non_null)) a) {
  return foo(a);
}

// Fix #2: Insert a check to enable implicit promotion
int bar(int *a) {
  if (a != NULL) {
    return foo(a); // implicit promotion
  } else {
    return 0;
  }
}

// Fix #3: Insert forced promotion
int bar(int *a1) {
  int* __attribute__((non_null)) a =
    (int* __attribute__((non_null))) a1; // forced promotion
  return foo(a);
}
```

Note that fix #1 is preferred if callers of this function will always pass non-null values. By annotating the parameter as non-null, it guarantees that the parameter is non-null throughout the entire function scope, ensuring that any accesses will be provably safe. If `NULL` is a valid, expected input, then fix #2 is preferred. Fix #3 is potentially unsafe and disallowed in _strict_ mode, but may sometimes be necessary.

## Secure-Buffers

See issue [#110](../issues/110)

## Value Ranges

See issue [#111](../issues/111)

# Slides

- 4/30/2019: [Securify](attachments/Securify.pptx)
- 4/24/2019: [Secure-C Updates and Analysis](attachments/Secure-C_Updates.pptx)
- 3/25/2019: [Secure-C Nullability](attachments/Secure-C_Nullability.pptx)
- 3/12/2019: [Secure-C Proposal](attachments/Secure-C_Proposal.pptx)
- 2/26/2019: [Secure Coding Exploration](attachments/SecureCoding.pptx)
