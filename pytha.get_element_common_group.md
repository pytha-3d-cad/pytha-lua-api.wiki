Gets the smallest group containing all given elements.

```lua
pytha.get_element_common_group(elements) 
```

Parameter | Type | Description
---|---|---
`elements` | `element_handle` or `{...}` | A single element handle or a table of element handles

### Return value
Type | Description
---|---
`common_group` | An element handles of the group. `nil` if no such group exists.

### Remarks:
`common_group` may well be included in `elements`, as this allows to find the topmost group of e.g. an imported pyo. 

### See also:

[pytha](pytha), [Attributes Functions](pytha-Attributes-Functions), [Element Handles](pytha-Element-Handles), [Groups](pytha-Groups), [get_group_members](pytha.get_group_members), [create_group](pytha.create_group), [get_element_parent_group](pytha.get_element_parent_group)