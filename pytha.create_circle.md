Creates a face [circle](https://en.wikipedia.org/wiki/Circle) in PYTHA as new face-part.

Similar to the `Faces -> Circle` function in the PYTHA user interface. 

```lua
pytha.create_circle(radius [,origin [,options]]) 
```

Parameter | Type | Description
---|---|---
`radius` | `number` | Radius of the circle
`origin` | `{x,y,z}` | Optional: center point of the circle
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the circle
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the circle
`options.w_axis` | `{x,y,z}` | Local coordinate w-axis for the orientation of the circle
`options.segments` | `number` | Segments of the circle


### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](Axes-and-directions), [create_circle_edges](pytha.create_circle_edges), [create_rectangle](pytha.create_rectangle), [create_sphere](pytha.create_sphere), [create_cylinder](pytha.create_cylinder), [create_cam_drill](pytha.create_cam_drill)
