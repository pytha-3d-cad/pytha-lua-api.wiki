Cuts a single element or a table of elements at a given plane into two parts.

Similar to the `Part tools -> Cutting plane` function in the PYTHA user interface.

```lua
pytha.cut_element(element, origin, axis) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`origin` | `{x,y,z}` | Coordinates giving the position of the cutting plane
`axis` | `{x,y,z}` | Normal vector of the cutting plane

### Return value
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles to all elements in the positive hemisphere of the cutting plane
`{element_handle, ...}` | A table containing the element handles to all elements in the negative hemisphere of the cutting plane

### Additional information
If `element` contains element handles to groups, all members of these group will be cut as well
The 

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [move_element](pytha.move_element), [copy_element](pytha.copy_element), [Groups](pytha-Groups)