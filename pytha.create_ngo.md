Creates a NGO (non-geometric object). A NGO can carry attributes and will be displayed in the parts list, but has no geometric representation in the scene.

Similar to the `Attributes -> NGO Define` function in the PYTHA user interface.

```lua
pytha.create_ngo(attributes) 
```

Parameter | Type | Description
---|---|---
`attributes` | `{...}` | Table of attributes with the `key` as the [attribute ID](pytha-Attributes) and the `value` as the attribute value


### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created NGO

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](pytha-Axes-and-Directions), [create_rectangle](pytha.create_rectangle), [create_cylinder](pytha.create_cylinder), [create_sphere](pytha.create_sphere)
