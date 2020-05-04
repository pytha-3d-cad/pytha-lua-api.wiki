Creates a [cylinder](https://en.wikipedia.org/wiki/Cylinder#Right_circular_cylinders) in PYTHA as new part.

Similar to the `Parts -> Cylinder` function in the PYTHA user interface.

```lua
pytha.create_cylinder(length, width, height [,origin [,options]]) 
```

Parameter | Type | Description
---|---|---
`length` | `number` | Length of the block (in x-direction)
`width` | `number` | Width of the block (in y-direction) 
`height` | `number` | Height of the block (in z-direction)   
`origin` | `{x,y,z}` | Optional: origin point of the cylinder
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the part
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the part

### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles)
