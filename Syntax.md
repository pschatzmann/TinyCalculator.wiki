| Kind | Examples |
|------|----------|
| Operators | `+ - * / % ^` (also `**`), unary `-` `+`, postfix factorial `!` |
| Precedence | `^` is right associative and binds tighter than unary minus: `-2^2 = -4` |
| Implicit multiplication | `2pi`, `2(3+4)`, `2sin(x)`, `(1+1)(2+2)` |
| Numbers | `12`, `.5`, `1.`, `2e3`, `2.5E-1` |
| Constants | `pi`, `e`, `tau`, `phi` |
| Variables | `x`, `y = x*3`, `ans` (last result) |

`%` is the C-style remainder (`-7 % 3 = -1`); `mod(a, b)` is the floored
modulo (`mod(-7, 3) = 2`).

See [Functions](Functions) for the list of functions.

## Units and conversion

Units are constants: `km` is 1000 (metres), `min` is 60 (seconds), `lb` is
0.45359237 (kilograms), and so on. A value with a unit is the value times the
unit: `5 km` is 5000. The keyword `to` expresses a value in another unit by
dividing by that unit:

| Kind | Units |
|------|-------|
| Length (base: metre) | `m cm mm km mi ft in yd` |
| Mass (base: kilogram) | `kg g lb oz` |
| Time (base: second) | `s min h day` |

```
5 km to mi        3.10686
1 h to min        60
5 km + 300 m to m 5300
```

Units are reserved names: `km`, `s`, `h`, ... cannot be variables or functions.
The library does not check that the units are compatible: `5 km to kg` gives
a number. On the keypad, only units of the same kind as the source are offered
after **to** (the others are faded), so such a conversion cannot be typed there.
Temperatures are not linear, so they convert with the same `to` input, and
the source temperature unit is written too:

| Unit | Meaning |
|------|---------|
| `degC` | degrees Celsius |
| `degF` | degrees Fahrenheit |
| `K` | kelvin |

```
100 degC to degF   212
32 degF to degC    0
0 degC to K        273.15
```

A temperature conversion works in `evaluate()` and on the keypad, not in
`compile()` programs. `25 to degF` is an error: the source needs a unit.

## User-defined functions

A function is defined with `name(parameters) = body`. It is then called like a
built-in function:

```
f(x) = x^2 + 1
f(3)            10
mul(a, b) = a*b-1
mul(3, 4)       11
```

- The body can use the parameters, variables, constants, units, built-in
  functions, and functions defined before it.
- A function cannot call itself; redefining a function replaces its body.
- Names of constants, units and built-in functions are reserved.
- The number of functions is limited by `TINYCALC_MAX_FUNCTIONS` (default 4).

