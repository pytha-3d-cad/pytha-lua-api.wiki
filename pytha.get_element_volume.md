Gets the physical volume of a single element or a table of elements in construction units.

```lua
pytha.get_element_volume(element) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles

### Return value
Type | Description
---|---
`number` | The physical volume of `element`. 


## Version requirements

This function is available in V26 and above.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [get_element_bounding_box](pytha.get_element_bounding_box), [create_element_ref_point](pytha.create_element_ref_point)
