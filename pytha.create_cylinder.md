Creates a [cylinder](https://en.wikipedia.org/wiki/Cylinder) in PYTHA as new part.

Similar to the `Parts -> Cylinder` function in the PYTHA user interface. 

```lua
pytha.create_cylinder(height, radius, [,origin [,options]]) 
```

Parameter | Type | Description
---|---|---
`height` | `number` | Height of the cylinder (in z-direction)
`radius` | `number` | Radius of the cylinder 
`origin` | `{x,y,z}` | Optional: origin point of the block
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the block
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the block
`options.w_axis` | `{x,y,z}` | Local coordinate w-axis for the orientation of the block

### Additional information
By specifying a second radius , a [frustum](https://en.wikipedia.org/wiki/Frustum) can be created, or by setting 

### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](Axes-and-directions)
