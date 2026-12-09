Creates a polygon face in PYTHA as new part.

Similar to the `Faces -> Polygon` function in the PYTHA user interface. 

Note: If the polygon contains holes or if the outline contains arcs, use the [`create_polygon_ex`](pytha.create_polygon_ex) function instead.

```lua
pytha.create_polygon(points [,origin [,options]]]]) 
```

Parameter | Type | Description
---|---|---
`points` | `{{u,v [,w]}, ...}` | Coordinates of the loop points
`origin` | `{x,y,z}` | Optional: offset of the whole polygon
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the plane
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the plane
`options.w_axis` | `{x,y,z}` | Local coordinate w-axis for the orientation of the plane-normal
`options.clean_face` | `string` |  `"clean"` (default), `"dont_clean"`; eliminates self-intersections from polygon

### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part

### Remarks:

The order of `points` determines the direction of the face normal: counter-clockwise (as seen from `+w`) gives a normal along `+w`, clockwise gives a normal along `-w`. See [Face orientation and normals](pytha-Axes-and-Directions#face-orientation-and-normals).

### Example:

Triangle face in the xy-plane (counter-clockwise, normal points to `+z`):

```lua
local tri = pytha.create_polygon({
    {0, 0},
    {1, 0},
    {0.5, 1},
})
```

L-shaped face, lifted to `z = 100`:

```lua
local l_shape = pytha.create_polygon(
    {
        {0, 0}, {3, 0}, {3, 1}, {1, 1}, {1, 2}, {0, 2},
    },
    {0, 0, 100}
)
```

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](pytha-Axes-and-Directions), [create_polyline](pytha.create_polyline), [create_polygon_ex](pytha.create_polygon_ex)

