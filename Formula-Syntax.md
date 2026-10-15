# Formula Syntax

You write the formula as `f(x, y, t)` using standard math notation. Upper/lower case doesn't matter and spaces are ignored.

## Variables

| Variable | Meaning |
|----------|---------|
| `x` | X coordinate |
| `y` | Y coordinate |
| `t` | Time; used only for the animation (`t = 0` when the animation is off) |

The result of the formula is the height **Z**.

## Numbers and constants

- Integers and decimal numbers: `2`, `3.14`, `.5`
- Scientific notation: `1e-3`, `2.5e+10`
- Constants: `pi` (π ≈ 3.14159), `e` (≈ 2.71828)

## Operators

From the highest priority to the lowest:

| Priority | Operator | Meaning | Associativity |
|----------|----------|---------|---------------|
| 1 | `^` (or `**`) | Power | right: `2^3^2 = 2^(3^2)` |
| 2 | `-` (unary) | Negation | right |
| 3 | `*` `/` `%` | Multiplication, division, modulo (remainder) | left |
| 4 | `+` `-` | Addition, subtraction | left |

Use parentheses `( )` to change the order.

Examples:

- `-2^2` = `-(2^2)` = **−4** (as in math)
- `2^-3` = 2⁻³ = **0.125**
- `2 + 3 * 4` = **14**

> Multiplication must always be written: write `2*x`, not `2x`.

## Functions

### One argument

| Group | Functions |
|-------|-----------|
| Trigonometric | `sin` `cos` `tan` `asin` `acos` `atan` |
| Hyperbolic | `sinh` `cosh` `tanh` |
| Roots | `sqrt` (square root), `cbrt` (cube root) |
| Exponential and logarithm | `exp`, `log` (natural), `log10`, `log2` |
| Rounding | `floor` `ceil` `round` |
| Other | `abs` (absolute value), `sign` (−1, 0 or 1) |

Angles are in **radians**.

### Two arguments

Arguments are separated by a comma.

| Function | Meaning |
|----------|---------|
| `pow(a, b)` | a to the power of b (same as `a^b`) |
| `atan2(y, x)` | Angle of the point (x, y), from −π to π |
| `min(a, b)` | The smaller value |
| `max(a, b)` | The larger value |

## Error messages

| Message | Cause |
|---------|-------|
| `Empty expression` | The formula field is empty |
| `Unknown function: 'xyz'` | A name that isn't a known function, variable or constant |
| `Unexpected character: '…'` | A character that isn't allowed, e.g. `&` or `=` |
| `Invalid number: …` | A badly written number, e.g. `1.2.3` |
| `Mismatched parentheses…` | Missing `(` or `)`, or a comma outside a function |
| `Invalid expression: not enough operands for '…'` | An operator is missing a value, e.g. `x *` |
| `Function '…' requires 2 arguments` | e.g. `pow(x)` |
| `Invalid expression: N values left on stack` | Values without an operator between them, e.g. `2 x` |
