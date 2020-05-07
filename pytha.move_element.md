Moves a single element or a table of elements by a given distance.

Similar to the `Parts -> Profile` function in the PYTHA user interface.

```lua
pytha.create_profile(base_part, distance) 
```

Parameter | Type | Description
---|---|---
`base_part` | `element_handle` | The face (or faces) in the base part is used as the cross section of the profile
`distance` | `{x,y,z}` | Displacement: center point of the sphere

### Return value
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles of the newly created parts (Often it is just one). 


### Additional information
The `base_part` is not deleted.
If `base_part` contains multiple faces, profiles over all faces will be created.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [create_block](pytha.create_block), [create_cylinder](pytha.create_cylinder), [create_sweep](pytha.create_sweep)