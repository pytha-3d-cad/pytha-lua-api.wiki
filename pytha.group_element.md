Creates a new group and puts a single element or a table of elements into this group.

Similar to the `Attributes -> Group` function in the PYTHA user interface.

```lua
pytha.group_elements(element) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles

### Return value
Type | Description
---|---
`element` | `element_handle` to the newly created group

### Additional information
If `element` contains element handles to groups, all members of these group will be moved as well.

### See also:

[pytha](pytha), [Attributes Functions](pytha-Attributes-Functions), [Element Handles](pytha-Element-Handles), [Groups](pytha-Groups), [dissolve_groups](pytha.dissolve_groups)