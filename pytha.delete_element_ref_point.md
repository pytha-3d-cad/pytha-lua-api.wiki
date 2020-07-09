Deletes a reference point for a single element or a table of elements.

Similar to the `Attributes -> Reference points -> Delete` function in the PYTHA user interface.

```lua
pytha.delete_element_ref_point(element [,index]) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`index` | `integer` | Optional: Index of the reference point to delete

### Additional information
If `index` is not specified or set to `-1`, all reference points of `element` will be deleted.

Deleting a reference point will shift all higher indices one forward.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [create_element_ref_point](pytha.create_element_ref_point), [get_element_ref_point_coordinates](pytha.get_element_ref_point_coordinates) 
