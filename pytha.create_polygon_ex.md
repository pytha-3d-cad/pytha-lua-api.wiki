Similar to the `Faces -> Polygon` function in the PYTHA user interface.

```lua
pytha.create_polygon_ex(
    {{loop_points_1, loop_segments_1} [,{loop_points_2, loop_segments_2} [,...]] }, 
    [,origin [,options]]]]) 
```

Parameter | Type | Description
---|---|---
`loop_points_i` | `{{u,v [,w]}, ...}` | Coordinates of the loop points
`loop_segments_i` | `{segment_1, segment_2, ...}` | Optional specification of the segments, where each segment may be a table to indicate the following options:
`segment_i.angle` | `number` | Angle of the arc, positive for counter-clockwise arcs
`segment_i.radius` | `number` | Radius of the arc  
`segment_i.orientation` | `"cw"` or `"ccw"` | For radius specification: clockwise or counter-clockwise orientation
`segment_i.select_arc` | `"small"`, `"large"` | For radius specification: selection of the small or large arc with that radius and orientation
`segment.bulge` | `number` | Maximum distance between the secant and the arc, positive for counter-clockwise arcs
`segment.segments` | `integer` | Number of edge-segments for this polyline-segment
`origin` | `{x,y,z}` | Optional: offset of the whole polyline
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the plane
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the plane
`options.w_axis` | `{x,y,z}` | Local coordinate w-axis for the orientation of the plane-normal

### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part

### Remarks:

For the polygon-segments, entry `loop_segments[n]` in the segment table describes the polyline-segment between point `loop_points[n]` and `loop_points[n+1]`.
The first loop must have a well defined orientation; it is therefore not valid to define e.g. a semicircle via two points of which one has an arc. 
The order of the points also determines the direction of the face normal: counter-clockwise (as seen from `+w`) gives a normal along `+w`, clockwise gives a normal along `-w`. See [Face orientation and normals](pytha-Axes-and-Directions#face-orientation-and-normals).

### Example:

Rectangle (10 x 5) with a circular hole. The hole is built as two 180° arc segments (a single point with `angle = 360` does not define an orientation, see the note above):

```lua
local plate = pytha.create_polygon_ex({
    -- outer loop: rectangle
    {
        { {0, 0}, {10, 0}, {10, 5}, {0, 5} },   -- points
        nil,                                    -- all segments straight
    },
    -- inner loop: circular hole of radius 1.5 around (5, 2.5)
    {
        { {3.5, 2.5}, {6.5, 2.5} },             -- two points on the circle
        {
            { angle = 180, segments = 16 },     -- upper half
            { angle = 180, segments = 16 },     -- lower half
        },
    },
})
```

Rounded square face (single loop, 50 x 50 with 10 mm corner radii):

```lua
local rounded_square = pytha.create_polygon_ex({
    {
        {
            { 0, 10}, {40, 10}, {50, 20},
            {50, 40}, {40, 50}, {10, 50},
            { 0, 40}, { 0, 20},
        },
        {
            nil,
            { radius = 10, orientation = "ccw", select_arc = "small" },
            nil,
            { radius = 10, orientation = "ccw", select_arc = "small" },
            nil,
            { radius = 10, orientation = "ccw", select_arc = "small" },
            nil,
            { radius = 10, orientation = "ccw", select_arc = "small" },
        },
    },
})
```

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](pytha-Axes-and-Directions), [create_polygon](pytha.create_polygon), [create_polyline_ex](pytha.create_polyline_ex)

