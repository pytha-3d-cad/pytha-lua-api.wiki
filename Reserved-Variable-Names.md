Certain identifiers are reserved by PYTHA and must not be used as variable, function or parameter names in Lua plugins. Using any of these names will cause conflicts with built-in functionality, unit literals, or namespace tables.

The reserved names fall into three categories:

### Mathematical functions and constants
These are provided by PYTHA in the Global Environment. See [[Math functions|Math-functions]] for their signatures. All three case variants (upper, lower, camel case) are reserved.

`ABS`, `Abs`, `abs`, `ACOS`, `Acos`, `acos`, `ASIN`, `Asin`, `asin`, `ATAN`, `Atan`, `atan`, `COS`, `Cos`, `cos`, `IFTHEN`, `IfThen`, `Ifthen`, `ifthen`, `PI`, `Pi`, `pi`, `PYTHAGORAS`, `Pythagoras`, `pythagoras`, `SIN`, `Sin`, `sin`, `SQRT`, `Sqrt`, `sqrt`, `TAN`, `Tan`, `tan`

### Unit literals
PYTHA recognises these identifiers as length-unit suffixes in numeric expressions (e.g. `1.5m`, `30cm`).

`cm`, `dm`, `ft`, `in`, `m`, `mm`, `pt`, `yd`, `unit`

### API namespaces and entry point
These are the global tables of the PYTHA Lua api and the plugin entry point.

`main`, `pygeo`, `pyio`, `pyloc`, `pyplot`, `pytha`, `pyui`, `pyux`

---

### Complete alphabetical list

```
ABS, ACOS, ASIN, ATAN, Abs, Acos, Asin, Atan,
COS, Cos, IFTHEN, IfThen, Ifthen, PI, PYTHAGORAS,
Pi, Pythagoras, SIN, SQRT, Sin, Sqrt, TAN, Tan,
abs, acos, asin, atan, cm, cos, dm, ft, ifthen,
in, m, main, mm, pi, pt, pygeo, pyio, pyloc,
pyplot, pytha, pythagoras, pyui, pyux, sin, sqrt,
tan, unit, yd
```

### Recommended practice
- Do not use unit-name variables (`m`, `pt`, `mm`, `in`, ...) or suffix variable names with unit abbreviations. Use descriptive names in base units instead (e.g. `wallThickness` rather than `wallThickness_mm`).
- Do not shadow the math functions with local variables of the same name.
- Do not reuse the namespace names (`pytha`, `pyui`, ...) as local variables.
