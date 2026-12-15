Sets how a group is shown in the parts list.

Similar to the "In parts list" selection in the `Attributes -> Edit Group` dialog in the PYTHA user interface.

```lua
pytha.set_group_parts_list_mode(element, mode)
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A group handle or a table of group handles
`mode` | `string` | `"standard"`, `"closed"` or `"transparent"`

### Modes:

Mode | Description
---|---
`"standard"` | The group has a row of its own that can be opened and closed in the parts list
`"closed"` | The group is always closed and appears in the parts list as one position
`"transparent"` | The group has no row of its own, and its members are listed in its place

### Notes:

- Handles of elements that are not groups are skipped.
- A missing or unknown mode raises an error.
- The mode `"closed"` is the same setting as the `parts_list` key of [`set_group_closed`](pytha.set_group_closed). That function does not know transparent groups. A transparent group stays transparent when `set_group_closed` is called with `parts_list = false`, and it becomes a closed group with `parts_list = true`.

### Example:

Create a group whose parts are listed as if they were not grouped:

```lua
local group = pytha.create_group({part_1, part_2}, {name = "Assembly"})
pytha.set_group_parts_list_mode(group, "transparent")
```

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [Groups](pytha-Groups), [get_group_parts_list_mode](pytha.get_group_parts_list_mode), [set_group_closed](pytha.set_group_closed)
