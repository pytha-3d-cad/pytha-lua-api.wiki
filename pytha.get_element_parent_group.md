Gets the parent group of an element


```lua
pytha.get_element_parent_group(element) 
```

Parameter | Type | Description
---|---|---
`group` | `element_handle` | A single element handle

### Return value
Type | Description
---|---
`element_handle` |The element handleof the parent group. `nil` if the element has no parent group.


### See also:

[pytha](pytha), [Attributes Functions](pytha-Attributes-Functions), [Element Handles](pytha-Element-Handles), [Groups](pytha-Groups), [get_group_descendants](pytha.get_group_descendants), [create_group](pytha.create_group), [get_element_common_group](pytha.get_element_common_group)