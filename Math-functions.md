The complete [Lua math library](https://www.lua.org/manual/5.3/manual.html#6.7) can be accessed by the Lua api. 
in addition, PYTHA offers a series of mathematical functions in the Global Environment. 
Mostly, these are trigonometric functions accepting degrees instead of radians. 


Function | Description
---|---
`ABS(x)` | Returns `math.abs(x)`
`SIN(x)` | Returns the sine of `x` (in degrees)
`COS(x)` | Returns the cosine of `x` (in degrees)
`TAN(x)` | Returns the tangent of `x` (in degrees)
`ASIN(x)` | Returns the arc sine of `x` (in degrees)
`ACOS(x)` | Returns the arc cosine of `x` (in degrees)
`ATAN(y [,x])` | Returns the arc tangent of `y/x` (in degrees) in the correct quadrant. See [math.atan](https://www.lua.org/manual/5.3/manual.html#pdf-math.atan)
`PI` | Returns `math.pi`
`PYTHAGORAS(x [,y[, ...]])` | Returns the length of the vector `(x, y, ...)`, i.e. the [Euclidian distance](https://en.wikipedia.org/wiki/Euclidean_distance) using Pythagoras' formula 
`SQRT(x)` | Returns `math.sqrt(x)`


See the [`pymath`](pymath) library for additional mathematics functionality.