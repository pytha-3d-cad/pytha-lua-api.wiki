Gets the closed-state properties for a group.

Similar to the properties in the `Attributes -> Edit Group` dialog in the PYTHA user interface under "Keep closed".

```lua
pytha.get_group_closed(element)
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` | A single element handle to a group

### Return value

Key | Type | Description
---|---|---
`parts_list` | `boolean` | Group is closed in parts list
`functions` | `boolean` | Group is closed in functions
`geometry` | `boolean` | Group geometry is rigid

`nil` if `element` was deleted. A handle that is not a group raises an error.


### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [set_group_closed](pytha.set_group_closed), [get_group_parts_list_mode](pytha.get_group_parts_list_mode)
