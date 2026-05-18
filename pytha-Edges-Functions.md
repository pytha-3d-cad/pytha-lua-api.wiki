Here we link to the functions equivalent to the "Edges" menu in the PYTHA user interface

| PYTHA Function | Lua Api Function |
|----|----|
Line| [`create_polyline`](pytha.create_polyline)
Polyline | [`create_polyline`](pytha.create_polyline) and [`create_polyline_ex`](pytha.create_polyline_ex)
Rectangle | [`create_rectangle_edges`](pytha.create_rectangle_edges)
Circle | [`create_circle_edges`](pytha.create_circle_edges)

### Analysis:

| Purpose | Lua Api Function |
|----|----|
Analyze edges of a part as polyline chains | [`analyze_polyline`](pytha.analyze_polyline) and [`analyze_polyline_ex`](pytha.analyze_polyline_ex)

### Note:

Many of the other functions (e.g. Rectangle rounded or Triangle) can easily be simulated with [`create_polyline`](pytha.create_polyline) or [`create_polyline_ex`](pytha.create_polyline_ex).

## See also:

[pytha](pytha), [Parts Functions](pytha-Parts-Functions), [Edges Functions](pytha-Edges-Functions)