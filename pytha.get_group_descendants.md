Gets all descendants of a group, both parts and groups.


```lua
pytha.get_group_descendants(element) 
```

Parameter | Type | Description
---|---|---
`group` | `element_handle` | A single element handle to a group

### Return value
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles of the descendants of `group`.

### Additional information
The full list of descendants will be returned. For a list restricted to direct members of the group, use the function [get_group_members](pytha.get_group_members) instead.

### See also:

[pytha](pytha), [Attributes Functions](pytha-Attributes-Functions), [Element Handles](pytha-Element-Handles), [Groups](pytha-Groups), [get_group_members](pytha.get_group_members), [group_elements](pytha.group_elements)