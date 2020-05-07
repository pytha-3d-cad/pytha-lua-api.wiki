Rotates a single element or a table of elements.

Similar to the `Part tools -> Rotate` function in the PYTHA user interface.

```lua
pytha.rotate_element(element, distance) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`origin` | `{x,y,z}` | Coordinates of the center of rotation
`axis` | `{x,y,z}` | Axis of the rotation.

### Return value
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles of the newly created parts. 

### Additional information
If `element` contains element handles to groups, all members of these group will be moved as well and the structural hierarchy of the groups will be preserved. 

To perform multiple copies with a constant displacement, the function can be iterated multiple times with the returned table as the next `element` parameter.


Axes and directions

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Axes and directions](Axes-and-directions), [move_element](pytha.move_element), [copy_element](pytha.copy_element), [Groups](Groups)