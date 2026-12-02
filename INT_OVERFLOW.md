# C Integer Overflow & Conversion — CTF Cheat Sheet

> Quick reference for CTFs, binary exploitation, and auditing C/C++
> code.
>
> Scope: C integer types and conversions on common Linux x86-64 (LP64)
> systems, with portability notes for Windows x64 (LLP64). Exact
> behavior can depend on the C standard, compiler, ABI, and
> implementation. This sheet focuses on C.

------------------------------------------------------------------------

### Quick reminders

``` text
unsigned N-bit arithmetic -> modulo 2^N
signed overflow            -> undefined behavior
negative signed -> unsigned -> modulo 2^N
char/short arithmetic      -> usually promoted to int
sizeof(expression)         -> size_t result; operand usually unevaluated
sizeof(array)               -> total array size only where it is still an array
size_t                      -> unsigned type
```

------------------------------------------------------------------------

## Quick auditing checklist

When reviewing a C/C++ binary or source code, search for these patterns:

### Inputs and lengths

- [ ] Is user-controlled input stored in signed or unsigned variables?
- [ ] Can a negative value pass an upper-bound-only check?
- [ ] Is a signed value later passed to a function expecting `size_t`,
  `unsigned int`, or `unsigned short`?
- [ ] Is the input parsed with `atoi()` or another function with weak
  error handling?

### Arithmetic and conversions

- [ ] Are `+`, `-`, or `*` operations performed on attacker-controlled
  values?
- [ ] What is the common type after integer promotions and usual
  arithmetic conversions?
- [ ] Can a negative signed operand be converted to unsigned?
- [ ] Is a value narrowed to `char`, `short`, `uint8_t`, or another
  smaller type?
- [ ] Does a comparison mix signed and unsigned operands?
- [ ] Can an expression overflow before it is assigned to a wider
  destination?

### Memory operations

- [ ] Is `count * sizeof(element)` checked before multiplication?
- [ ] Can `offset + length` wrap in a bounds check?
- [ ] Is the allocation size calculated in a narrower type?
- [ ] Does the program process more elements/bytes than it allocated?
- [ ] Are `memcpy`, `memmove`, `read`, `write`, or similar functions
  passed a converted length?

### Compiler/build

- [ ] Could signed-overflow UB invalidate a check?
- [ ] Does behavior change between `-O0` and `-O2`?
- [ ] Have you inspected the generated assembly when the result is
  surprising

------------------------------------------------------------------------

## 1. Integer widths and ranges

For an integer type with width `N` bits:

| Type   |              Unsigned range |     Signed two’s-complement range |
|:-------|----------------------------:|----------------------------------:|
| 8-bit  | `0 .. 2^8 - 1` = `0 .. 255` | `-2^7 .. 2^7 - 1` = `-128 .. 127` |
| 16-bit |               `0 .. 65,535` |               `-32,768 .. 32,767` |
| 32-bit |        `0 .. 4,294,967,295` | `-2,147,483,648 .. 2,147,483,647` |
| 64-bit |             `0 .. 2^64 - 1` |               `-2^63 .. 2^63 - 1` |

Typical Linux x86-64 (LP64):

| C type      |    Size | Notes                                             |
|:------------|--------:|:--------------------------------------------------|
| `char`      |  1 byte | Plain `char` signedness is implementation-defined |
| `short`     | 2 bytes | Usually 16-bit                                    |
| `int`       | 4 bytes | Usually 32-bit                                    |
| `long`      | 8 bytes | 64-bit                                            |
| `long long` | 8 bytes | At least 64-bit                                   |
| `size_t`    | 8 bytes | Unsigned type; commonly `unsigned long`           |

Typical Windows x64 (LLP64):

| C type      |    Size |
|:------------|--------:|
| `char`      |  1 byte |
| `short`     | 2 bytes |
| `int`       | 4 bytes |
| `long`      | 4 bytes |
| `long long` | 8 bytes |
| `size_t`    | 8 bytes |

Use `sizeof(type) * CHAR_BIT` for the width in bits. `sizeof` reports
bytes, and C defines `CHAR_BIT` in `<limits.h>`.

Useful headers/constants:

``` c
#include <limits.h>  // INT_MAX, INT_MIN, UINT_MAX, LONG_MAX, ...
#include <stdint.h>  // uint32_t, int64_t, SIZE_MAX (via stdint.h)
#include <stddef.h>  // size_t
```

Fixed-width types such as `uint32_t` and `int64_t` are available when
the implementation provides an exact-width type.

------------------------------------------------------------------------

## 2. Two’s complement and bit interpretation

On modern x86-64 systems, signed integers use two’s-complement
representation.

For an 8-bit example:

``` text
 5  = 00000101
-5  = 11111011
```

To form `-5`: 1. Write `+5`: `00000101`. 2. Invert the bits: `11111010`.
3. Add one: `11111011`.

The same bit pattern can represent different values depending on
signedness:

``` text
11111111
```

- As `uint8_t`: `255`
- As `int8_t`: `-1`

For an N-bit two’s-complement value, the most significant bit has weight
`-2^(N-1)`; the remaining bits have positive weights.

**Key point:** signedness changes interpretation; it does not change the
stored bits.

------------------------------------------------------------------------

## 3. Unsigned wraparound vs signed overflow

### Unsigned arithmetic

Unsigned arithmetic is defined modulo `2^N`, where `N` is the width of
the unsigned type.

``` c
uint8_t x = 255;
x = x + 1;       // 0
x = x - 1;       // 255, if x was 0
```

Formula:

``` text
result = mathematical_result mod 2^N
```

Examples for 8-bit unsigned arithmetic:

| Expression | Result |
|:-----------|-------:|
| `255 + 1`  |    `0` |
| `0 - 1`    |  `255` |
| `250 + 10` |    `4` |

This is **defined wraparound**, not undefined behavior.

### Signed arithmetic

If a signed arithmetic result is outside the representable range, C
behavior is **undefined**.

``` c
int x = INT_MAX;
x = x + 1;       // Undefined behavior
```

On a particular CPU/build, it may appear to wrap to `INT_MIN`, but C
does not guarantee that. The compiler may optimize on the assumption
that signed overflow never occurs.

| Case                                 | C behavior                |
|:-------------------------------------|:--------------------------|
| Unsigned result exceeds maximum      | Defined modulo wraparound |
| Unsigned subtraction goes below zero | Defined modulo wraparound |
| Signed result exceeds maximum        | Undefined behavior        |
| Signed result goes below minimum     | Undefined behavior        |

“Underflow” is often used informally for an integer going below its
minimum, but in C security discussions it is clearer to say **signed
overflow** or **unsigned wraparound**. “Floating-point underflow” has a
different technical meaning.

------------------------------------------------------------------------

## 4. Integer conversions

C silently converts integer values in assignments, initializations,
function arguments/returns, and expressions.

### 4.1 Narrowing / truncation

Converting to a narrower unsigned type discards high bits; the result is
congruent modulo `2^N`.

``` c
int a = 508;
uint8_t b = a;       // 252: 508 mod 256
```

``` text
508 = ... 00000001 11111100
                         ^^^^^^^^
Keep the low 8 bits:       11111100 = 252
```

### 4.2 Negative signed value to unsigned

Conversion to an unsigned N-bit type is modulo `2^N`.

``` c
int a = -1;
uint32_t b = a;      // 4294967295
uint16_t c = a;      // 65535
uint8_t d = a;       // 255
```

General formula:

``` text
unsigned_result = value mod 2^N
```

A negative value can therefore become a very large positive value.

### 4.3 Unsigned to signed

If the unsigned value is not representable in the destination signed
type, behavior depends on the C standard/version and implementation.
Historically this conversion was implementation-defined; on common
two’s-complement GCC/Clang targets it often preserves the low bits and
appears to produce a negative value.

Do not rely on an out-of-range unsigned-to-signed conversion for
portable logic.

### 4.4 Widening

When widening: - Unsigned values are zero-extended. - Signed values are
sign-extended.

Example (16 to 32 bits):

``` text
uint16_t 0x8abc -> 0x00008abc
int16_t  0x8abc -> 0xffff8abc   // -30084, sign-extended
```

------------------------------------------------------------------------

## 5. Integer promotions

Before most arithmetic, comparison, and bitwise operations, integer
types with rank lower than `int` are promoted.

- `char`, `signed char`, `unsigned char`, `short`, and `unsigned short`
  are promoted.
- If `int` can represent every value of the original type, promotion is
  to `int`.
- Otherwise, promotion is to `unsigned int`.

On ordinary Linux x86-64, `int` can represent every value of
`unsigned char` and `unsigned short`, so both promote to `int`.

Example:

``` c
unsigned char a = 255;
unsigned char b = 1;

int result = a + b;                 // 256
printf("%zu\n", sizeof(a + b));     // typically 4: expression type is int
```

Even though the operands are 8-bit, the addition happens after promotion
to `int`.

Assignment happens **after** expression evaluation:

``` c
unsigned char result = a + b;       // 256 converted to uint8_t -> 0
```

**Do not assume the destination type controls the type of the
calculation.**

------------------------------------------------------------------------

## 6. Usual arithmetic conversions: choosing the common type

For most binary arithmetic operators, comparisons, and bitwise `&`, `|`,
`^`:

1.  Apply integer promotions where required.
2.  Determine a common type using the usual arithmetic conversions.
3.  Convert both operands to that type.
4.  Perform the operation in that type.

Let: - `rank(T)` be the integer conversion rank. - `sign(T)` be signed
or unsigned.

Assume `t1` has rank less than or equal to `t2`.

| Rule | Condition                                                                                  | Common type                             |
|:-----|:-------------------------------------------------------------------------------------------|:----------------------------------------|
| 1    | Same type                                                                                  | That type                               |
| 2    | Same signedness                                                                            | Higher-ranked type (`t2`)               |
| 3    | Different signedness, signed rank \<= unsigned rank                                        | Unsigned type                           |
| 4    | Different signedness, signed type has higher rank and can represent all unsigned values    | Signed type                             |
| 5    | Different signedness, signed type has higher rank but cannot represent all unsigned values | Unsigned counterpart of the signed type |

### Rule 1 — Same type

``` c
int + int                 // common type: int
unsigned long + unsigned long // common type: unsigned long
```

### Rule 2 — Same signedness

Higher rank wins:

``` c
int + long                // common type: long
unsigned int + unsigned long // common type: unsigned long
```

### Rule 3 — Unsigned rank is greater than or equal to signed rank

Unsigned type wins:

``` c
int + unsigned int        // common type: unsigned int
long + unsigned long      // common type: unsigned long
```

A negative signed operand may convert to a large unsigned value.

### Rule 4 — Higher-ranked signed type can represent every unsigned value

Signed type wins:

On Linux x86-64:

``` c
unsigned int + long       // common type: long
```

`long` is 64-bit signed and can represent every 32-bit `unsigned int`
value.

### Rule 5 — Higher-ranked signed type cannot represent every unsigned value

Unsigned counterpart of the signed type wins:

On Linux x86-64:

``` c
unsigned long + long long // common type: unsigned long long
```

Both source types are 64-bit, but `long long` has higher rank and cannot
represent every `unsigned long` value.

**Rules 3 and 5 are particularly important:** they can convert a
negative signed operand to unsigned.

### Linux x86-64 (LP64) common-type table

Abbreviations: `ui` = `unsigned int`, `ul` = `unsigned long`, `uL` =
`unsigned long long`, `si` = `int`, `sl` = `long`, `sL` = `long long`.

| First ↓ / Second → | ui     | ul     | uL     | si     | sl     | sL     |
|:-------------------|:-------|:-------|:-------|:-------|:-------|:-------|
| **ui**             | ui (1) | ul (2) | uL (2) | ui (3) | sl (4) | sL (4) |
| **ul**             | ul (2) | ul (1) | uL (2) | ul (3) | ul (3) | uL (5) |
| **uL**             | uL (2) | uL (2) | uL (1) | uL (3) | uL (3) | uL (3) |
| **si**             | ui (3) | ul (4) | uL (4) | si (1) | sl (2) | sL (2) |
| **sl**             | sl (4) | ul (3) | uL (3) | sl (2) | sl (1) | sL (2) |
| **sL**             | sL (4) | uL (5) | uL (3) | sL (2) | sL (2) | sL (1) |

### Windows x64 (LLP64) common-type table

`int` and `long` are both 32-bit, but `long` has higher rank than `int`.

| First ↓ / Second → | ui     | ul     | uL     | si     | sl     | sL     |
|:-------------------|:-------|:-------|:-------|:-------|:-------|:-------|
| **ui**             | ui (1) | ul (2) | uL (2) | ui (3) | ul (5) | sL (4) |
| **ul**             | ul (2) | ul (1) | uL (2) | ul (3) | ul (3) | sL (4) |
| **uL**             | uL (2) | uL (2) | uL (1) | uL (3) | uL (3) | uL (3) |
| **si**             | ui (3) | ul (4) | uL (4) | si (1) | sl (2) | sL (2) |
| **sl**             | ul (5) | ul (3) | uL (3) | sl (2) | sl (1) | sL (2) |
| **sL**             | sL (4) | sL (4) | uL (3) | sL (2) | sL (2) | sL (1) |

**Portability lesson:** the same C expression can have a different
common type on LP64 and LLP64 platforms.

------------------------------------------------------------------------

## 7. Signed/unsigned comparison traps

Example:

``` c
int a = -1;
unsigned int b = 1;

if (a < b) {
    puts("a is smaller");
} else {
    puts("a is not smaller");
}
```

On a typical 32-bit `int` system: 1. `int` and `unsigned int` have equal
rank. 2. Rule 3 selects `unsigned int`. 3. `a` converts from `-1` to
`4294967295`. 4. Comparison becomes `4294967295 < 1`, which is false.

This is a common validation bug.

### Dangerous length check

``` c
int len = get_user_length();

if (len < sizeof(buffer)) {
    memcpy(buffer, input, len);
}
```

`sizeof(buffer)` has type `size_t` (unsigned). The comparison may
convert `len` to unsigned. A negative `len` can become a huge positive
value.

Safer:

``` c
if (len < 0 || (size_t)len > sizeof(buffer)) {
    return -1;
}
memcpy(buffer, input, (size_t)len);
```

Use `>=` instead of `>` if the application requires the length to be
strictly smaller than the buffer size. The correct boundary depends on
whether filling the entire buffer is allowed.

**Rule:** validate signed values (especially `len < 0`) before
converting them to unsigned.

------------------------------------------------------------------------

## 8. Integer literals and suffixes

The type of a literal affects the common type of an expression.

Common suffixes:

| Literal | Type requested                           |
|:--------|:-----------------------------------------|
| `1`     | `int` if representable                   |
| `1U`    | `unsigned int` or suitable unsigned type |
| `1L`    | `long`                                   |
| `1UL`   | `unsigned long`                          |
| `1LL`   | `long long`                              |
| `1ULL`  | `unsigned long long`                     |

Decimal and hexadecimal constants can have different types because C
uses different candidate-type lists.

On common LP64 GCC systems:

``` c
2147483648       // long
0x80000000       // unsigned int
```

Do not infer a literal’s type from its visual value alone. Check the
standard’s literal rules or use compiler diagnostics/`typeof` extensions
when debugging.

------------------------------------------------------------------------

## 9. Unary operators

Integer promotions also apply to unary `-`, `++`, and `--`.

### Unsigned negation

For an unsigned N-bit type:

``` c
unsigned int x = 1;
unsigned int y = -x;   // UINT_MAX
```

Conceptually, unsigned negation is modulo `2^N`.

### Signed minimum negation

``` c
int x = INT_MIN;
int y = -x;            // Undefined behavior
```

The positive counterpart of `INT_MIN` is not representable.

### Promotion caveat

``` c
unsigned char c = 1;
int x = -c;            // -1
```

`c` is promoted to `int` before negation. This does not wrap as an 8-bit
unsigned operation.

------------------------------------------------------------------------

## 10. Compiler optimization and signed-overflow UB

Consider:

``` c
int i = get_input();

if (i + 1 < i) {
    puts("Overflow!");
} else {
    puts("OK");
}
```

The programmer may expect `i == INT_MAX` to wrap around and make the
condition true.

But signed overflow is undefined behavior. The compiler may assume it
never occurs, reason that `i + 1 < i` is always false, and remove the
check.

Try:

``` bash
gcc -O0 -g -o ub-O0 ub.c
gcc -O2 -g -o ub-O2 ub.c

./ub-O0 2147483647
./ub-O2 2147483647

objdump -d -M intel ub-O0
objdump -d -M intel ub-O2
```

Output and optimization details can vary by compiler version and target.
Also, `atoi()` does not provide robust error/overflow handling; use
`strtol()`/`strtoll()` with validation for production input parsing.

**Never detect signed overflow by performing the overflowing operation
first.**

------------------------------------------------------------------------

## 11. Classic integer-overflow vulnerability patterns

### 11.1 Multiplication overflow → undersized allocation → heap overflow

Vulnerable pattern:

``` c
size_t size = count * sizeof(struct item);
struct item *p = malloc(size);
```

If the multiplication wraps in the calculation type, `malloc()` may
allocate too little memory. If the program still processes `count`
objects, writes can go beyond the allocation.

Check the multiplication before performing it:

``` c
if (count > SIZE_MAX / sizeof(struct item)) {
    return -1;
}

size_t size = count * sizeof(struct item);
struct item *p = malloc(size);
```

### 11.2 Addition overflow in bounds checks

Vulnerable:

``` c
if (offset + length <= buffer_size) {
    memcpy(buffer + offset, input, length);
}
```

If `offset + length` wraps as an unsigned value, the check may pass
incorrectly.

Safer:

``` c
if (offset <= buffer_size &&
    length <= buffer_size - offset) {
    memcpy(buffer + offset, input, length);
}
```

The first condition ensures the subtraction is safe; the second ensures
the requested range fits.

### 11.3 Negative length converted to unsigned

Vulnerable:

``` c
int len = user_input;

if (len <= MAX_LEN) {
    send_data((size_t)len);
}
```

A negative value passes the upper-bound check and may become a huge
`size_t`.

Safer:

``` c
if (len < 0 || len > MAX_LEN) {
    return -1;
}
send_data((size_t)len);
```

### 11.4 Narrowing / truncation

``` c
int input = 1000;
uint8_t index = input;  // 232
```

The high bits are discarded when converting to 8 bits.

Check the range before narrowing:

``` c
if (input < 0 || input > UINT8_MAX) {
    return -1;
}
uint8_t index = (uint8_t)input;
```

### 11.5 Integer conversion leading to out-of-bounds read

Example pattern:

``` c
#define POEMSZ 65000
char poem[POEMSZ];

void sendpoem(unsigned short len) {
    write(1, poem, len);
}

void child(void) {
    int len = get_user_input();
    len = MIN(len, POEMSZ);
    sendpoem(len);
}
```

If `len` is `-1`: 1. `MIN(-1, 65000)` returns `-1`. 2. Conversion to
16-bit `unsigned short` produces `65535`. 3. `write()` is asked to read
65535 bytes from a 65000-byte array. 4. Up to 535 bytes beyond the array
may be exposed if the surrounding memory is readable.

This can cause an out-of-bounds read / information disclosure.

The `MIN` macro only caps the upper bound; it does not reject negative
input.

------------------------------------------------------------------------

## 12. Safe overflow checks

Use checks that do not themselves perform the unsafe operation.

Include:

``` c
#include <limits.h>
#include <stdint.h>
#include <stddef.h>
```

### Unsigned addition

To compute `a + b`, check:

``` c
if (b > UINT_MAX - a) {
    // overflow
} else {
    unsigned int result = a + b;
}
```

Mathematical condition:

``` text
a + b <= UINT_MAX
b <= UINT_MAX - a
```

### Unsigned subtraction

To compute `a - b`, check:

``` c
if (a < b) {
    // underflow / wraparound
} else {
    unsigned int result = a - b;
}
```

### Unsigned multiplication

To compute `a * b`, check:

``` c
if (b != 0 && a > UINT_MAX / b) {
    // overflow
} else {
    unsigned int result = a * b;
}
```

For `size_t`:

``` c
if (b != 0 && a > SIZE_MAX / b) {
    // overflow
}
```

### Signed addition

For `int a + b`:

``` c
if ((b > 0 && a > INT_MAX - b) ||
    (b < 0 && a < INT_MIN - b)) {
    // signed overflow would occur
} else {
    int result = a + b;
}
```

### Signed subtraction

For `a - b`:

``` c
if ((b < 0 && a > INT_MAX + b) ||
    (b > 0 && a < INT_MIN + b)) {
    // signed overflow would occur
} else {
    int result = a - b;
}
```

### Signed multiplication

Manual signed multiplication checks are more complex because of sign
combinations and `INT_MIN * -1`. Prefer compiler builtins when
available.

### GCC / Clang overflow builtins

``` c
int result;

if (__builtin_add_overflow(a, b, &result)) {
    // overflow
}

if (__builtin_sub_overflow(a, b, &result)) {
    // overflow
}

if (__builtin_mul_overflow(a, b, &result)) {
    // overflow
}
```

These builtins calculate the result and report whether it was
representable in the destination type.

------------------------------------------------------------------------

## 14. GDB and compiler commands

Compile with debug symbols:

``` bash
gcc -g -O0 -Wall -Wextra program.c -o program
```

Useful GDB commands:

``` gdb
p value          # decimal value
p/x value        # hexadecimal
p/t value        # binary
ptype value      # type
p sizeof(value)  # size in bytes
x/4wx &value     # inspect memory as words
```

Disassemble:

``` bash
objdump -d -M intel ./program
```

Check optimization differences:

``` bash
gcc -O0 -g program.c -o program-O0
gcc -O2 -g program.c -o program-O2
```

### Sanitizers

Undefined behavior sanitizer:

``` bash
gcc -g -O1 -fsanitize=undefined \
    -fno-sanitize-recover=all program.c -o program-ubsan
```

Clang integer sanitizer (includes checks for many suspicious integer
operations, including unsigned overflow and lossy conversions):

``` bash
clang -g -O1 -fsanitize=integer \
      -fno-sanitize-recover=all program.c -o program-integer
```

Sanitizers are useful during testing, but they do not prove that a
program is free of integer bugs.

------------------------------------------------------------------------

## 15. Fast expression-analysis workflow

For any suspicious expression, work through these steps:

1.  **Write down each operand’s declared type.**
2.  **Apply integer promotions** (`char`/`short` commonly become `int`).
3.  **Apply the usual arithmetic conversions** (Rules 1–5).
4.  **Convert the operand values** to the common type.
5.  **Perform the operation** in that type.
6.  **Check the result:** unsigned wraparound or signed-overflow UB?
7.  **Check the assignment/argument conversion** after evaluation.
8.  **Check how the result is used:** allocation size, index, length,
    offset, loop bound, or pointer arithmetic?



------------------------------------------------------------------------

## 16. Minimal reference examples

``` c
// Unsigned wraparound
uint8_t x = 255;
x++;                         // 0

// Negative to unsigned
uint32_t y = (uint32_t)-1;    // UINT32_MAX

// Integer promotion
uint8_t a = 255, b = 1;
int c = a + b;               // 256

// Narrowing
uint8_t d = 508;             // 252

// Signed/unsigned comparison trap
int s = -1;
unsigned int u = 1;
int cmp = (s < u);           // false on usual 32-bit int platforms

// Safe size multiplication
if (count > SIZE_MAX / sizeof(*ptr)) {
    /* reject */
}

// Safe range check without overflowing addition
if (offset <= total && length <= total - offset) {
    /* range is within total */
}
```
