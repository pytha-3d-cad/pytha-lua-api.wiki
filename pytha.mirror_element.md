[Mirrors](https://en.wikipedia.org/wiki/Reflection_(mathematics)) a single element or a table of elements.

Similar to the `Part tools -> Mirror` function in the PYTHA user interface.

```lua
pytha.mirror_element(element, origin, axis) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`origin` | `{x,y,z}` | Coordinates of the center of rotation
`axis` | `{x,y,z}` | Normal vector of the mirror plane

### Additional information
If `element` contains element handles to groups, all members of these group will be mirrored as well.

To perform a mirror copy, copy first with zero displacement and then mirror the returned table of elements.

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [move_element](pytha.move_element), [copy_element](pytha.copy_element), [Groups](pytha-Groups)