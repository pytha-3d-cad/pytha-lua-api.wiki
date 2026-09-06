Here we link to the functions equivalent to the "Faces" menu in the PYTHA user interface

| PYTHA Function | Lua Api Function |
|----|----|
Polygon | [`create_polygon`](pytha.create_polygon) and [`create_polygon_ex`](pytha.create_polygon_ex)
Rectangle | [`create_rectangle`](pytha.create_rectangle)
Rectangle rounded | [`create_polygon_ex`](pytha.create_polygon_ex)
Circle | [`create_circle`](pytha.create_circle)

For faces built from a point list, the order of the points determines the direction of the face normal. See [Face orientation and normals](pytha-Axes-and-Directions#face-orientation-and-normals).

## See also:

[pytha](pytha), [Parts Functions](pytha-Parts-Functions), [Edges Functions](pytha-Edges-Functions)