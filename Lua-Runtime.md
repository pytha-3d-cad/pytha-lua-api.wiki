
PYTHA uses a customized version of the Lua language / runtime. It is based on Lua 5.3.

### Units

All coordinates and distances used by PYTHA (and the PYTHA Lua APIs) are given in terms of the working unit set by the user at runtime. Use [`pytha.get_length_unit`](pytha.get_length_unit) for conversion.

As a semantic convenience, PYTHA's Lua syntax is extended to support unit suffixes for numbers, e.g. `3m` or `18.5 cm` (whitespace between the number and the unit symbol is optional).

Mixed-unit syntax is supported (e.g. `1m 30cm`). If such an expression must be used in a multiplication, use brackets, or the operator precedence would be confusing (e.g. `3 * (1m 30cm)`).

For users of imperial units (inch and feet), the unit may also be indicated by double-quotes `3"` for inch or an apostrophe `1.2'` for foot. TFractional notation is also allowed: `1 3/8"` or `3' 1/2"`

Unit symbols are only special when used inside these expressions. They may otherwise be used as parameter or variable names without restriction, e.g. `local m = 7`.

A full list of supported units is:
`m`, `dm`, `cm`, `mm`, `ft`, `in`, `pt`, `yd`

### Mathematical functions in global scope
These are provided by PYTHA in the Global Environment. See [[Math functions|Math-functions]] for their signatures. All three case variants (upper, lower, camel case) are defined initially.

`ABS`, `Abs`, `abs`, `ACOS`, `Acos`, `acos`, `ASIN`, `Asin`, `asin`, `ATAN`, `Atan`, `atan`, `COS`, `Cos`, `cos`, `IFTHEN`, `IfThen`, `Ifthen`, `ifthen`, `PI`, `Pi`, `pi`, `PYTHAGORAS`, `Pythagoras`, `pythagoras`, `SIN`, `Sin`, `sin`, `SQRT`, `Sqrt`, `sqrt`, `TAN`, `Tan`, `tan`


### Recommended practice
- Do not reuse the namespace names (`pytha`, `pyui`, ...) as local variables.
