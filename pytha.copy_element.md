Copies a single element or a table of elements by a given distance.

Similar to the `Part tools -> Copy` function in the PYTHA user interface.

```lua
pytha.copy_element(element, distance) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`distance` | `{x,y,z}` | Copy displacement in x,y,z

### Return value
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles of the newly created parts. 

### Additional information
If `element` contains element handles to groups, all members of these group will be moved as well and the structural hierarchy of the groups will be preserved. 

To perform multiple copies with a constant displacement, the function can be iterated multiple times with the returned table as the next `element` parameter.

To perform a rotational copy, copy with a displacement of `{0,0,0}` and rotate the returned table with [rotate_element](pytha.rotate_element)

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [move_element](pytha.move_element), [rotate_element](pytha.rotate_element), [Groups](Groups)