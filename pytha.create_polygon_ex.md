Creates a block (mathematically a [cuboid](https://en.wikipedia.org/wiki/Cuboid)) in PYTHA as new part.

Similar to the `Faces -> Polygon` function in the PYTHA user interface.

```lua
pytha.create_polygon_ex(loops [, origin [,options]]]]) 
```

Parameter | Type | Description
---|---|---
`loops` | `{loop_points_1, loop_segments_1 [,loop_points_2, loop_segments_2 [,...]]}` | Alternating hole-coordinates and hole-segments, similar to `loop_points` and `loop_segments`
`loop_points_*` | `{{u,v [,w]}, ...}` | Coordinates of the loop points
`loop_segments_*` | `{segment_1, segment_2, ...}` | Optional specification of the segments, where each segment may be a table to indicate the following options:
`segment_*.angle` | `number` | Angle of the arc, positive for counter-clockwise arcs
`segment_*.radius` | `number` | Radius of the arc  
`segment_*.orientation` | `"cw"` or `"ccw"` | For radius specification: clockwise or counter-clockwise orientation
`segment_*.select_arc` | `"small"`, `"large"` | For radius specification: selection of the small or large arc with that radius and orientation
`segment.bulge` | `number` | Maximum distance between the secant and the arc, positive for counter-clockwise arcs

`origin` | `{x,y,z}` | Optional: offset of the whole polyline
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the plane
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the plane
`options.w_axis` | `{x,y,z}` | Local coordinate w-axis for the orientation of the plane-normal

### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](Axes-and-directions), [create_polygon](pytha.create_polygon), [create_polygon_ex](pytha.create_polygon_ex)

