Gets how a group is shown in the parts list.

Similar to the "In parts list" selection in the `Attributes -> Edit Group` dialog in the PYTHA user interface.

```lua
pytha.get_group_parts_list_mode(element)
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` | A single element handle to a group

### Return value
Type | Description
---|---
`string` | `"standard"`, `"closed"` or `"transparent"`, or `nil` if the group has been deleted

### Notes:

- The modes are described on the page of [`set_group_parts_list_mode`](pytha.set_group_parts_list_mode).
- The function raises an error if the handle does not belong to a group.
- [`get_group_closed`](pytha.get_group_closed) reports a transparent group with `parts_list = false`. Use this function to tell a transparent group from a standard one.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Groups](pytha-Groups), [set_group_parts_list_mode](pytha.set_group_parts_list_mode), [get_group_closed](pytha.get_group_closed)
