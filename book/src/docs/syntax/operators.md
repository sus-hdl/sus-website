# Operators

All operators SUS supports are shown in the below table. Higher rows have higher precedence, with array indexing (`[]`), function calls (`()`) and field access `.` having the highest precedence (binding the strongest), and the boolean binary operator `|` having the lowest precedence. 

| Kind           | Operator                           |
| -------------- | ---------------------------------- |
| postscript_op  | `[]`, `()`, `.`                    |
| unary          | `+`, `-`, `*`, `&`, `\|`, `^`, `!` |
| multiplicative | `*`, `/`, `%`                      |
| additive       | `+`, `-`                           |
| shift          | `<<`, `>>`                         |
| modulo         | `mod`                              |
| compare        | `==`, `!=`, `<`, `<=`, `>`, `>=`   |
| and            | `&`                                |
| xor            | `^`                                |
| or             | `\|`                               |

## Equality

`==` and `!=` work on every type: `bool`, `int`, `float`, `double`, compile-time `string`s, and template types. Both sides must be of the same type, and the result is a `bool`. The other comparison operators (`<`, `<=`, `>`, `>=`) only work on `int`.

Equality checks *binary identity*: two values are equal exactly when they are the same bits. There is no way to give a type its own notion of equality. For `float` and `double` this means `==` is not IEEE 754 comparison: `0.0` and `-0.0` are different, and a NaN equals another NaN with the same bit pattern. Use a floating point library if you need IEEE comparison.

The one exception is `int`. Two integers with different bounds may be compared, and are equal when their values are equal, even though `int#(0..8)` and `int#(-3..20)` are stored with a different number of bits.

Like all other operators, `==` and `!=` are applied element by element over arrays. Use the `&` and `|` [reductions](../tensors/reductions.md) to compare whole arrays:

```sus
module ArraysEqual : int#(0..8)[5] a, int#(0..8)[5] b -> bool all_eq, bool any_neq {
    bool[5] eq = a == b
    all_eq = &eq
    any_neq = |(a != b)
}
```

A value of a template type is compared as a whole, also when the type turns out to be an array:

```sus
module Equals #(T) : T a, T b -> bool eq {
    eq = a == b
}

module UseEquals {
    int#(0..8)[3] x
    int#(0..8)[3] y
    // One bool: true if all three elements are equal
    bool eq = Equals #(T: type int#(0..8)[3])(x, y)
}
```

Modules cannot be compared.
