The `pygeo.*` api functions contain geometry-processing helpers for 2D polygonal data and for coordinate lists.

These functions operate on geometric loop, chain or point data and return cleaned or modified results. They do not create PYTHA parts themselves.

Currently available functions:

- [`pygeo.is_in_polygon`](pygeo.is_in_polygon)
- [`pygeo.is_on_polygon_boundary`](pygeo.is_on_polygon_boundary)
- [`pygeo.clean_polygon_2d`](pygeo.clean_polygon_2d)
- [`pygeo.clean_polygon_2d_ex`](pygeo.clean_polygon_2d_ex)
- [`pygeo.offset_polyline`](pygeo.offset_polyline)
- [`pygeo.offset_polyline_ex`](pygeo.offset_polyline_ex)
- [`pygeo.offset_polygon`](pygeo.offset_polygon)
- [`pygeo.offset_polygon_ex`](pygeo.offset_polygon_ex)

- [`pygeo.create_triangulation`](pygeo.create_triangulation)
- [`pygeo.find_duplicate_coordinates`](pygeo.find_duplicate_coordinates)


### Remarks:

The `pygeo.*` namespace is intended for geometric preprocessing and analysis.

In particular, the cleaning functions can be used to:

- remove self-intersections from 2D polygon input
- normalize outer and inner loops
- convert arc-based polygon definitions into cleaned point loops

The offset functions can be used to:

- offset open or closed polyline chains by a given distance
- control the treatment of convex corners (sharp, rounded, chamfer)
- produce either plain point lists or chains with reconstructed arc segments

The point-test functions can be used to:

- test whether a point lies inside a polygon via its winding number
- test whether a point lies on a polygon boundary within a tolerance
- detect coordinates that coincide within a tolerance, so that they can be merged

The returned loop orientation follows the usual convention:

- outer loops are counter-clockwise (CCW)
- inner loops are clockwise (CW)

Refer to each function's detail page for its minimum PYTHA version.

### See also:

[pytha](pytha), [pyux](pyux)
