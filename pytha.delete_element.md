Deletes a single element or a table of elements.

Similar to the `Part tools I -> Delete` function in the PYTHA user interface.

```lua
pytha.delete_element(element) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles

### Additional information
If `element` contains a group-element-handle, all members of the group will be deleted as well. To delete a group without its members, use [dissolve_group](pytha.dissolve_group) instead.

### See also:

[pytha](pytha), [Part Tools Functions](pytha-Part-Tools-Functions), [Element Handles](pytha-Element-Handles), [pytha Groups](Groups), [dissolve_group](pytha.dissolve_group)